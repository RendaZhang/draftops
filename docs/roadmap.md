# DraftOps Roadmap

## 1. 文档目的

本文档用于定义 DraftOps 的阶段性路线图（Roadmap），帮助项目在产品定位、架构演进与执行优先级之间保持一致。

它主要回答以下问题：

- DraftOps 接下来按什么顺序推进？
- 每个阶段最重要的目标是什么？
- 每个阶段应该做什么，不应该做什么？
- 什么情况下可以进入下一阶段？
- 如何避免项目在早期失焦或过度工程化？

本文档应与以下文档保持一致：

- `docs/project-plan.md`
- `docs/product-positioning.md`
- `docs/architecture-overview.md`
- `AGENTS.md`

---

## 2. 路线图总原则

DraftOps 的路线图遵循以下原则。

### 2.1 先做窄而强，再做广而全
先做一个非常清晰、非常可解释、非常有辨识度的核心产品，  
再逐步扩展能力边界，而不是一开始做“全能型写作平台”。

### 2.2 先验证核心写作闭环，再扩展外围能力
先验证以下最小闭环是否成立：

- 文档编辑
- 大纲生成
- 章节推进
- 局部改写
- 版本保留
- Markdown 导出

只有闭环成立后，再扩展 research、协作、workflow 等能力。

### 2.3 先保持架构简单，再按痛点升级复杂度
先采用简单、清晰、可维护的系统形态，  
等真实需求出现后，再逐步升级到 worker、协作层、状态化工作流等更复杂架构。

### 2.4 产品定位与架构路线必须同步演进
DraftOps 不是只做产品路线图，也不是只做架构路线图。  
它的 roadmap 必须同时回答：

- 当前最该服务谁
- 当前最该做什么能力
- 当前最合适的系统形态是什么

---

## 3. 路线图总览

DraftOps 当前建议按以下 5 个阶段推进：

- **Phase 0：Repository Initialization**
- **Phase 1：Project Definition and MVP Framing**
- **Phase 2：Core Writing Flow MVP**
- **Phase 3：Research Workspace and Async Evolution**
- **Phase 4：Collaboration and Stateful Editorial Workflows**

这 5 个阶段分别对应：

- 从零开始搭项目骨架
- 把方向定清楚
- 跑通最小写作闭环
- 增强研究与异步能力
- 演进为更强的协作与长流程系统

---

## 4. Phase 0：Repository Initialization

## 4.1 阶段目标

建立 DraftOps 的最初项目骨架，使其具备：

- 明确的项目名称
- 初始仓库结构
- 初始文档骨架
- Agent 协作规则
- 项目总计划的承载位置

这是项目从“想法”进入“可持续推进状态”的起点。

## 4.2 本阶段核心产出

本阶段应完成：

- GitHub 仓库创建
- 项目 README 初始化
- `docs/` 目录初始化
- `AGENTS.md` 初始化
- `CONTRIBUTING.md` 初始化
- ADR 目录初始化
- `project-plan.md`、`product-positioning.md`、`architecture-overview.md`、`roadmap.md` 初稿建立

## 4.3 本阶段不追求的内容

本阶段不追求：

- 复杂代码结构
- 实现细节设计
- CI/CD
- 复杂 issue 模板
- 技术栈定稿
- 可运行产品原型

## 4.4 完成标志

当以下条件满足时，可以认为 Phase 0 完成：

- 仓库创建完成并推送到 GitHub
- 关键根文档与 docs 骨架已经建立
- 项目核心使命、当前定位与架构方向已有文字化表达
- Agent 协作角色已被明确记录

---

## 5. Phase 1：Project Definition and MVP Framing

## 5.1 阶段目标

将 DraftOps 从“初始化仓库”推进到“方向明确、MVP 范围清晰、可进入执行准备”的状态。

这一阶段最重要的不是写代码，而是把下面几件事定清楚：

- 项目到底是什么
- 当前服务谁
- 当前不服务谁
- MVP 做什么
- MVP 不做什么
- 架构第一阶段怎么起步

## 5.2 产品定位目标

在本阶段，DraftOps 的定位应明确为：

