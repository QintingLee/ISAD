# 面向服务架构（SOA）系统设计实验报告
## ——古籍文献数字化平台

| 项目 | 内容 |
| --- | --- |
| 实验名称 | 面向服务架构（SOA）系统设计——古籍文献数字化平台 |
| 课程名称 | 软件工程（面向服务架构与数据库设计） |
| 设计角色 | 系统架构师 |
| 技术假设 | 服务采用 RESTful HTTP + JSON 通信；关系数据库使用 MySQL 8.0；影像文件采用"本地/挂载文件系统 + 对象存储地址"方式存储；消息队列采用 RabbitMQ；OCR 引擎以适配器方式接入（默认假设为开源 PaddleOCR，可替换） |

---

# 第一部分　实验目的与需求分析

## 1.1 实验目的

1. 掌握面向服务架构（SOA）的核心思想，学会按"高内聚、低耦合"原则对业务系统进行服务边界划分；
2. 掌握服务接口契约的设计方法，能够用统一的 JSON 风格定义请求、响应与异常；
3. 掌握同步调用、异步消息两种服务通信方式的适用场景，并理解适配器模式在隔离第三方能力（OCR 引擎）中的作用；
4. 掌握数据库概念模型（E-R 图）与逻辑模型（数据表）的设计方法，能够完成主外键、索引、约束等具体设计；
5. 理解大文件（古籍扫描影像）与结构化数据分离存储的原理，掌握"数据库存元数据、文件系统/对象存储存文件、路径建立关联"的工程方案。

## 1.2 需求分析

### 1.2.1 用户与用例

| 用户类型 | 核心用例 |
| --- | --- |
| 档案管理员 | 上传古籍扫描影像、著录古籍元数据、审核 OCR 校对结果与实体标注、管理用户权限、发布开放资源 |
| 研究人员 | OCR 文本校对、人名/地名实体标注、高级检索、创建专题汇编、导出专题数据集 |
| 匿名访客 | 浏览"开放"级别古籍、简单检索；**不可访问**校内访问级与涉密管控级文献，不可下载 |
| 上层系统（图书馆门户、学术成果系统） | 通过服务接口调用平台开放的检索、元数据查询与共享数据服务 |

### 1.2.2 关键非功能需求（对应业务约束）

| 编号 | 约束 | 设计回应 |
| --- | --- | --- |
| C1 | 影像大图、OCR 文本、结构化元数据分开存储 | 影像存文件系统/对象存储，OCR 文本存 MEDIUMTEXT 表，元数据存规范化关系表，以 book_id/image_id 关联 |
| C2 | 开放、校内访问、涉密管控三级权限隔离 | 用户—角色—权限模型中，权限项携带 access_level，资源上记录 access_level，鉴权服务统一比对 |
| C3 | OCR、实体标注是可复用的独立能力 | 设计为独立的基础能力服务，通过统一 REST 接口对外暴露，编排服务和其他系统均可调用 |
| C4 | 操作留痕 | 独立操作日志服务，记录操作者、时间、对象类型、对象 ID、操作类型 |
| C5 | 服务松耦合，可替换 OCR 引擎、更换数据库 | 服务间仅通过接口契约通信；OCR 引擎用适配器隔离；数据访问全部收敛到各服务内部的数据访问层（DAO） |

### 1.2.3 可扩展性要求

平台后续要支持地方志、族谱等新资源类型。设计上：①古籍主表增加 `resource_type` 字段，由"资源分类"实体统一管理类型；②OCR、标注等能力服务不感知具体资源类型，只处理"影像—文本—标注"的抽象对象，新增资源类型只需扩展元数据结构与分类字典，不必修改能力服务。

---

# 第二部分　问题一——面向服务设计

## 2.1 服务边界划分

按照 SOA 分层思想，将平台划分为三层服务：**基础能力服务**（可复用的技术性/原子能力）、**业务服务**（面向具体业务对象的服务）、**编排服务**（组合多个服务完成跨服务流程）。

划分原则：

- **高内聚**：一个服务只负责一类业务对象或一类原子能力，如元数据管理服务只管古籍著录信息，不介入 OCR 处理；
- **低耦合**：服务之间只依赖接口契约，不依赖对方实现与数据库；第三方 OCR 引擎通过适配器隔离；
- **粒度适中**：不把"上传文件""查询元数据"拆成过细的服务，也不把全部功能塞进一个"古籍服务"。

## 2.2 核心服务清单

### 2.2.1 基础能力服务

| 服务名称 | 核心职责 | 主要功能 | 服务调用关系 |
| --- | --- | --- | --- |
| S1 用户认证与权限服务 | 统一身份认证与三级资源访问鉴权 | 登录/令牌签发与校验；用户、角色、权限管理；按"开放/校内/涉密"三级判定某用户对某资源的访问权；生成匿名访客的受限会话 | 被所有服务调用（各服务在入口处校验令牌并调用其鉴权接口）；被元数据管理、检索、共享服务等用于权限判断；不调用其他业务服务 |
| S2 文件存储服务 | 古籍影像等大文件的存取 | 影像上传（分片）、下载/生成访问 URL、文件元信息登记、文件删除；对涉密影像生成带有效期与签名的受限访问链接 | 被编排服务、元数据管理服务调用；对外部系统不直接开放；返回对象存储地址（storage_path）给调用方 |
| S3 OCR 识别服务 | 可复用的文字识别原子能力 | 接收影像存储地址，调用底层 OCR 引擎完成识别，输出带坐标的文本与置信度；管理识别任务状态 | 通过 **OCR 引擎适配器** 调用第三方引擎（PaddleOCR，可替换）；被编排服务调用，也可被外部系统独立复用 |
| S4 实体标注服务 | 可复用的人名/地名等实体标注能力 | 自动预标注（调用词典+规则）、人工标注/校对的保存与版本管理、标注审核结果登记；输出标准格式的标注数据 | 被编排服务、专题汇编服务调用；可被外部学术系统复用 |
| S5 操作日志服务 | 全平台操作留痕 | 记录操作者 ID、操作时间、操作对象类型/ID、操作类型、变更摘要；提供按对象、按人、按时间段的日志查询 | 被**所有**写操作服务以异步消息方式调用（发布"操作事件"，日志服务消费落库）；自身不调用其他服务 |

### 2.2.2 业务服务

