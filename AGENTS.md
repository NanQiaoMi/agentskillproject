# AGENTS.md — AgentFlow & MIMIcode Desktop 仓库指南

> 面向开发者与 AI Agent，提供仓库结构地图、已验证的构建/检查命令与工程红线。修改架构、核心模块或构建命令后，必须在同一 PR 中同步更新本文件。

---

## 1. 项目概览

本仓库包含两部分核心资产：
- **AgentFlow（`.agentflow/`）**：基于本地文件系统与 Python 控制引擎的多智能体协作工作流框架，配合 `.cursorrules` / `.clinerules` 与 `desktop_agents/` 模板使用。
- **MIMIcode Desktop（`mimicode-desktop/`）**：基于 **Tauri v2 + React 19 + TypeScript + Vite 7** 的桌面端可视化编排与工作台应用（Rust 后端位于 `mimicode-desktop/src-tauri/`）。

---

## 2. 目录与模块地图

| 路径 | 职责说明 |
| --- | --- |
| `.agentflow/` | AgentFlow 核心控制引擎：`agentflow.py`、`config.json`、`sync_skills.py`、`native/agentflow_native.py`、`prompts/`、`skills/`、`tasks/` |
| `mimicode-desktop/src/` | 桌面端前端源码（React 19 + TypeScript）：`App.tsx`、`views/`、`components/`、`context/`、`hooks/`、`utils/` |
| `mimicode-desktop/src-tauri/` | Tauri v2 Rust 原生宿主源码（`Cargo.toml`、`tauri.conf.json`、`src/`） |
| `mimicode-desktop/package.json` | 前端构建脚本：`dev`、`build`（`tsc && vite build`）、`preview`、`tauri` |
| `desktop_agents/` | 面向 `antigravity`、`claudecode`、`codex` 的独立智能体配置模板 |
| `docs/` | 架构与设计文档：`ARCHITECTURE.md`、`MIMIcode_DESIGN.md`、`agentflow_bootstrap_guide.md`、`agentflow_detailed_workflow.md`、`superpowers/` |
| `user_manual.md` | AgentFlow 使用手册 |
| `.github/workflows/ci.yml` | GitHub Actions CI：`.agentflow/` Python 语法检查 + `mimicode-desktop` TypeScript 检查与 Vite 生产构建 |

---

## 3. 已验证的本地与 CI 检查命令

```bash
# 1. AgentFlow Python 脚本语法预检（仓库根目录）
python3 -m py_compile .agentflow/agentflow.py .agentflow/sync_skills.py .agentflow/native/agentflow_native.py

# 2. MIMIcode Desktop 前端依赖安装、TypeScript 类型检查与 Vite 生产构建
cd mimicode-desktop
npm ci --ignore-scripts
npm run build   # 等价于 tsc && vite build
```

> 说明：如需打包或校验 Tauri Rust 原生端（`mimicode-desktop/src-tauri/`），需在安装 Rust 工具链与系统 WebView 依赖的桌面环境中执行 `cargo check` / `npm run tauri build`。

---

## 4. 工程红线与 Git 交付规范

1. **分支与 PR 纪律**：严禁直接提交或推送 `main`；所有改动必须基于最新 `origin/main` 切出规范前缀分支（`feat/`、`fix/`、`docs/`、`ci/` 等），创建 PR 并等待 `.github/workflows/ci.yml` 全绿，获人工确认后再合并。
2. **禁止提交衍生与敏感文件**：严禁提交 `node_modules/`、`dist/`、`.agentflow/tasks.db`、`.env`、密钥凭证或本地调试日志/临时编译产物。
3. **文档同步**：调整 `.agentflow/` 核心协议或 `mimicode-desktop/` 构建流程时，必须在同一 PR 中同步更新本文件。