> **面向技术作者的开源文章开发环境**

这一定义需要在 README、docs 与后续沟通中保持一致。

## 5.3 架构目标

本阶段应明确 DraftOps 第一阶段采用：

> **模块化单体（Modular Monolith）**

并明确至少以下模块边界：

- documents
- outlines
- ai actions
- versions
- export
- shared

## 5.4 本阶段核心产出

本阶段建议完成以下成果：

### 产品与计划
- `docs/project-plan.md`
- `docs/product-positioning.md`
- `docs/architecture-overview.md`
- `docs/roadmap.md`

### 决策记录
- `docs/adr/0001-doc-first-product.md`
- `docs/adr/0002-modular-monolith-first.md`

### MVP 定义
至少明确：
- MVP 功能列表
- 非目标（non-goals）
- 第一阶段成功标准
- 进入实现前的任务拆分原则

## 5.5 本阶段不追求的内容

本阶段不追求：

- 完整实现方案
- 多人协作设计
- 复杂 research 流程
- 复杂 AI orchestration
- 复杂数据基础设施
- 所有未来阶段的细节一次性写完

## 5.6 完成标志

满足以下条件时，可以进入 Phase 2：

- DraftOps 的一句话定位清晰稳定
- MVP 范围与非目标明确
- 当前阶段架构形态清晰
- 至少已有一版可执行的里程碑思路
- 文档足以约束后续实现方向

---

## 6. Phase 2：Core Writing Flow MVP

## 6.1 阶段目标

实现 DraftOps 的最小可用核心写作闭环（Core Writing Flow MVP）。

本阶段的重点不是做“很多功能”，而是跑通一个真实可用的技术写作工作流。

## 6.2 本阶段核心问题

本阶段要回答的核心问题是：

> 技术作者是否愿意使用 DraftOps 来完成一篇真实文章的核心写作过程？

## 6.3 本阶段推荐功能范围

本阶段建议优先实现以下功能：

### 文档基础
- 创建文档
- 编辑文档
- 基本文档元数据管理

### 大纲能力
- 从主题或意图生成初始大纲
- 编辑大纲
- 章节结构调整

### AI 写作动作
- 章节级起草辅助
- 选区改写
- 扩写段落
- 压缩段落
- 风格调整（基础级）

### 版本能力
- 对重要 AI 改动生成版本快照
- 基础版本回退
- 基础差异比对

### 导出能力
- Markdown 导出

## 6.4 本阶段产品目标

本阶段产品上要形成的体验是：

- 用户可以从一个想法开始
- 生成一个初始大纲
- 按章节推进内容
- 对局部内容进行 AI 改写
- 查看并保留关键版本
- 最终导出文章

也就是：

> 从“想法”到“结构化成文”的最小闭环成立。

## 6.5 本阶段架构目标

本阶段建议保持：

- 一个主要应用
- 一个主要数据库
- 清晰的模块边界
- 单 AI Action Layer
- 不引入 worker
- 不引入实时协作
- 不引入复杂工作流引擎

## 6.6 本阶段不追求的内容

本阶段不追求：

- 多人实时协作
- review threads
- comments system
- fact-check automation
- research inbox 完整体系
- advanced export pipelines
- 多平台发布
- 向量检索体系
- 多 Agent 编排

## 6.7 本阶段成功标志

满足以下条件时，可以认为 Phase 2 成立：

1. 用户能独立完成一篇技术文章的基本写作过程
2. 大纲—章节—局部改写—版本—导出流程连贯
3. 系统结构没有因为 MVP 而失去边界
4. AI 行为被表达为具体写作动作，而不是泛聊天
5. 用户能感受到它和普通 AI 写作聊天工具的不同

---

## 7. Phase 3：Research Workspace and Async Evolution

## 7.1 阶段目标

在核心写作闭环成立后，增强 DraftOps 的研究与耗时任务能力，使其从“文章编辑器 + AI 改写”演进为更完整的“Writing IDE + Research Workspace”。

## 7.2 本阶段为何重要

对于技术作者和知识型长文作者来说，高质量文章通常不仅来自写作本身，还来自：