| 服务名称 | 核心职责 | 主要功能 | 服务调用关系 |
| --- | --- | --- | --- |
| S6 元数据管理服务 | 古籍著录信息全生命周期管理 | 古籍登记/修改/删除、著录审核状态流转、资源分类维护、影像与 OCR/标注结果与古籍的关联登记；写入操作前校验权限级别 | 调用 S1 做权限校验、S2 登记影像地址；被 S7、S8、S9 调用 |
| S7 文献检索服务 | 面向三类用户与外部系统的检索 | 简单检索（访客，仅开放资源）、高级检索（书名/朝代/作者/分类/正文全文）、检索结果权限过滤；为检索构建"古籍元数据 + OCR 文本"的检索索引 | 调用 S1 鉴权、S6 获取元数据；被共享服务、外部系统调用 |
| S8 专题汇编服务 | 研究成果的组织与导出 | 创建/编辑专题汇编、向专题中挑选古籍与标注数据、按专题导出数据集（JSON/CSV） | 调用 S1、S6、S7（取数据）；被共享服务调用 |
| S9 资源共享服务 | 对外开放与上层系统对接 | 公开资源的浏览页数据装配、开放 API（供图书馆门户/学术成果系统调用）、开放数据集发布 | 调用 S1、S6、S7、S8 组装数据；是对外的统一出口之一 |

### 2.2.3 编排服务

| 服务名称 | 核心职责 | 主要功能 | 服务调用关系 |
| --- | --- | --- | --- |
| S10 古籍数字化流程编排服务 | 串联"入库—识别—标注—审核—发布"全流程 | 流程①影像入库流程：接收上传→调 S2 存储→调 S6 登记影像记录→发布"影像已就绪"消息；流程②识别标注流程：监听"影像已就绪"→调 S3 OCR→调 S4 预标注→发布"待人工处理"消息；流程③发布流程：审核通过后调 S6 更新状态、调 S7 刷新索引、调 S9 发布 | 按流程顺序调用 S2、S3、S4、S6、S7、S9；通过消息队列与 S5 协作；是唯一掌握跨服务流程顺序的服务 |

### 2.2.4 服务调用关系总览

- 同步链路：编排服务 →（S2 文件存储 / S3 OCR / S4 标注 / S6 元数据 / S7 检索）；业务服务之间少量同步调用（S9 → S6/S7/S8）。
- 异步链路：所有写操作 → 发布事件 → S5 操作日志落库；影像就绪、OCR 完成、预标注完成等流程事件 → S10 消费推进流程。
- 所有服务共用 S1 做认证鉴权，但 S1 不反向依赖任何业务服务，保证权限服务可独立演进。

## 2.3 服务接口契约

以下选择 **S6 元数据管理服务** 与 **S3 OCR 识别服务** 两个代表性服务设计接口契约。统一约定：所有接口返回 HTTP 状态码 + JSON 体；业务异常统一返回结构 `{"code": <业务错误码>, "message": "<错误信息>"}`；鉴权通过 HTTP Header `Authorization: Bearer <token>` 传递。

### 2.3.1 元数据管理服务（S6）接口契约

**接口一：登记古籍著录信息**

| 项目 | 内容 |
| --- | --- |
| 服务名称 | 元数据管理服务 |
| 接口名称 | 创建古籍记录（createBook） |
| 用途 | 档案管理员录入一部古籍的基本著录信息 |
| 请求方式 | POST |
| 接口路径 | `/api/v1/metadata/books` |

输入参数：

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| title | string | 是 | 古籍题名，≤200 字符 |
| author | string | 否 | 著者 |
| dynasty | string | 否 | 成书朝代 |
| categoryId | long | 是 | 资源分类 ID |
| resourceType | string | 是 | 资源类型：`guji`（古籍）/`fangzhi`（地方志）/`zupu`（族谱） |
| accessLevel | int | 是 | 0=开放，1=校内访问，2=涉密管控 |
| description | string | 否 | 内容提要 |

请求示例：

```json
POST /api/v1/metadata/books
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

{
  "title": "粤西丛载",
  "author": "佚名",
  "dynasty": "清",
  "categoryId": 3,
  "resourceType": "guji",
  "accessLevel": 1,
  "description": "清代粤西地方文献辑录，共十二卷。"
}
```

成功响应（201）：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "bookId": 10086,
    "title": "粤西丛载",
    "accessLevel": 1,
    "status": 0,
    "statusText": "著录中",
    "createdBy": 1001,
    "createdAt": "2025-05-20 10:12:33"
  }
}
```

异常返回：

| HTTP 状态码 | 业务码 | 场景与 message 示例 |
| --- | --- | --- |
| 401 | 4001 | 令牌无效或过期：`"未登录或令牌已失效"` |
| 403 | 4003 | 研究人员调用管理员接口：`"当前角色无权著录古籍"` |
| 400 | 4101 | 参数校验失败：`"题名不能为空"`、`"accessLevel 取值非法"` |
| 409 | 4102 | 同名同朝代记录已存在：`"已存在同名古籍著录记录"` |

**接口二：查询古籍详情**

| 项目 | 内容 |
| --- | --- |
| 接口名称 | 查询古籍详情（getBookDetail） |
| 用途 | 按古籍 ID 获取著录信息及其影像、OCR、标注的关联统计，供检索、共享服务复用 |
| 请求方式 | GET |
| 接口路径 | `/api/v1/metadata/books/{bookId}` |

输出参数（成功 200）：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| data.bookId | long | 古籍 ID |
| data.title / author / dynasty / description | string | 著录信息 |
| data.category | object | `{categoryId, categoryName, resourceType}` |
| data.accessLevel | int | 访问级别 0/1/2 |
| data.status | int | 著录/发布状态 |
| data.stats.imageCount | int | 已登记影像页数 |
| data.stats.ocrCount | int | 已完成识别页数 |
| data.stats.annotationCount | int | 审核通过的标注条数 |

响应示例：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "bookId": 10086,
    "title": "粤西丛载",
    "author": "佚名",
    "dynasty": "清",
    "description": "清代粤西地方文献辑录，共十二卷。",
    "category": {"categoryId": 3, "categoryName": "地方文献·清代", "resourceType": "guji"},
    "accessLevel": 1,
    "status": 2,
    "stats": {"imageCount": 240, "ocrCount": 240, "annotationCount": 1856}
  }
}
```

异常返回：404 / 4201 `"古籍记录不存在"`；403 / 4003 `"该文献为涉密管控资源，当前用户无权访问"`（匿名访客或无对应权限角色访问 level=2 资源时返回）。

