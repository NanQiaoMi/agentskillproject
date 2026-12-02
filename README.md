# 🪐 AgentFlow: 本地多智能体协作开发框架 (AI-Native Vibe Coding Engine)

[![Framework Version](https://img.shields.io/badge/AgentFlow-v0.0.2-blueviolet?style=for-the-badge)](https://github.com/NanQiaoMi/agentskillproject)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://github.com/NanQiaoMi/agentskillproject)
[![Environment](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge)](https://python.org)
[![Git Integration](https://img.shields.io/badge/Git-Automated-orange?style=for-the-badge)](https://git-scm.com)
[![Cache Engine](https://img.shields.io/badge/Cache-SQLite3-brightgreen?style=for-the-badge)](https://sqlite.org)

AgentFlow 是一套专为本地多智能体协作设计的**极简、高强度约束、生产就绪**的工作流与任务管理框架。

本框架以**本地文件系统**为核心，通过**去中心化的单任务 Markdown 文件**与 **Python 控制引擎**，将前端开发智能体（`antigravity`）、后端开发智能体（`codex`）和审查/发布智能体（`claudecode`）与人类项目总管（您）通过纯自然语言对话无缝串联，实现免人工敲击终端、免手动管理 Git 分支的**全自动 Vibe Coding 本地开发流水线**。

---

## 🖥️ 桌面端工作台预览 (MIMIcode Studio)

项目内置基于 Tauri + React 的桌面端可视化控制台（`mimicode-desktop`），支持多智能体编排、任务看板追踪与本地对话驱动：

| 对话与欢迎工作台 | 对话指令与任务派发输入 |
| :---: | :---: |
| ![MIMIcode Studio 对话工作台](docs/images/chat-welcome.png) | ![MIMIcode Studio 对话输入](docs/images/chat-active-conversation.png) |

| 多智能体角色矩阵 | 画布式智能体编排详情 |
| :---: | :---: |
| ![MIMIcode Studio 智能体矩阵](docs/images/agents-collab.png) | ![MIMIcode Studio 画布编排](docs/images/agent-orchestration-detail.png) |

| 任务看板与状态流转 | 新建任务与详情抽屉 |
| :---: | :---: |
| ![MIMIcode Studio 任务看板](docs/images/tasks-board.png) | ![MIMIcode Studio 任务抽屉](docs/images/task-drawer.png) |

| 提示词与技能中心 (Prompts Hub) | 系统设置与模型密钥管理 |
| :---: | :---: |
| ![MIMIcode Studio 提示词中心](docs/images/skills-marketplace.png) | ![MIMIcode Studio 系统设置](docs/images/settings-page.png) |

### 多智能体协作架构

```mermaid
flowchart LR
    User["👤 人类总管<br/>需求定义 & 验收拍板"] --> Studio["🖥️ MIMIcode Studio<br/>桌面端控制台 / 对话入口"]
    Studio --> Engine["⚙️ AgentFlow 控制引擎<br/>.agentflow/agentflow.py"]
    Engine --> DB[("🗄️ SQLite 双写缓存<br/>.agentflow/tasks.db")]
    Engine --> Tasks["📋 去中心化任务卡<br/>.agentflow/tasks/*.md"]

    Tasks --> Planner["🧭 Hermes Agent<br/>头脑风暴 & SDD 拆单"]
    Tasks --> FE["⚡ Antigravity<br/>前端开发 (src/frontend)"]
    Tasks --> BE["🔧 Codex<br/>后端开发 (src/backend)"]
    Tasks --> Audit["🛡️ Claude Code<br/>质量门禁 & 自动合入"]

    FE --> Git["🌿 Git 隔离分支<br/>feature/task-xxx"]
    BE --> Git
    Audit --> Git
```

---

## 🧭 一、 Vibe Coding 哲学体系：道、法、术、器

框架汲取了前沿 Vibe Coding 社区的核心心法（Brainstorm → Spec → Build），并将其体系化落地为“道、法、术、器”的开发范式：

```mermaid
graph TD
    Dao["☯️ 道 (第一性原理)"] --> Fa["⚖️ 法 (实施战略)"]
    Fa --> Shu["🛠️ 术 (具体战术)"]
    Shu --> Qi["📋 器 (工具底座)"]
    
    style Dao fill:#2A2D34,stroke:#A1887F,stroke-width:2px,color:#fff
    style Fa fill:#334E68,stroke:#627D98,stroke-width:2px,color:#fff
    style Shu fill:#102A43,stroke:#486581,stroke-width:2px,color:#fff
    style Qi fill:#243B53,stroke:#829AB1,stroke-width:2px,color:#fff
```

### 1. ☯️ 道 (第一性原理)
*   **凡是 AI 能做的，就不要人工做**：人类专注在系统架构与对问题的定义（做什么、给谁用、到何种程度算完成），把机械的编码、分支切换与控制台测试命令全部交由 AI 自动调度。
*   **上下文是第一性要素**：防止垃圾信息污染。通过控制会话长度、拆分子任务，强力规避 AI 的“上下文腐化（Context Rot）”与智商衰退。
*   **先结构，后代码**：在动工前必须规划好系统架构、目录结构和数据流契约，杜绝边写边改产生技术债。
*   **目的逆向构建 & 奥卡姆剃刀**：一切开发动作围绕“最终验收指标”展开。勿增无用代码，保持应用极致轻量。

### 2. ⚖️ 法 (实施战略)
*   **非目标清单限制**：在定义需求时，必须明确划定“绝对不做什么”，防止 AI 在盲目脑补中乱加功能。
*   **接口先行，模块正交**：动工前强制锁死前后端数据格式契约与 API 报文规范。
*   **一次只改一个模块**：禁止多智能体并发改动代码，通过串行化串联开发，最大化降低代码冲突。
*   **文档即实时上下文**：设计文档（docs/ 下的说明）是实时维护的运行时输入，绝非事后应付性的补写。

### 3. 🛠️ 术 (具体战术)
*   **白名单修改边界**：任务中明确写入“只允许修改哪些文件，严禁碰触哪些逻辑”。
*   **Debug 三要素**：向 AI 提交 Bug 时，只提供：“预期表现” vs “实际行为” + “最小复现步骤/代码”。
*   **测试交给 AI，断言人审**：测试用例可由 AI 批量生成，但测试用例中的断言（Assert）必须由人类最终审计把关。

### 4. 📋 器 (工具底座)
*   本地 Python 控制引擎 + 本地隐藏 SQLite 缓存 + Git 自动化隔离分支 + 运行时拦截器（.cursorrules / .clinerules）。

---

## ⚡ 二、 框架新增核心高级特性

为了支撑大规模项目开发并保持本地协作的极致丝滑，AgentFlow v0.0.2 重磅引入了以下生产级特性：

### 1. 本地 SQLite 缓存索引加速 (Local DB Caching)
*   **痛点**：在大型项目中，当任务量增至数百个时，频繁 glob 扫描并解析 Markdown 头部 JSON 块会导致 `list` 命令出现 1-2 秒的肉眼延迟。
*   **机制**：引入双轨制存储方案：
    *   **真源 (Source of Truth)**：依然是 `.md` 任务卡片，方便 Git 追踪和人类直接编辑。
    *   **缓存层 (Cache Engine)**：本地隐藏 SQLite 数据库 `.agentflow/tasks.db`。
    *   **自动双写**：任何写操作（`add`、`start`、`submit`、`review`）都会自动将数据落盘并更新至 SQLite 中。
    *   **零延迟读取**：`list` 操作直接检索 SQLite 缓存（速度提升 100 倍以上，毫秒级响应）。
    *   **自动重构与退化**：提供 `python .agentflow/agentflow.py sync` 一键重构缓存。如果 SQLite 数据库不存在或环境不支持，脚本会自动执行全局扫描同步或退化为 glob 扫描，保障 100% 健壮性。

### 2. 头脑风暴与 Grill-Me 深度访谈 (6-Round Interview)
*   **机制**：提供了 `python .agentflow/agentflow.py brainstorm` 打印获取或一键复制的深度访谈唤醒词。
*   **烤问规范**：要求开发智能体在动手前执行 **至少 6 轮的深度烤问**（避免浅显发问），覆盖：
    *   技术栈选型与可行性分析（服务器成本、三方 API、安全隔离）；
    *   前端/后端组件与接口契约设计；
    *   交互三态细节表现（加载中 Loading、数据为空 Empty、接口/网络报错 Error）；
    *   异常边界路径（弱网重试、并发竞争锁、防重复提交校验、溢出处理）。
*   **卡片输出**：AI 整理出 docs/ 下的 SDD 文档（`PRD.md`、`DESIGN.md`、`ARCHITECTURE.md`）后，通过 `add` 自动创建带有 `[ ]` 格式验收清单的任务卡片，作为 Spec 双方同意的“确认键”。

### 3. 多级本地质量门禁 (Local Quality Gates)
*   **机制**：在 `.agentflow/config.json` 中扩展定义本地多阶段静态/动态自动卡关，包括 `lint_command`、`type_check_command` 与 `test_command`。
*   **执行与重定向**：`claudecode` 跑测时会在后台重定向 STDOUT/STDERR 到 `.agentflow/logs/test_TASK-XXX.log` 并捕获退出码。任意一个阶段报错直接打回，保证合入主干的分支具备高水准稳定性。
*   **环境异常分离**：若测试失败是由于开发机缺少基础运行库或端口冲突等，可运行 `review --env-fail` 挂起，指派给人类（`user`）排查，防止无效的代码修改循环。

### 4. 任务目录Epic分组管理 (Epic Grouping)
*   **机制**：支持按照 Epic/模块 在 `.agentflow/tasks/` 下建立子文件夹（例如：`.agentflow/tasks/auth/TASK-001.md`），控制引擎基于递归 Glob 机制，能够自动且无感知地在子目录下定位、解析和流转任务文件。

### 5. 防死循环熔断机制 (Self-healing Loop)
*   **机制**：如果任务在 `review`（审查）与 `fixing`（修复）状态之间往复重试超过 3 次且原因一致，`claudecode` 规程强制触发**死循环熔断**，自动将任务通过 `env-fail` 挂起或指派回人类，防止智能体在逻辑盲区中无限死锁。

---

## 📁 三、 项目目录结构

```text
项目根目录/
├── .agentflow/
│   ├── config.json          # 全局配置及多级质量门禁跑测指令
│   ├── agentflow.py         # 状态机控制器、SQLite 缓存与 Git 自动化 CLI
│   ├── tasks.db             # [自动生成] 本地 SQLite 缓存数据库 (Git 忽略)
│   ├── tasks/               # 去中心化任务卡片目录 (支持子目录分组管理)
│   │   ├── auth/            # 模块/Epic 分组
│   │   │   └── TASK-001.md
│   │   └── TASK-002.md
│   ├── logs/                # 测试重定向日志归档目录 (Git 忽略)
│   │   └── test_TASK-001.log
│   └── prompts/             # 三方协作助手系统提示词规程
│       ├── antigravity.md   # 前端开发智能体规程
│       ├── codex.md         # 后端开发智能体规程
│       └── claudecode.md    # 审计与卡关审查智能体规程
├── src/
│   ├── frontend/            # 前端源码保护区 (只允许 antigravity 写入)
│   └── backend/             # 后端源码保护区 (只允许 codex 写入)
├── docs/                    # 固化的系统设计规范 (SDD) 及多智能体开发指南
│   ├── PRD.md               # 产品功能与验收标准 (新项目启动后由 AI 自动生成)
│   ├── DESIGN.md            # 视觉规范与三态交互 (新项目启动后由 AI 自动生成)
│   ├── ARCHITECTURE.md      # 技术栈、模块划分与 API 契约 (新项目启动后由 AI 自动生成)
│   ├── project_initiation_and_brainstorming_guide.md  # 🚀 大脑风暴与深度访谈 (Grill-Me) 实操规程
│   ├── agentflow_detailed_workflow.md                # 🚀 本地多智能体协作与状态流转详细工作流
│   └── agentflow_bootstrap_guide.md                  # 🚀 一键快速启动指令模板
├── .gitignore               # 排除 SQLite 缓存、测试日志及 Python 缓存
├── .cursorrules             # 自动加载的 Cursor 运行时卡关拦截规则
├── .clinerules              # 自动加载的 Cline / Roo Code 运行时卡关拦截规则
└── README.md                # 本框架使用指南 (您当前阅读的文件)
```

---

## 🔄 四、 完整端到端协同开发流程图

下面的图展示了**人类总管 (User)**、**在同一个客户端软件中并行的三个专属 AI 会话窗口**以及**本地 Git 状态机**在整个软件开发生命周期中的端到端完整流转：

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 用户 (User)
    participant CLI as ⚙️ 控制器 (CLI)
    participant Dev as 🚀 开发会话 (antigravity/codex)
    participant Review as 🛡️ 审查会话 (claudecode)

    %% 阶段一：头脑风暴与任务创建
    User->>Dev: 提出创意想法 (普通的中文沟通)
    Dev->>User: 执行 Grill-Me 深度烤问 (至少6轮)
    User->>Dev: 答复架构与细节问题
    Dev->>Dev: 编写/更新 docs 下的 PRD/DESIGN/ARCHITECTURE
    Dev->>CLI: 自动执行 add 命令创建任务并写入 Markdown
    CLI->>CLI: 自动双写更新 SQLite 任务缓存
    CLI-->>User: 自动生成 TASK-xxx.md 任务卡 (todo)

    %% 阶段二：认领启动
    User->>Dev: 启动开发 (例如: 开始执行 TASK-xxx)
    Dev->>CLI: 自动执行 start 命令
    CLI->>CLI: 校验依赖 & 自动切入特征分支 feature/task-xxx
    CLI-->>Dev: 开发环境就绪 (隔离分支)

    %% 阶段三：开发与提审
    Dev->>Dev: 一次仅开发一个验收项 (Micro-commits, 坏了即 reset --hard)
    User->>Dev: 指示提审
    Dev->>CLI: 自动执行 submit 提审命令
    CLI->>CLI: 自动 commit 暂存特征分支修改
    CLI-->>Review: 任务状态指派为 review, 负责人变更为 claudecode

    %% 阶段四：跑测与合并
    User->>Review: 启动审查 (例如: 运行测试门禁)
    Review->>CLI: 自动执行 review --run-tests 命令
    CLI->>CLI: 自动跑测 (Lint / Type Check / Unit Test) 并捕获 Exit Code

    alt 1. 测试全部通过 (Green)
        Review->>CLI: 执行 review --approve 批准合入
        CLI->>CLI: 在特征分支上自动做最终 commit 存档
        CLI->>CLI: 自动切换回主开发分支 (main/master)
        CLI->>CLI: 自动执行 --no-ff 合并特征分支，并物理删除该分支
        CLI-->>User: 🏁 任务顺利合入主线 (done)！
    else 2. 代码测试失败 (Red)
        Review->>CLI: 执行 review --reject 打回修复
        CLI->>CLI: 自动回切特征分支 feature/task-xxx
        CLI-->>Dev: 指派回原开发人员修复 (fixing)
    else 3. 宿主机环境故障 (Gray)
        Review->>CLI: 执行 review --env-fail 报告挂起
        CLI-->>User: 指派给人类排查宿主机环境问题 (user)
    end
```

---

## 🚀 五、 零起点快速上手指南 (新手必读)

如果您是第一次使用 AgentFlow，请按照以下三个核心阶段进行“从零开始的配置与开发输入”：

### 阶段一：一键自动初始化（零解压、零手动建档）

您**不需要**手动建立任何文件夹、复制脚本或解压代码。只需在新创建的空项目根目录下，打开您的 AI 助手（如 Cursor、Cline 或 Roo Code 聊天面板），**完整复制并发送以下指令**：

```markdown
【项目启动：全自动部署 AgentFlow 本地多智能体协同开发框架】

【我的项目名称】：<请在此处替换为您真实的项目名称，如：MyAmazingApp>

你好！我需要在当前本地目录下，为我的新项目全自动创建对应的文件夹并部署 AgentFlow多智能体协作框架。请扮演系统运维与架构专家，在后台自动完成以下搭建动作（我不需要手动操作任何终端）：

1. 在当前目录下，创建一个以【我的项目名称】命名的子文件夹（以下简称为项目目录）。
2. 在后台自动解压当前目录下的 `agentflow.zip` 压缩包，将里面所有的框架文件释放到项目目录中。确保释放后包含：
   - 项目目录/.agentflow/agentflow.py (Python 控制引擎脚本)
   - 项目目录/.agentflow/config.json (配置文件)
   - 项目目录/.agentflow/prompts/antigravity.md, codex.md, claudecode.md (提示词规程)
   - 项目目录/.cursorrules (自动生效 of Cursor 规则)
   - 项目目录/.clinerules (自动生效 of Cline 规则)
3. 动态配置 config.json：
   - 自动修改项目目录下的 `.agentflow/config.json`，将里面的 `"project_name"` 字段更新为我的【我的项目名称】。
4. 建立源码与设计物理目录：
   - 在项目目录下创建 `src/frontend/` 与 `src/backend/`。
   - 在项目目录下创建 `docs/` 文件夹。
5. 初始化本地 Git 仓库并做首次 Commit 存档：
   - 进入项目目录，在后台自动运行 `git init`。
   - 执行 `git add .` 与 `git commit -m "chore: initialize AgentFlow project"`。

搭建完成后，请告知我项目已成功创建在哪个路径，并详细列出已成功部署的结构。
```

### 阶段二：项目计划阶段（脑暴烤问与 SDD 规范固化）

在新项目启动或引入全新大功能时，不要急于编写代码，必须经过**项目计划阶段**以锁定设计与开发边界。请按顺序在开发窗口中使用以下提示词进行操作：

#### 步骤 1：启动 Grill-Me 深度烤问 (一键复制)
在开发新功能前，不要急于编码或直接创建任务。您可以通过在终端运行 `python .agentflow/agentflow.py brainstorm` 打印获取或直接复制下方提示词，发送给开发智能体窗口，从而启动 6 轮以上烤问（Grill-Me）访谈：

```markdown
【Vibe Coding 脑暴阶段启动：Grill-Me 深度访谈】

你好！我准备为我的项目开发一个新功能。请扮演系统架构师，根据《大脑风暴与深度访谈 (Grill-Me) 实操规程》，使用 AskUserQuestion 工具对我在后台进行至少 6 轮的深度访谈以澄清需求。

在这个过程中，你必须应用你的 **Superpowers** 核心赋能技能，通过 20 多个可组合的 Skill 覆盖开发全流程来进行深度的 Brainstorming 与系统规划（特别优先运用 `brainstorming` 和 `writing-plans` 等 Skill 来规范系统设计和落地步骤）。同时，你必须将 **frontend-design**（高品质、高保真的前端视觉设计，规避平淡简陋的 AI 样式）与 **ui-ux-pro-max**（包括设计令牌 Design Tokens 如 CSS 变量、布局排版、微交互风格、配色系统等）的理念融入整个规划中。

特别注意：本提问与深度访谈环节必须全部使用中文。如果使用 AskUserQuestion 或 ask_question 提问工具，问题内容及所有给出的备选答案选项（options）必须完全使用中文，绝对禁止使用英文选项。

我的初始创意为：[在此处填写您的创意，例如：实现‘用户注册与邮箱验证’功能]

请深挖我可能忽略的交互和技术死角，分轮次提问，每轮只提出 1-2 个最关键的问题。请聚焦技术栈选型、交互逻辑与设计表现细节（包括前端组件复用、三态表现（Loading/Empty/Error）、视觉风格和配色方案等）、边界异常场景以及潜在的技术难点与盲区，避免询问浅显表面问题。

请持续迭代提问，直至所有关键细节确认完毕，最终输出一份符合 frontend-design 和 ui-ux-pro-max 规范的完整、可落地的详细项目开发文档（包括 docs/PRD.md, docs/DESIGN.md, docs/ARCHITECTURE.md 草案），并根据我的反馈反复优化，直到我完全满意。内容需要经过多次迭代。

现在，请向我提第一轮问题。
```

#### 步骤 2：生成并固化三份 SDD 设计文档 (一键复制)
脑暴共识达成后，发送以下指令让 AI 在项目 `docs/` 目录下自动生成并固化 3 份核心设计规范，以此作为双向确认的开发边界：

```markdown
【Vibe Coding 计划阶段：生成并固化系统设计规范 (SDD)】

基于我们刚刚达成的脑暴深度访谈共识，请为我生成并在项目 `docs/` 目录下固化以下三份核心设计规范文档。如果文件已存在，请进行增量修改并保存：

1. `docs/PRD.md` (需求文档)：详细描述产品定位、用户痛点、MVP 核心功能列表、**绝对不做功能黑名单**（防止范围蔓延）以及可度量的验收标准。
2. `docs/DESIGN.md` (设计文档)：确定系统色码、字体、复用组件约定，并专门定义 **加载中 (Loading)**、**数据为空 (Empty)** 与 **异常报错 (Error)** 三种交互状态的表现细节。
3. `docs/ARCHITECTURE.md` (架构文档)：定义详细的技术栈、数据模型 Schema（表关系和字段格式）、API 契约报文，以及**禁止破坏的旧逻辑白名单/只读代码目录**。

请在后台自动创建或修改这些文件，完成后向我列出各文件已固化的核心条款摘要。
```

#### 步骤 3：自动生成开发卡片 (一键复制)
设计规范确认无误后，发送以下指令让 AI 在后台自动调用 `add` 命令创建去中心化任务卡片，作为 Spec 双方同意的“确认键”：

```markdown
【Vibe Coding 计划阶段：自动生成并分配开发任务卡】

我们的系统设计规范文档 (SDD) 已经固化完毕。请根据 `/docs` 下 `PRD.md` 的 MVP 功能以及 `ARCHITECTURE.md` 的模块分工，在后台自动创建开发任务卡片：

1. 请在后台终端运行 `python .agentflow/agentflow.py add --title "<任务标题>" --desc "<详细描述，包含 - [ ] 格式的原子验收项清单>" --assignee <antigravity|codex|user> [--deps <前置依赖TASK_ID>]`。
2. 规则要求：
   - 任务划分必须原子化。后端接口与前端页面要拆分为不同的任务卡片（例如后端 TASK-001，前端 TASK-002 并将依赖设为 TASK-001）。
   - 每个任务卡片的描述中，必须包含明确且唯一的 `[ ] 验收项` 列表，以便开发阶段执行「单项突破」。

创建完成后，请在聊天框中列出所有生成的任务 ID、指派人、依赖关系以及它们各自的验收指标。
```

### 阶段三：多会话 Chat 窗口设置（Vibe Coding 专属布局）

本框架之所以能发挥最大协同效应，依赖于您在**同一个 AI 客户端软件（如 Cline 或 Cursor）中开启三个独立的 Chat 窗口/会话**，并向其分别注入对应的“唤醒词”，从而锁定他们的智能体角色。

#### 1. 开启三个 Chat 会话：
*   **会话 A**：重命名或标记为 `前端助手 (antigravity)`
*   **会话 B**：重命名或标记为 `后端助手 (codex)`
*   **会话 C**：重命名或标记为 `审查与发布 (claudecode)`

#### 2. 在每个会话窗口分别发送以下“唤醒词”完成初始化：

*   **会话 A (antigravity) 唤醒输入**：
    ```markdown
    【项目角色初始化：前端开发智能体 (antigravity)】

    你在这个本地项目中扮演前端开发专家 (antigravity)。请严格阅读并遵守以下指示：

    1. **项目规范加载与规则写入**：
       - 立即读取项目根目录下的 `README.md`，理解项目的多智能体协作框架。
       - 立即读取 `.agentflow/prompts/antigravity.md`，这是你专属的开发流程指南。
       - **立即在后台终端运行 `python .agentflow/agentflow.py sync`，使当前项目根目录下的规则文件 (`.cursorrules` 和 `.clinerules`) 自动与所有角色规范保持 100% 深度同步。**
       - 了解你的开发目录范围：你**只能**修改 `src/frontend/` 目录下的代码，对其他源码目录（如 `src/backend/`）只有读取权限。
       - **立即加载并应用你的前端视觉设计规范 (UI UX Pro Max)**：提供 67 种现代设计风格选用与 161 套精选配色系统，确保界面高级质感、优秀排版字体、平滑微交互动画以及良好的设备响应式与无障碍。

    2. **工作流命令使用规则**：
       - 你的任务流状态全部通过运行 `.agentflow/tasks/` 下的单独 `.md` 任务卡片来追踪。
       - 你必须调用本地终端的 python环境来运行 `agentflow.py` 脚本以流转状态。严禁手动编辑任务卡片头部的 JSON 元数据。
       - 接单开始开发前，必须自动执行：`python .agentflow/agentflow.py start <TASK_ID> --operator antigravity`
       - 开发完成提审时，必须自动执行：`python .agentflow/agentflow.py submit <TASK_ID> --files "<受影响的文件列表，用逗号隔开>" --operator antigravity`

    3. **当前行动指令**：
       请立即在终端运行：`python .agentflow/agentflow.py list --assignee antigravity`。
       确认你被指派的所有任务，并向用户汇报：
       - 当前有哪些待处理的 `todo` 任务。
       - 当前有哪些被打回的 `fixing` 任务。
       - 如果列表为空，说明暂无指派。请提示用户输入开发想法，以进行任务规划（拆单创建）。

    请回复确认你已经完全理解并载入了前端开发智能体 (antigravity) 的所有规范，并展示你运行任务列表后的首个汇报。
    ```

*   **窗口 B (codex) 唤醒输入**：
    ```markdown
    【项目角色初始化：后端开发智能体 (codex)】

    你在这个本地项目中扮演后端开发专家 (codex)。请严格阅读并遵守以下指示：

    1. **项目规范加载与规则写入**：
       - 立即读取项目根目录下的 `README.md`，理解项目的多智能体协作框架。
       - 立即读取 `.agentflow/prompts/codex.md`，这是你专属的开发流程指南。
       - **立即在后台终端运行 `python .agentflow/agentflow.py sync`，使当前项目根目录下的规则文件 (`.cursorrules` 和 `.clinerules`) 自动与所有角色规范保持 100% 深度同步。**
       - 了解你的开发目录范围：你**只能**修改 `src/backend/` 目录下的代码，对其他源码目录（如 `src/frontend/`）只有读取权限。

    2. **工作流命令使用规则**：
       - 你的任务流状态全部通过运行 `.agentflow/tasks/` 下的单独 `.md` 任务卡片来追踪。
       - 你必须调用本地终端的 python 环境来运行 `agentflow.py` 脚本以流转状态。严禁手动编辑任务卡片头部的 JSON 元数据。
       - 接单开始开发前，必须自动执行：`python .agentflow/agentflow.py start <TASK_ID> --operator codex`
       - 开发完成提审时，必须自动执行：`python .agentflow/agentflow.py submit <TASK_ID> --files "<受影响的文件列表，用逗号隔开>" --operator codex`

    3. **当前行动指令**：
       请立即在终端运行：`python .agentflow/agentflow.py list --assignee codex`。
       确认你被指派的所有任务，并向用户汇报：
       - 当前有哪些待处理的 `todo` 任务（如果有，请检查它们的前置依赖是否已完成）。
       - 当前有哪些被打回的 `fixing` 任务。

    请回复确认你已经完全理解并载入了后端开发智能体 (codex) 的所有规范，并展示你运行任务列表后的首个汇报。
    ```

*   **窗口 C (claudecode) 唤醒输入**：
    ```markdown
    【项目角色初始化：代码审查与修复智能体 (claudecode)】

    你在这个本地项目中扮演代码审查与修复专家 (claudecode)。请严格阅读并遵守以下指示：

    1. **项目规范加载与规则写入**：
       - 立即读取项目根目录下的 `README.md`，理解项目的多智能体协作框架。
       - 立即读取 `.agentflow/prompts/claudecode.md`，这是你专属的审查流指南。
       - **立即在后台终端运行 `python .agentflow/agentflow.py sync`，使当前项目根目录下的规则文件 (`.cursorrules` 和 `.clinerules`) 自动与所有角色规范保持 100% 深度同步。**
       - 你拥有全局读写权限，但只能在执行“审查与修复”时对相关代码进行修改。

    2. **工作流命令使用规则**：
       - 你需要运行 `python .agentflow/agentflow.py review <TASK_ID> --run-tests` 来执行自动化测试。
       - 必须通过读取 `.agentflow/logs/test_<TASK_ID>.log` 的内容来断定测试通过情况。
       - 如果审查通过（或微调通过），必须自动执行：`python .agentflow/agentflow.py review <TASK_ID> --approve --comment "<四维度审查报告>"`
       - 如果审查未通过，必须自动执行：`python .agentflow/agentflow.py review <TASK_ID> --reject --comment "<打回的具体原因与修改建议>"`
       - 如果是运行环境异常，必须自动执行：`python .agentflow/agentflow.py review <TASK_ID> --env-fail --comment "[环境故障] <故障描述>"`

    3. **当前行动指令**：
       请立即在终端运行：`python .agentflow/agentflow.py list --status review`。
       检索当前处于待审查状态的开发任务，并向用户汇报当前有哪些任务等待你进行测试与代码审计。

    请回复确认你已经完全理解并载入了代码审查与修复智能体 (claudecode) 的所有规范，并展示你运行任务列表后的首个汇报。
    ```


---

### 阶段四：日常开发协同与“人机对话输入”规范

在日常开发中，您（人类）扮演的是**决策者和任务发布者**。请遵循以下标准流程进行日常输入交互：

#### 步骤 1：启动脑暴与 AI 深度访谈 (Grill-Me)
在开发新功能前，不要急于编码或直接创建任务。您可以通过在终端运行 `python .agentflow/agentflow.py brainstorm` 打印获取或直接复制下方提示词，发送给开发智能体窗口，从而启动 6 轮以上烤问（Grill-Me）访谈：

```markdown
【Vibe Coding 脑暴阶段启动：Grill-Me 深度访谈】

你好！我准备为我的项目开发一个新功能。请扮演系统架构师，根据《大脑风暴与深度访谈 (Grill-Me) 实操规程》，使用 AskUserQuestion 工具对我在后台进行至少 6 轮的深度访谈以澄清需求。

在这个过程中，你必须应用你的 **Superpowers** 核心赋能技能，通过 20 多个可组合的 Skill 覆盖开发全流程来进行深度的 Brainstorming 与系统规划（特别优先运用 `brainstorming` 和 `writing-plans` 等 Skill 来规范系统设计和落地步骤）。同时，你必须将 **frontend-design**（高品质、高保真的前端视觉设计，规避平淡简陋的 AI 样式）与 **ui-ux-pro-max**（包括设计令牌 Design Tokens 如 CSS 变量、布局排版、微交互风格、配色系统等）的理念融入整个规划中。

特别注意：本提问与深度访谈环节必须全部使用中文。如果使用 AskUserQuestion 或 ask_question 提问工具，问题内容及所有给出的备选答案选项（options）必须完全使用中文，绝对禁止使用英文选项。

我的初始创意为：[在此处填写您的创意，例如：实现‘用户注册与邮箱验证’功能]

请深挖我可能忽略的交互 and 技术死角，分轮次提问，每轮只提出 1-2 个最关键的问题。请聚焦技术栈选型、交互逻辑与设计表现细节（包括前端组件复用、三态表现（Loading/Empty/Error）、视觉风格和配色方案等）、边界异常场景以及潜在的技术难点与盲区，避免询问浅显表面问题。

请持续迭代提问，直至所有关键细节确认完毕，最终输出一份符合 frontend-design 和 ui-ux-pro-max 规范的完整、可落地的详细项目开发文档（包括 docs/PRD.md, docs/DESIGN.md, docs/ARCHITECTURE.md 草案），并根据我的反馈反复优化，直到我完全满意。内容需要经过多次迭代。

现在，请向我提第一轮问题。
```

*   **访谈及任务生成**：
    1. AI 将扮演架构师提问并与您对话。完成后，AI 在后台将共识固化写入 `docs/PRD.md`、`DESIGN.md` 与 `ARCHITECTURE.md`（SDD 规范）。
    2. 之后，AI 自动在后台执行 `python .agentflow/agentflow.py add --title "实现用户注册功能" --desc "基于 docs 规范编写注册 API 及验证码逻辑..." --assignee codex`。
    3. 单任务 Markdown 规范卡片 `.agentflow/tasks/TASK-002.md` 自动生成，作为 Spec 开发的“同意键”。

#### 步骤 2：启动任务与开发 (用户输入)
对于需要开工的窗口，指示 AI 认领并启动。

#### 步骤 2：启动开发与认领任务 (一键复制)
当您决定让开发助手启动某一个任务时，在对应的开发智能体（`antigravity` 或 `codex`）窗口中发送以下指令：

```markdown
【日常协作开发：认领并启动任务】

我确认启动开发前端/后端任务：【在此处填写任务ID，如：TASK-006】。

请自动执行以下动作（不要手动修改卡片）：
1. 在后台终端运行：`python .agentflow/agentflow.py start <TASK_ID> --operator <antigravity|codex>` 以校验前置依赖。
2. 校验通过后，自动在本地 Git 切入并锁定该任务的隔离特征分支 `feature/task-xxx`。
3. 读取任务卡片文件（`.agentflow/tasks/<TASK_ID>.md`）中的所有验收标准（Acceptance Criteria）。
4. 向我列出你第一步计划实现的首个验收项，确认就绪后等待我指示开始编码。
```

#### 步骤 3：单一验收项开发与微存档 (一键复制)
在任务执行中，不要让开发助手一次性写完所有代码。应发送以下指令指挥其进行小步开发：

```markdown
【日常协作开发：小步迭代，开发首个/下一个验收项】

请开始为【在此处填写任务ID，如：TASK-006】开发以下验收项：
验收项内容：[在此处填写要开发的具体某一个验收标准，如“实现吸顶毛玻璃导航栏”]

请严格遵守 Build 纪律：
1. **单项突破**：只修改和编写与该验收项相关的代码，严禁一次性编写卡片中的全部逻辑。
2. **验证与微存档**：编写完成后，请自测并验证其正常流程与 Loading/Empty/Error 状态。确认跑通后，在控制台执行 `git add .` 与 `git commit -m "feat: <TASK_ID> pass criterion <验收项序号>"` 以保存安全微存档点。
3. 存档完成后，向我汇报进度并列出下一个计划开发的验收项。
```

#### 步骤 4：任务开发完成，正式提交审查 (一键复制)
当任务卡片中的所有验收项均已开发完毕并存档后，在开发智能体窗口中发送以下指令提审：

```markdown
【日常协作开发：提审代码】

我的任务【在此处填写任务ID，如：TASK-006】的所有验收项已全部开发完毕并安全存档。

请自动执行以下动作：
1. 仔细核对你修改或新建的文件路径。
2. 自动在后台运行提审指令：`python .agentflow/agentflow.py submit <TASK_ID> --files "<受影响的文件路径，用逗号隔开，如 src/frontend/index.html>"`。
3. 提审成功后，告知我任务负责人已自动变更为 `claudecode`，并提醒我前往 `claudecode` 会话窗口启动卡关跑测。
```

#### 步骤 5：启动测试与卡关审查 (一键复制)
切换到**窗口 C (claudecode)** 审查智能体窗口，发送以下指令跑测和审计：

```markdown
【日常协作开发：启动测试与卡关审查】

请对刚刚提审的任务【在此处填写任务ID，如：TASK-006】执行自动化跑测和四维度审查：

1. **自动跑测**：在终端后台自动运行跑测命令：`python .agentflow/agentflow.py review <TASK_ID> --run-tests`。
2. **分析日志与流转**：读取并分析 `.agentflow/logs/test_<TASK_ID>.log` 文件的测试输出，执行分支处理：
   - 若测试全部通过（退出码 0），请自动执行批准合并：`python .agentflow/agentflow.py review <TASK_ID> --approve --comment "<填入四维度审计报告>"`。
   - 若属于本地开发机环境缺失（退出码非 0 且属于系统依赖/端口冲突），请自动执行环境挂起：`python .agentflow/agentflow.py review <TASK_ID> --env-fail --comment "[环境故障] <故障描述>"`。
   - 若属于代码缺陷/报错（退出码非 0），请自动执行打回修改：`python .agentflow/agentflow.py review <TASK_ID> --reject --comment "<打回的具体原因与修改建议>"`。
3. 跑测与审查结束后，向我汇报最终决策结论及日志关键摘要。
```

#### 步骤 6：认领打回任务并修复 (一键复制)
如果任务被 `claudecode` 打回为 `fixing` 状态，在原开发助手窗口发送以下指令以拉回隔离分支重新开展修复：

```markdown
【日常协作开发：认领打回任务并修复】

任务【在此处填写任务ID，如：TASK-006】被 `claudecode` 打回，当前负责人重新变更为你。

请自动执行以下动作：
1. 自动在终端运行 `git checkout feature/task-xxx`，确保你的本地工作区已安全切回该任务的隔离特征分支。
2. 读取该任务卡片 `.agentflow/tasks/<TASK_ID>.md` 底部新增的“审查意见与修复记录”。
3. 针对打回的问题点，同样按照「一次仅修复一个缺陷，跑通即 commit 存档」的节奏进行修复。
4. 修复完成后，重新按步骤 4 的提审指令进行提审。
```

---

## 🔄 六、 任务状态机生命周期与 Git 分支流转

所有的开发状态由 `.agentflow/tasks/` 下的独立卡片状态机驱动，并在后台自动与 Git 分支绑定流转：

```mermaid
stateDiagram-v2
    [*] --> todo: 1. cli add 命令创建 (主开发分支)
    todo --> in_progress: 2. cli start 命令 (自动校验依赖，切入 feature/task-xxx 分支)
    in_progress --> review: 3. cli submit 命令 (阶段性 add 且 commit, 指派给 claudecode)
    review --> fixing: 4. cli review --reject (审查不通过打回，回切特征分支，指派回开发)
    fixing --> review: 5. cli submit 命令 (修复完毕后重新 commit)
    review --> done: 6. cli review --approve (切回 master, 执行 --no-ff 安全合并，删除特征分支)
    review --> user_fixing: 7. cli review --env-fail (测试环境异常挂起，指派给人类用户)
    user_fixing --> review: 8. cli review --run-tests (用户排除故障后重新触发 review)
    done --> [*]
```

---

## 🛠️ 七、 CLI 命令速查手册

虽然所有的命令都应由 AI 智能体在您的对话指挥下自动在终端调用，但您（人类）也可以随时在项目根目录下手动调用它们来进行状态检查：

| 功能 | 完整命令语法 | 示例 |
| :--- | :--- | :--- |
| **头脑风暴** | `python .agentflow/agentflow.py brainstorm` | `python .agentflow/agentflow.py brainstorm` |
| **创建任务** | `python .agentflow/agentflow.py add --title <标题> --desc <描述> --assignee <人> [--deps <前置ID>]` | `python .agentflow/agentflow.py add --title "开发验证码接口" --assignee codex` |
| **列出任务** | `python .agentflow/agentflow.py list [--status <过滤状态>] [--assignee <过滤负责人>]` | `python .agentflow/agentflow.py list --status review` |
| **查看详情** | `python .agentflow/agentflow.py show <TASK_ID>` | `python .agentflow/agentflow.py show TASK-002` |
| **认领启动** | `python .agentflow/agentflow.py start <TASK_ID>` | `python .agentflow/agentflow.py start TASK-002` |
| **提审代码** | `python .agentflow/agentflow.py submit <TASK_ID> --files <修改文件列表>` | `python .agentflow/agentflow.py submit TASK-002 --files src/backend/auth.py` |
| **跑测审查** | `python .agentflow/agentflow.py review <TASK_ID> {--approve\|--reject\|--env-fail} [--run-tests] --comment <意见>` | `python .agentflow/agentflow.py review TASK-002 --run-tests --approve` |
| **缓存同步** | `python .agentflow/agentflow.py sync` | `python .agentflow/agentflow.py sync` |

---

## 🚨 八、 铁的开发纪律 (Build Discipline)

为了确保大型项目的多人/多智能体协作稳定性，`.cursorrules` 会强制 AI 遵循以下 **“Build 纪律”**：
1.  **单项突破**：AI 绝对不能一次性开发全部 Spec，必须根据任务卡片中的 **验收项清单 (Acceptance Criteria)**，**一次只开发一个验收项**。
2.  **跑通即存档**：每实现完一个验收项并测试跑通后，AI 必须提示用户执行（或自动执行）`git commit` 存档，形成**小步安全存档点**。
3.  **坏了即回滚**：如果后续步骤把以前的代码改坏了且无法轻易修好，**不要挣扎，立刻执行 `git reset --hard HEAD` 物理回滚**到上一个存档点重新编写，绝对不累积错误，杜绝代码退化。
4.  **三态与异常路径检验**：每个验收项测试时，必须同时通过“**主流流程**”、“**加载中（Loading）**”、“**数据为空（Empty）**”以及“**报错拦截（Error）**”四种状态测试。

---

## 🛡️ 九、 生产级就绪核对清单 (Review Checkpoints)

在任务提交 `claudecode` 审查通过并最终合入 master 之前，必须强行在后台跑测并通过以下硬性检测：
*   **安全性 (Security)**：
    - **零密钥硬编码**：严禁明文密码或 API Token 留存在代码中（必须通过 `.env` 读取）。
    - **安全校验**：所有外部输入全部进行强类型拦截与过滤（防 XSS/SQL 注入）。
*   **可靠性 (Reliability)**：
    - **边缘异常兜底 (Unhappy Paths)**：显式处理网络超时、请求失败，确保在异常情况下不崩溃。
    - **物理连接释放**：所有文件、数据库连接、HTTP 连接必须在 `finally` 块中关闭释放。
*   **可观测性 (Observability)**：
    - 关键性 500/400 异常强行归档为错误日志。