- 研究资料
- 参考来源
- 笔记整理
- 事实确认
- 上下文沉淀

因此，本阶段的重点是把“写作前后的上下文工作”纳入产品体系。

## 7.3 本阶段推荐能力

### Research Workspace
- source items
- research notes
- references / links
- source summaries
- evidence-like cards（初步）

### Async Jobs
将耗时动作逐步拆到后台执行，例如：
- 导出任务
- 长耗时 AI 写作动作
- research processing
- indexing tasks

## 7.4 本阶段架构演进目标

本阶段建议从：

> 模块化单体

演进到：

> 模块化单体 + Worker

也就是：
- 保持一个仓库
- 保持共享领域模型
- 引入后台任务进程
- 通过简单队列或任务机制处理异步能力

## 7.5 本阶段产品定位扩展

如果 Phase 2 成立，本阶段可以开始逐步从：

> 面向技术作者

外扩到：

> 面向知识型长文创作者的写作开发工作台

但仍然应保持主线不变，不应突然泛化为“面向所有人的写作平台”。

## 7.6 本阶段不追求的内容

本阶段仍然不优先追求：

- 复杂协作体系
- 企业级组织权限
- 多租户 SaaS 化
- 复杂状态机编排
- 自动化发布流水线全家桶

## 7.7 本阶段成功标志

满足以下条件时，可认为 Phase 3 成立：

1. 用户不再只是在文档里写，而是在产品内整理研究材料
2. 研究资料与正文之间开始形成明确关系
3. 耗时操作不再阻塞主写作体验
4. 系统仍保持清晰模块边界，没有因为异步能力而变乱
5. 产品价值开始从“编辑器增强”升级为“写作工作台”

---

## 8. Phase 4：Collaboration and Stateful Editorial Workflows

## 8.1 阶段目标

在单人高质量写作与研究工作流都成立之后，进一步增强 DraftOps 的协作与长流程编辑能力，使其能够支持更复杂的写作生产模式。

## 8.2 本阶段可能引入的能力

### Collaboration
- collaborative editing
- comments
- review threads
- reviewer workflow
- presence awareness

### Stateful Editorial Workflows
- long-running editorial flows
- human approval nodes
- fact-check flows
- publish flows
- revision pipelines

## 8.3 本阶段架构演进目标

本阶段可能引入：

### 协作层
- 实时协作同步层
- 协作态与持久化态分离

### 状态化工作流层
- stateful workflow orchestration
- long-running jobs
- richer execution states
- human-in-the-loop approval points

## 8.4 本阶段产品定位扩展

在这一阶段，DraftOps 可以逐步扩展为：

> 面向内容团队的协作式文章开发平台

但扩展应建立在已有核心能力稳定成立的基础上，而不是提前为团队场景重写整个系统。

## 8.5 本阶段不追求的内容

即使进入这一阶段，也不意味着必须立刻变成：

- 企业级内容管理大平台
- 通用知识管理套件
- 营销自动化中台
- 全能团队办公系统

DraftOps 仍然应坚持“文章开发环境”这一主线。

## 8.6 本阶段成功标志

满足以下条件时，可认为 Phase 4 方向成立：

1. 单人写作模型向团队协作自然延伸，而不是硬拼功能
2. 审阅、评论、协作没有破坏文档结构与版本体系
3. 更复杂的流程具备明确状态与人工控制点
4. 协作与工作流增强后，产品仍然保持高辨识度

---

## 9. 阶段之间的进入条件

为了避免“功能堆积式推进”，DraftOps 不应仅靠“想做更多事”进入下一阶段。  
每个阶段的推进都应满足进入条件。

### 从 Phase 0 → Phase 1
进入条件：
- 仓库和文档骨架已建立
- Agent 角色已明确
- 项目已有文字化方向

### 从 Phase 1 → Phase 2
进入条件：
- 定位明确
- MVP 范围明确
- 当前架构原则明确
- 关键文档已完成首版

### 从 Phase 2 → Phase 3
进入条件：
- 核心写作闭环成立
- 单人技术写作体验已被验证
- MVP 的核心价值已清晰体现