### 2.3.2 OCR 识别服务（S3）接口契约

**接口一：提交识别任务**

| 项目 | 内容 |
| --- | --- |
| 服务名称 | OCR 识别服务 |
| 接口名称 | 提交 OCR 识别任务（submitOcrTask） |
| 用途 | 为一页（或一批）影像提交文字识别任务，服务内部经适配器调用 OCR 引擎 |
| 请求方式 | POST |
| 接口路径 | `/api/v1/ocr/tasks` |

输入参数：

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| imageIds | long 数组 | 是 | 影像文件 ID 列表（影像须已登记存储地址） |
| engine | string | 否 | 指定引擎代号，缺省为默认适配器引擎（`paddleocr`） |
| language | string | 否 | 识别语种，默认 `chi_sim`（简体中文） |
| callbackUrl | string | 否 | 任务完成后回调地址（编排服务可留空，改用消息队列） |

请求示例：

```json
POST /api/v1/ocr/tasks
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

{
  "imageIds": [50001, 50002, 50003],
  "language": "chi_sim"
}
```

成功响应（202，异步任务已受理）：

```json
{
  "code": 0,
  "message": "任务已受理",
  "data": {
    "taskId": "ocr-20250520-000351",
    "imageCount": 3,
    "status": "ACCEPTED"
  }
}
```

**接口二：查询识别任务结果**

| 项目 | 内容 |
| --- | --- |
| 接口名称 | 查询 OCR 任务结果（getOcrResult） |
| 用途 | 按 taskId 轮询识别进度与识别文本 |
| 请求方式 | GET |
| 接口路径 | `/api/v1/ocr/tasks/{taskId}` |

输出参数：`data.status`（`ACCEPTED/RUNNING/SUCCESS/PARTIAL_FAILED/FAILED`）、`data.items[]`（每页识别结果：`imageId`、`pageNo`、`text`（整页文本）、`confidence`（平均置信度 0~1）、`blocks[]`（行块级结果：文本 + 外接矩形坐标，供标注定位））。

响应示例：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "taskId": "ocr-20250520-000351",
    "status": "SUCCESS",
    "items": [
      {
        "imageId": 50001,
        "pageNo": 1,
        "confidence": 0.94,
        "text": "桂林府 临桂县 唐武德四年置……",
        "blocks": [
          {"text": "桂林府", "box": [12, 30, 180, 74], "confidence": 0.98},
          {"text": "临桂县 唐武德四年置", "box": [12, 90, 420, 134], "confidence": 0.92}
        ]
      }
    ]
  }
}
```

异常返回：

| HTTP 状态码 | 业务码 | 场景与 message 示例 |
| --- | --- | --- |
| 400 | 4301 | 影像未登记：`"影像 50099 未在文件存储服务登记，无法识别"` |
| 404 | 4302 | `"OCR 任务不存在"` |
| 409 | 4303 | 任务重复提交：`"影像 50001 已存在进行中的识别任务"` |
| 502 | 4304 | **引擎适配失败**：`"OCR 引擎暂不可用，请稍后重试"`（适配器捕获引擎超时/异常后统一转换，屏蔽底层引擎差异） |
| 422 | 4305 | `"影像清晰度过低，识别置信度不足"` |

## 2.4 服务解耦与通信机制

### 2.4.1 服务间低耦合的实现

1. **只依赖契约，不依赖实现**：每个服务对外仅暴露 REST 接口契约（2.3 节），调用方不知道对方用什么语言实现、用什么数据库。例如检索服务只认"getBookDetail 返回的 JSON 结构"，元数据管理服务把 MySQL 换成 PostgreSQL 不影响它。
2. **能力服务不感知业务**：S3 OCR、S4 标注只处理"影像地址→文本/标注"的抽象输入输出，不知道"古籍"概念，因此可以被地方志、族谱等新资源类型直接复用，也可被图书馆其他系统复用（满足约束 C3）。
3. **流程知识收敛到编排服务**：先后顺序（先存储再 OCR、OCR 完才预标注）只存在于 S10；OCR 服务不知道自己被谁调用，新增一种流程（如"族谱入库"）只改编排逻辑。
4. **事件驱动的旁路处理**：操作日志不侵入业务流程——业务服务只发一条"操作事件"消息，S5 消费后落库。日志服务宕机只丢日志不影响业务（日志服务重启后可从队列补偿消费）。

### 2.4.2 统一接口调用方式

- 所有服务调用统一走 **HTTP + JSON**，统一鉴权（携带 S1 签发的 Bearer Token）、统一错误码规范（4 位业务码）、统一分页参数（`pageNo/pageSize`）；
- 平台内部维护各服务接口契约文档（OpenAPI 风格），上层系统（图书馆门户）只允许调用 S9 共享服务与 S7 检索服务的开放接口，不允许直连内部服务，保证对外接口稳定。

### 2.4.3 通过适配器隔离第三方 OCR 引擎

OCR 识别服务内部结构：

```
OCR 识别服务（S3）
 ├─ 任务管理模块（接收/调度/状态机）
 ├─ OcrEngineAdapter 接口（统一契约）
 │     ├─ recognize(imagePath, language) → OcrResult{text, blocks[], confidence}
 │     ├─ PaddleOcrAdapter（当前默认引擎）
 │     └─ CloudOcrAdapter（未来可接入云端引擎）
 └─ 结果规范化模块（把不同引擎的输出统一为 2.3.2 节契约中的 blocks 结构）
```

- S3 对外契约固定不变（`submitOcrTask` / `getOcrResult`），换引擎只是新增/替换一个 Adapter 实现类，满足约束 C5"未来可以替换 OCR 引擎"；
- 引擎超时、异常被适配器捕获并转换为统一业务码 4304，调用方感知不到底层引擎差异；
- 引擎切换以配置项控制（`ocr.engine.default=paddleocr`），支持按任务指定引擎，便于新旧引擎结果比对。

### 2.4.4 数据库访问与业务逻辑分离

每个需要持久化的服务内部采用三层结构：

```
接口层（Controller，只做参数校验与契约转换）
    ↓
业务逻辑层（Service，业务规则，如权限校验、状态流转）
    ↓