### 从 Phase 3 → Phase 4
进入条件：
- 研究与异步能力已明显提升产品价值
- 单人工作台已足够稳定
- 协作或长流程需求来自真实使用，而不是假设

---

## 10. 当前阶段的优先级解释

在当前时点，DraftOps 仍处于：

> **Phase 0 / Phase 1 之间**

也就是：
- 仓库与文档骨架正在建立
- 项目总计划、定位与架构方向正在落文档
- 还没有进入具体实现阶段

因此，当前最该做的事情不是扩很多功能，而是：

1. 定清方向
2. 建立文档约束
3. 形成 MVP 边界
4. 准备进入实现前的执行拆分

---

## 11. 当前阶段建议的近期顺序

在接下来的近期推进中，建议按以下顺序继续：

### 11.1 文档收敛
优先完成：
- `docs/project-plan.md`
- `docs/product-positioning.md`
- `docs/architecture-overview.md`
- `docs/roadmap.md`

### 11.2 决策记录
补充：
- `docs/adr/0001-doc-first-product.md`
- `docs/adr/0002-modular-monolith-first.md`
- 后续可加：
  - `0003-single-agent-with-tools.md`
  - `0004-version-snapshots-before-block-patches.md`

### 11.3 MVP 执行准备
继续明确：
- 第一阶段仓库结构
- 第一阶段模块边界
- 第一阶段数据对象
- 第一阶段 AI action contract
- 第一阶段版本策略
- 第一阶段验收标准

### 11.4 再进入实现准备
文档和边界足够清晰后，再开始具体代码初始化与实现规划。

---

## 12. 当前阶段明确延后的事项

为了保护节奏，当前阶段建议明确延后以下事项：

- 实时协作
- comments/review threads
- 插件系统
- fact-check automation
- 多 Agent orchestration
- 向量数据库与复杂检索体系
- 多平台发布流水线
- 企业权限体系
- 多租户设计

这些能力可能在未来有价值，但都不应抢在核心写作闭环之前。

---

## 13. 路线图对执行的约束作用

本路线图不是一个“愿望清单”，而应对项目执行产生真实约束。

每当要新增能力、扩大范围或升级架构时，都应检查：

1. 它属于哪个阶段？
2. 当前是否已满足进入该阶段的条件？
3. 它是否会伤害当前核心体验？
4. 它是否会模糊 DraftOps 的定位？
5. 它是否只是“听起来更高级”，而不是“当前真正需要”？

只有当这些问题大多得到正向回答时，才应推进。

---

## 14. 可能的里程碑映射建议

为了方便后续执行，路线图可以逐步映射成里程碑。

### Milestone 0：Repository Initialization
对应：
- Phase 0

### Milestone 1：Project Definition
对应：
- Phase 1 的方向与边界收敛

### Milestone 2：Core Writing Flow Design
对应：
- Phase 1 到 Phase 2 过渡准备

### Milestone 3：Core Writing Flow MVP
对应：
- Phase 2

### Milestone 4：Research Workspace Foundation
对应：
- Phase 3 前半段

### Milestone 5：Async and Extended Editorial Support
对应：
- Phase 3 后半段

### Milestone 6：Collaboration and Workflow Exploration
对应：
- Phase 4

---

## 15. 当前阶段的成功判断方式

当前阶段不应以“代码量”判断进展，而应以“清晰度和可执行性”判断进展。

当前最重要的成功信号包括：

1. 项目定位表达越来越稳定
2. 文档之间互相一致
3. MVP 与非目标越来越清楚
4. 团队或 Agent 在讨论功能时有共同边界
5. 可以明确说出“下一步该做什么，不该做什么”

---

## 16. 总结

DraftOps 的路线图不是为了追求“做得快”，而是为了保证：

- 项目方向始终清晰
- 功能扩展有节奏
- 架构复杂度与真实需求同步增长
- 产品定位不会在早期失焦
- 每个阶段都能形成有价值的成果

DraftOps 应始终按照以下逻辑推进：

- 先初始化项目
- 再收敛定位与架构
- 再跑通核心写作闭环
- 再扩展 research 与 async 能力
- 最后再考虑协作与复杂工作流