数据访问层（DAO/Repository，唯一的 SQL 归属地）
```

- SQL 只出现在 DAO 层，业务层通过 `BookRepository.findById(bookId)` 等接口访问数据；
- 更换数据库（MySQL → PostgreSQL）时只重写 DAO 实现，业务逻辑与接口契约不变（满足约束 C5）；
- 各服务只访问**自己拥有**的表（例如检索服务不直接查古籍主表，而是调用元数据服务或读取自己的检索索引表），避免跨服务共享数据库造成的隐式耦合。

### 2.4.5 同步调用与异步消息的划分

**适合同步调用的业务（调用方必须立即拿到结果才能继续）：**

| 业务场景 | 调用链 | 同步原因 |
| --- | --- | --- |
| 用户登录鉴权 | 各服务 → S1 | 每个请求都要即时判定合法性，不能等 |
| 上传影像并登记 | S10 → S2 → S6 | 上传结果（storage_path）是后续一切流程的输入，必须即时确认成功 |
| 访客检索开放古籍 | S9 → S7 | 用户在浏览器前等待结果，要求毫秒级返回 |
| 查询古籍详情 | 门户 → S9 → S6 | 页面渲染依赖实时数据 |
| 导出专题数据集 | S8 → S6/S7 | 小数据量时同步返回文件流即可 |

**适合消息队列异步调用的业务（结果无需即时返回、耗时较长、或需要削峰/旁路）：**

| 业务场景 | 调用链 | 异步原因 |
| --- | --- | --- |
| 批量 OCR 识别 | S10 发布"影像已就绪" → S3 消费 | 一部古籍几百页，识别耗时数十分钟，同步会长期占用连接并超时；异步可削峰、可重试 |
| 自动预标注 | S10 发布"OCR 完成" → S4 消费 | 依赖 OCR 完成事件，天然是流水线后续环节 |
| 操作留痕 | 任意写服务发布"操作事件" → S5 消费 | 日志失败不应阻断业务主流程（旁路解耦） |
| 发布后刷新检索索引 | S10 发布"古籍已发布" → S7 消费 | 索引重建较慢，且晚几秒生效可接受 |
| 批量导出大型专题数据集 | S8 接受请求后发消息，后台生成，完成后通知 | 导出数万条记录耗时，异步生成 + 通知取件，避免 HTTP 超时 |

**原因归纳**：同步调用适用于"短耗时、强依赖结果、人在等待"的场景，优点是编程直观、失败即时可见，缺点是会传导阻塞；异步消息适用于"长耗时、事件触发、允许延迟生效"的场景，优点是解耦时间上的依赖、削峰填谷、失败可重试，缺点是编程复杂度更高、需要处理消息重复与顺序问题。本平台的取舍标准是：**人在等待的交互用同步，机器流水线与旁路记账用异步**。

---

# 第三部分　问题二——数据层设计

## 3.1 E-R 概念模型

### 3.1.1 实体清单与属性（PK=主键，FK=外键）

| 实体 | 主要属性 | 主键 | 外键 |
| --- | --- | --- | --- |
| 用户（SYS_USER） | userId、username、passwordHash、realName、userType、status、createdAt | userId | 无 |
| 角色（SYS_ROLE） | roleId、roleCode、roleName、description | roleId | 无 |
| 权限（SYS_PERMISSION） | permissionId、permissionCode、permissionName、accessLevel | permissionId | 无 |
| 资源分类（CATEGORY） | categoryId、categoryName、resourceType、parentId | categoryId | parentId（自关联） |
| 古籍资源（ANCIENT_BOOK） | bookId、title、author、dynasty、accessLevel、status、resourceType、description、createdBy、createdAt、updatedAt | bookId | categoryId、createdBy |
| 影像文件（IMAGE_FILE） | imageId、bookId、pageNo、fileName、storagePath、fileSize、format、dpi、uploadBy、uploadAt | imageId | bookId、uploadBy |
| OCR 文本（OCR_TEXT） | ocrId、imageId、bookId、versionNo、content、ocrEngine、proofreadStatus、proofreadBy、createdAt | ocrId | imageId、bookId、proofreadBy |
| 实体标注记录（ANNOTATION_RECORD） | annotationId、ocrId、bookId、entityType、entityName、startOffset、endOffset、versionNo、status、createdBy、reviewedBy、createdAt、reviewedAt | annotationId | ocrId、bookId、createdBy、reviewedBy |
| 操作日志（OPERATION_LOG） | logId、operatorId、objectType、objectId、action、detail、clientIp、operateTime | logId | operatorId |
| 专题汇编（COMPILATION） | compilationId、title、description、ownerId、visibility、createdAt | compilationId | ownerId |

### 3.1.2 联系与基数

| 联系 | 双方 | 基数 | 说明 |
| --- | --- | --- | --- |
| 用户—角色 | SYS_USER : SYS_ROLE | 多对多 | 经 USER_ROLE 关联表 |
| 角色—权限 | SYS_ROLE : SYS_PERMISSION | 多对多 | 经 ROLE_PERMISSION 关联表 |
| 分类—古籍 | CATEGORY : ANCIENT_BOOK | 一对多 | 一个分类含多部古籍；分类自关联支持树形结构 |
| 古籍—影像 | ANCIENT_BOOK : IMAGE_FILE | 一对多 | 一部古籍多页扫描件 |
| 影像—OCR 文本 | IMAGE_FILE : OCR_TEXT | 一对多 | 同一影像可有多个 OCR 版本（识别版本 + 历次校对版本） |
| 古籍—OCR 文本 | ANCIENT_BOOK : OCR_TEXT | 一对多 | 冗余 bookId 便于按书查询与按书归档 |
| OCR 文本—标注 | OCR_TEXT : ANNOTATION_RECORD | 一对多 | 标注锚定在具体 OCR 版本的文本偏移上 |
| 古籍—标注 | ANCIENT_BOOK : ANNOTATION_RECORD | 一对多 | 冗余 bookId，便于按书统计与审核 |
| 用户—操作日志 | SYS_USER : OPERATION_LOG | 一对多 | 操作者产生日志 |
| 用户—专题汇编 | SYS_USER : COMPILATION | 一对多 | 研究者创建专题 |
| 古籍—专题汇编 | ANCIENT_BOOK : COMPILATION | 多对多 | 经 COMPILATION_BOOK 关联表，含排序号 |

### 3.1.3 权限模型说明（对应约束 C2）

权限项 `permission_code` 按资源访问级别设计三类核心权限：`book:access:open`（accessLevel=0）、`book:access:campus`（accessLevel=1）、`book:access:restricted`（accessLevel=2）。鉴权规则：资源 accessLevel 为 0 时所有用户（含匿名）可访问；为 1 时要求用户角色集合中含 accessLevel≥1 的访问权限；为 2 时要求含 accessLevel=2 的权限。这样"用户—角色—权限"三表即可支撑三级权限隔离，无需为每级另建模型。

### 3.1.4 版本管理说明（对应约束 7）

- OCR 文本采用"一影像多版本"：引擎识别结果为 version 1，每次研究人员校对保存生成新版本（versionNo 递增），历史版本不覆盖、可回溯；
- 标注记录同样带 versionNo，并保留 created_by/reviewed_by 形成修改—审核链，满足"支持版本管理或修改记录"的要求。

### 3.1.5 E-R 图（Mermaid）

```mermaid
erDiagram
    SYS_USER ||--o{ USER_ROLE : "拥有"
    SYS_ROLE ||--o{ USER_ROLE : "被授予"
    SYS_ROLE ||--o{ ROLE_PERMISSION : "包含"
    SYS_PERMISSION ||--o{ ROLE_PERMISSION : "被授予"
    SYS_USER ||--o{ ANCIENT_BOOK : "著录创建"
    SYS_USER ||--o{ OPERATION_LOG : "产生"
    SYS_USER ||--o{ COMPILATION : "创建"
    CATEGORY ||--o{ ANCIENT_BOOK : "归属"
    ANCIENT_BOOK ||--o{ IMAGE_FILE : "包含影像"
    ANCIENT_BOOK ||--o{ OCR_TEXT : "拥有文本"
    IMAGE_FILE ||--o{ OCR_TEXT : "识别生成"
    OCR_TEXT ||--o{ ANNOTATION_RECORD : "锚定标注"
    ANCIENT_BOOK ||--o{ ANNOTATION_RECORD : "包含标注"
    SYS_USER ||--o{ IMAGE_FILE : "上传"
    SYS_USER ||--o{ OCR_TEXT : "校对"
    SYS_USER ||--o{ ANNOTATION_RECORD : "标注"
    ANCIENT_BOOK ||--o{ COMPILATION_BOOK : "被收录"
    COMPILATION ||--o{ COMPILATION_BOOK : "收录"

    SYS_USER {
        bigint user_id PK
        varchar username UK
        varchar password_hash
        varchar real_name
        tinyint user_type
        tinyint status
        datetime created_at
    }
    SYS_ROLE {
        bigint role_id PK
        varchar role_code UK
        varchar role_name
        varchar description
    }
    SYS_PERMISSION {
        bigint permission_id PK
        varchar permission_code UK
        varchar permission_name
        tinyint access_level
    }
    USER_ROLE {
        bigint id PK
        bigint user_id FK
        bigint role_id FK
    }
    ROLE_PERMISSION {
        bigint id PK
        bigint role_id FK
        bigint permission_id FK
    }
    CATEGORY {
        bigint category_id PK
        varchar category_name
        varchar resource_type
        bigint parent_id FK
    }
    ANCIENT_BOOK {
        bigint book_id PK
        varchar title
        varchar author
        varchar dynasty
        bigint category_id FK
        tinyint access_level
        tinyint status
        varchar resource_type
        text description
        bigint created_by FK
        datetime created_at
        datetime updated_at
    }
    IMAGE_FILE {
        bigint image_id PK
        bigint book_id FK
        int page_no
        varchar file_name
        varchar storage_path
        bigint file_size
        varchar format
        int dpi
        bigint upload_by FK
        datetime upload_at
    }
    OCR_TEXT {
        bigint ocr_id PK
        bigint image_id FK
        bigint book_id FK
        int version_no
        mediumtext content
        varchar ocr_engine
        tinyint proofread_status
        bigint proofread_by FK
        datetime created_at
    }
    ANNOTATION_RECORD {
        bigint annotation_id PK
        bigint ocr_id FK
        bigint book_id FK
        varchar entity_type
        varchar entity_name
        int start_offset
        int end_offset
        int version_no
        tinyint status
        bigint created_by FK
        bigint reviewed_by FK
        datetime created_at
        datetime reviewed_at
    }
    OPERATION_LOG {
        bigint log_id PK
        bigint operator_id FK
        varchar object_type
        bigint object_id
        varchar action
        varchar detail
        varchar client_ip
        datetime operate_time
    }
    COMPILATION {
        bigint compilation_id PK
        varchar title
        text description
        bigint owner_id FK
        tinyint visibility
        datetime created_at
    }
    COMPILATION_BOOK {
        bigint id PK
        bigint compilation_id FK
        bigint book_id FK
        int sort_no
    }
```

## 3.2 核心数据表设计

统一约定：存储引擎 InnoDB，字符集 utf8mb4；所有表含逻辑删除或状态字段者不物理删除；时间字段统一 DATETIME。

### 3.2.1 古籍主表（ancient_book）

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| book_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | 古籍 ID |
| title | VARCHAR(200) | — | 否 | **普通索引 idx_title**；与 dynasty 组合索引 idx_title_dynasty | 古籍题名 |
| author | VARCHAR(100) | — | 是 | 无 | 著者 |
| dynasty | VARCHAR(50) | — | 是 | idx_title_dynasty 联合第二列 | 成书朝代 |
| category_id | BIGINT UNSIGNED | FK→category.category_id | 否 | 普通索引 idx_category | 所属分类，支撑地方志/族谱扩展 |
| resource_type | VARCHAR(20) | — | 否 | 普通索引 idx_resource_type | 资源类型：guji/fangzhi/zupu |
| access_level | TINYINT | — | 否 | **普通索引 idx_access_level**（权限过滤高频字段） | 0=开放，1=校内访问，2=涉密管控 |
| status | TINYINT | — | 否 | 普通索引 idx_status | 0=著录中，1=待审核，2=已发布，3=下架 |
| description | TEXT | — | 是 | 无 | 内容提要 |
| created_by | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | 无 | 著录人 |
| created_at | DATETIME | — | 否 | 无 | 创建时间 |
| updated_at | DATETIME | — | 否 | 无 | 最后修改时间 |

### 3.2.2 影像文件表（image_file）

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| image_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | 影像 ID |
| book_id | BIGINT UNSIGNED | FK→ancient_book.book_id | 否 | **联合唯一索引 uk_book_page(book_id, page_no)**；普通索引 idx_book | 所属古籍 |
| page_no | INT | — | 否 | uk_book_page 联合第二列 | 页码 |
| file_name | VARCHAR(255) | — | 否 | 无 | 原始文件名 |
| storage_path | VARCHAR(500) | — | 否 | 无 | 对象存储地址/文件系统相对路径（文件本体不入库） |
| file_size | BIGINT | — | 否 | 无 | 文件字节数 |
| format | VARCHAR(10) | — | 否 | 无 | tiff/jpg/png |
| dpi | INT | — | 是 | 无 | 扫描分辨率 |
| upload_by | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | 无 | 上传人 |
| upload_at | DATETIME | — | 否 | 无 | 上传时间 |

### 3.2.3 OCR 文本表（ocr_text）

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| ocr_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | OCR 文本版本记录 ID |
| image_id | BIGINT UNSIGNED | FK→image_file.image_id | 否 | **联合唯一索引 uk_image_version(image_id, version_no)**；普通索引 idx_image | 来源影像 |
| book_id | BIGINT UNSIGNED | FK→ancient_book.book_id | 否 | **普通索引 idx_book**（按书检索高频） | 所属古籍（冗余关联，便于按书查询） |
| version_no | INT | — | 否 | uk_image_version 联合第二列 | 版本号：1=引擎识别，≥2=历次人工校对版本 |
| content | MEDIUMTEXT | — | 否 | 无 | 识别/校对后的整页文本（最大 16MB） |
| ocr_engine | VARCHAR(50) | — | 否 | 无 | 产生该版本的引擎或校对方式标识 |
| proofread_status | TINYINT | — | 否 | 普通索引 idx_proof_status | 0=未校对，1=校对中，2=校对完成 |
| proofread_by | BIGINT UNSIGNED | FK→sys_user.user_id | 是 | 无 | 校对人（版本 1 为空） |
| created_at | DATETIME | — | 否 | 无 | 该版本生成时间 |

### 3.2.4 标注记录表（annotation_record）

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| annotation_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | 标注记录 ID |
| ocr_id | BIGINT UNSIGNED | FK→ocr_text.ocr_id | 否 | **联合索引 idx_ocr_status(ocr_id, status)**；普通索引 idx_ocr | 锚定的 OCR 文本版本（保证标注可随版本回溯） |
| book_id | BIGINT UNSIGNED | FK→ancient_book.book_id | 否 | **普通索引 idx_book_entity(book_id, entity_type)** | 所属古籍 |
| entity_type | VARCHAR(20) | — | 否 | idx_book_entity 联合第二列 | PERSON（人物）/PLACE（地名），可扩展 |
| entity_name | VARCHAR(100) | — | 否 | **普通索引 idx_entity_name**（按实体名聚合检索） | 实体名称 |
| start_offset | INT | — | 否 | 无 | 在 OCR 文本中的起始偏移 |
| end_offset | INT | — | 否 | 无 | 结束偏移 |
| version_no | INT | — | 否 | 无 | 标注版本号，支持修改留痕 |
| status | TINYINT | — | 否 | idx_ocr_status 联合第二列 | 0=待审核，1=审核通过，2=驳回 |
| created_by | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | 无 | 标注人（含自动预标注的系统账号） |
| reviewed_by | BIGINT UNSIGNED | FK→sys_user.user_id | 是 | 无 | 审核人（管理员） |
| created_at | DATETIME | — | 否 | 无 | 创建时间 |
| reviewed_at | DATETIME | — | 是 | 无 | 审核时间 |

### 3.2.5 用户、角色与权限表

**用户表（sys_user）**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| user_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | 用户 ID |
| username | VARCHAR(50) | — | 否 | **唯一索引 uk_username** | 登录名 |
| password_hash | VARCHAR(128) | — | 否 | 无 | 口令哈希（bcrypt） |
| real_name | VARCHAR(50) | — | 是 | 无 | 真实姓名 |
| user_type | TINYINT | — | 否 | 普通索引 idx_user_type | 1=档案管理员，2=研究人员，3=匿名访客映射账号，4=系统账号 |
| status | TINYINT | — | 否 | 无 | 0=禁用，1=启用 |
| created_at | DATETIME | — | 否 | 无 | 创建时间 |

**角色表（sys_role）**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| role_id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 角色 ID |
| role_code | VARCHAR(30) | — | 否 | **唯一索引 uk_role_code** | admin / researcher / guest / external_system |
| role_name | VARCHAR(50) | — | 否 | 无 | 角色名称 |
| description | VARCHAR(200) | — | 是 | 无 | 说明 |

**权限表（sys_permission）**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| permission_id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 权限 ID |
| permission_code | VARCHAR(50) | — | 否 | **唯一索引 uk_permission_code** | 如 book:access:open / book:access:campus / book:access:restricted / book:edit / annotation:review |
| permission_name | VARCHAR(50) | — | 否 | 无 | 权限名称 |
| access_level | TINYINT | — | 否 | **普通索引 idx_access_level** | 权限对应资源访问级别 0/1/2，鉴权时与资源 access_level 比较 |

**用户角色关联表（user_role）**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 自增 ID |
| user_id | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | **联合唯一索引 uk_user_role(user_id, role_id)** | 用户 |
| role_id | BIGINT UNSIGNED | FK→sys_role.role_id | 否 | uk_user_role 联合第二列 | 角色 |

**角色权限关联表（role_permission）**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 自增 ID |
| role_id | BIGINT UNSIGNED | FK→sys_role.role_id | 否 | **联合唯一索引 uk_role_perm(role_id, permission_id)**；普通索引 idx_role | 角色 |
| permission_id | BIGINT UNSIGNED | FK→sys_permission.permission_id | 否 | uk_role_perm 联合第二列 | 权限 |

> 三级权限隔离实现：guest 角色仅授予 access_level=0 的 `book:access:open`；researcher 另授 `book:access:campus`（level=1）；admin 授 `book:access:restricted`（level=2）。鉴权服务比较资源 access_level 与用户最大权限级别即可完成 C2 约束。

### 3.2.6 操作日志表（operation_log）

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| log_id | BIGINT UNSIGNED | PK | 否 | 主键索引（自增） | 日志 ID |
| operator_id | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | **联合索引 idx_operator_time(operator_id, operate_time)** | 操作者 |
| operate_time | DATETIME | — | 否 | idx_operator_time 联合第二列；**单独索引 idx_operate_time**（按时间段查询） | 操作时间 |
| object_type | VARCHAR(30) | — | 否 | **联合索引 idx_object(object_type, object_id)** | 操作对象类型：BOOK/IMAGE/OCR/ANNOTATION/COMPILATION/USER |
| object_id | BIGINT UNSIGNED | — | 否 | idx_object 联合第二列 | 操作对象 ID（即"哪条古籍记录"） |
| action | VARCHAR(20) | — | 否 | 无 | CREATE/UPDATE/DELETE/UPLOAD/REVIEW/PUBLISH |
| detail | VARCHAR(1000) | — | 是 | 无 | 变更摘要（JSON：变更字段与前后值） |
| client_ip | VARCHAR(45) | — | 是 | 无 | 操作来源 IP |
| trace_id | VARCHAR(64) | — | 是 | 无 | 调用链标识，便于与消息流水线对账 |

### 3.2.7 专题汇编表（compilation）与关联表（compilation_book）

**compilation**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| compilation_id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 专题 ID |
| title | VARCHAR(200) | — | 否 | **普通索引 idx_title** | 专题名称 |
| description | TEXT | — | 是 | 无 | 专题说明 |
| owner_id | BIGINT UNSIGNED | FK→sys_user.user_id | 否 | 普通索引 idx_owner | 创建人 |
| visibility | TINYINT | — | 否 | 无 | 0=私有，1=课题组可见，2=公开 |
| created_at | DATETIME | — | 否 | 无 | 创建时间 |

**compilation_book**

| 字段名称 | 数据类型 | 主键/外键 | 允许为空 | 索引 | 字段说明 |
| --- | --- | --- | --- | --- | --- |
| id | BIGINT UNSIGNED | PK | 否 | 主键索引 | 自增 ID |
| compilation_id | BIGINT UNSIGNED | FK→compilation.compilation_id | 否 | **联合唯一索引 uk_comp_book(compilation_id, book_id)** | 专题 |
| book_id | BIGINT UNSIGNED | FK→ancient_book.book_id | 否 | uk_comp_book 联合第二列；普通索引 idx_book（查"被哪些专题收录"） | 古籍 |
| sort_no | INT | — | 是 | 无 | 在专题中的排序号 |

**规范化说明**：古籍的著录属性（题名、著者等）只在主表出现一次，满足 3NF；OCR 文本与标注各自带版本字段而非在古籍主表记"最新文本"，避免更新异常；影像与文本、标注通过外键链（book→image→ocr→annotation）而非重复存储文本内容建立联系。检索服务所需的全文索引表由 S7 自建（从 ocr_text 同步），不在业务主表上加冗余大字段。

## 3.3 影像文件存储方案

**结论：古籍扫描影像不存入数据库 BLOB 字段，而是存入文件系统/对象存储，数据库中只保存 `storage_path` 等引用信息。**

### 3.3.1 大文件入库对数据库性能的影响

1. **拖慢查询与缓存**：单页扫描 TIFF 可达 20~100MB，一部古籍数百页即数十 GB。若入 BLOB，任何 `SELECT book_id, title` 这类小查询都可能把巨大的行数据载入缓冲池，使 InnoDB 缓存命中率骤降，热元数据被挤出内存；
2. **备份与主从复制恶化**：数十 GB 的 BLOB 使 mysqldump、binlog 传输时间成倍增长，故障恢复窗口拉长；
3. **锁与事务开销**：写入大 BLOB 产生大事务与更多 undo/redolog，批量上传影像时锁竞争加剧，影响在线著录业务的响应；
4. **无法利用文件系统的天然优势**：CDN 加速、HTTP Range 断点续传、图片缩略图预处理、冷热分层存储，这些能力数据库都不具备。

### 3.3.2 数据库与文件存储各自的定位

| 存储介质 | 适合存放 | 本平台对应内容 |
| --- | --- | --- |
| 关系数据库 | 小体积、结构化、需要事务与复杂查询的数据 | 元数据（ancient_book）、影像登记信息（image_file）、OCR 文本（MEDIUMTEXT，单页文本通常几 KB~几十 KB，适合入库以支持全文检索与版本事务）、标注、用户权限、日志 |
| 文件系统/对象存储 | 大体积二进制、流式访问、按路径寻址的数据 | 古籍扫描影像原图（TIFF/PNG）、缩略图、未来可能的音视频讲解资源 |

OCR 文本虽也是"文本"，但单页体量小、需要与标注做事务一致性管理并参与全文检索，因此入库；影像是典型大文件、只需按路径整存整取，因此外置——这正是约束 C1"分开存储"的技术含义。

### 3.3.3 通过路径/对象存储地址建立关联

- 影像入库流程：S2 文件存储服务接收上传 → 写入对象存储，得到统一资源地址，如 `oss://guji-bucket/book/10086/page_0001.tif`（或文件系统相对路径 `data/images/10086/0001.tif`）→ 返回给编排服务；
- 编排服务调用 S6 将地址写入 `image_file.storage_path`，与 `book_id`、`page_no` 形成关联；OCR 服务凭 image_id 反查 storage_path 取影像；
- 存储地址采用"存储类型前缀 + 桶/目录 + 业务键"的规范路径（含 book_id），即使更换底层存储，只需由 S2 统一转换地址，其他服务无感。

### 3.3.4 文件访问权限与古籍权限一致

1. **不发直链，发受控链接**：影像一律不暴露对象存储原始地址。前端请求影像时先访问平台接口，S1 鉴权服务判定"用户权限级别 ≥ 资源 access_level"；
2. **通过校验后由 S2 生成限时签名 URL**：开放资源 URL 有效期较长（如 2 小时），涉密资源有效期短（如 5 分钟）且绑定用户；匿名访客请求 level≥1 资源时直接 403，不生成任何 URL；
3. **下载与浏览分离**：涉密资源仅允许在线浏览（返回加水印的低分辨率代理图），不开放原图下载接口；
4. **日志闭环**：影像访问事件同样进入 S5 操作日志，涉密影像的每次访问都可追溯到人、时间、IP。

---

# 第四部分　系统架构图

## 4.1 系统总体架构图

```mermaid
flowchart TB
    subgraph UL[用户层]
        A1[档案管理员]
        A2[研究人员]
        A3[匿名访客]
    end

    subgraph GATE[接入层]
        GW[平台统一网关\n鉴权 / 路由 / 限流]
    end

    subgraph SL[服务层]
        subgraph ORCH[编排服务]
            S10[S10 古籍数字化流程编排服务]
        end
        subgraph BIZ[业务服务]
            S6[S6 元数据管理服务]
            S7[S7 文献检索服务]
            S8[S8 专题汇编服务]
            S9[S9 资源共享服务]
        end
        subgraph CAP[基础能力服务]
            S1[S1 用户认证与权限服务]
            S2[S2 文件存储服务]
            S3[S3 OCR 识别服务\n内含 OCR 引擎适配器]
            S4[S4 实体标注服务]
            S5[S5 操作日志服务]
        end
    end

    subgraph DL[数据层]
        DB1[(元数据库 MySQL\n古籍/影像登记/OCR/标注)]
        DB2[(用户权限库\n用户/角色/权限/日志)]
        MQ[消息队列 RabbitMQ]
        OSS[对象存储 / 文件系统\n古籍影像原图]
        IDX[检索索引库\n元数据+OCR 全文索引]
    end

    subgraph EXT[外部系统]
        E1[学校图书馆门户]
        E2[学术成果系统]
        E3[第三方 OCR 引擎]
    end

    A1 & A2 & A3 --> GW
    E1 & E2 --> GW
    GW --> S10
    GW --> S6 & S7 & S8 & S9
    S10 --> S2 & S3 & S4 & S6 & S7 & S9
    S6 & S7 & S8 & S9 --> S1
    S3 -->|适配器调用| E3
    S2 --> OSS
    S3 --> OSS
    S6 --> DB1
    S7 --> IDX
    S7 --> S6
    S8 --> DB1
    S9 --> DB1
    S1 --> DB2
    S5 --> DB2
    S6 & S7 & S8 & S10 -->|异步事件| MQ
    MQ --> S5
    MQ --> S10
    MQ --> S7
    S7 --> IDX
```

说明：服务层内部严格分层——业务服务与编排服务不直接写用户权限库与对象存储，分别经由 S1、S2；只有被授权的服务访问各自的数据组件，避免"所有服务都直连数据库"。

## 4.2 SOA 服务关系图

```mermaid
flowchart LR
    subgraph 编排服务
        S10[S10 流程编排服务]
    end
    subgraph 业务服务
        S6[S6 元数据管理]
        S7[S7 文献检索]
        S8[S8 专题汇编]
        S9[S9 资源共享]
    end
    subgraph 基础能力服务
        S1[S1 认证与权限]
        S2[S2 文件存储]
        S3[S3 OCR 识别]
        S4[S4 实体标注]
        S5[S5 操作日志]
    end
    MQ{{消息队列}}
    OCRADP[[OCR 引擎适配器]]
    EXT[第三方 OCR 引擎]

    S9 ==同步==> S6
    S9 ==同步==> S7
    S9 ==同步==> S8
    S7 ==同步==> S6
    S8 ==同步==> S6
    S8 ==同步==> S7
    S10 ==同步==> S2
    S10 ==同步==> S6
    S10 ==同步==> S3
    S10 ==同步==> S4
    S10 ==同步==> S9
    S6 & S7 & S8 & S9 & S10 ==鉴权==> S1
    S3 --- OCRADP
    OCRADP ==> EXT

    S6 -.发布操作事件.-> MQ
    S7 -.发布操作事件.-> MQ
    S8 -.发布操作事件.-> MQ
    S10 -.发布流程事件\n影像就绪/OCR完成/发布.-> MQ
    MQ -.消费事件落库.-> S5
    MQ -.消费影像就绪.-> S10
    MQ -.消费古籍已发布\n刷新索引.-> S7
```

图中：`==>` 表示同步 HTTP 调用，`-.->` 表示异步消息，`---` 表示内部模块关系。异步链路集中在三类事件：操作留痕（→S5）、影像流水线推进（→S10）、发布后索引刷新（→S7）。

## 4.3 E-R 图

见 3.1.5 节 Mermaid E-R 图（实体、主外键与关系与 3.2 节数据表一一对应：图中每个 PK/FK 均能在对应数据表中找到同名字段；多对多联系 USER_ROLE、ROLE_PERMISSION、COMPILATION_BOOK 在图中以独立关联实体呈现，与 3.2.5、3.2.7 节关联表一致）。

---

# 第五部分　总结

本实验围绕"古籍文献数字化平台"完成了一次完整的 SOA 系统设计与数据层设计，核心设计决策及其理由如下：

1. **服务分层清晰**：10 个服务划分为基础能力（S1~S5）、业务（S6~S9）、编排（S10）三层。OCR 与实体标注被设计为与"古籍"概念无关的能力服务，天然满足"可复用"约束，也为后续接入地方志、族谱铺平了道路——新资源类型只需扩展 `resource_type` 与分类字典，能力服务零修改。
2. **解耦手段具体可落地**：统一 REST+JSON 契约、OCR 引擎适配器（可替换引擎）、服务内 DAO 层隔离数据库（可更换数据库）、消息队列承担日志旁路与流水线推进。三类异步事件（操作留痕、影像流水线、索引刷新）均给出了"为何异步"的业务理由。
3. **数据层与服务层严格对应**：13 个实体、13 张表与 E-R 图逐字段对应；三级权限通过"权限项携带 access_level + 资源 access_level 比对"实现，无需额外模型；OCR 与标注均以版本号支持修改留痕；操作日志覆盖操作者、时间、对象类型、对象 ID、操作类型五要素。
4. **大文件外置存储**：影像不入库，数据库只存 storage_path 引用，通过受控签名 URL + 鉴权比对保证"文件访问权限与资源权限一致"，涉密资源额外限制为"仅在线浏览、禁止下载"。

**假设与遗留事项**：①假定技术栈为 MySQL 8.0 + RabbitMQ + 对象存储，实际选型可按学校已有设施调整；②检索全文索引假定使用独立索引库（如 Elasticsearch 或 MySQL 全文索引），由消息事件驱动同步；③匿名访客在实现上映射为受限系统账号以复用同一套鉴权模型；④消息重复消费问题在日志与索引刷新两个场景均为幂等操作，风险可控，流水线事件建议引入任务状态机去重。

通过本实验可以看到，SOA 的价值不在于引入多少中间件，而在于**用契约约束依赖、用分层收敛流程知识、用数据所有权划清边界**——这三点在本平台的服务划分、接口设计与表结构设计中得到了一致体现。
