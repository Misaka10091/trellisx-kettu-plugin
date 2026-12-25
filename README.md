# trellisx-kettu-plugin (`trellis-kettu`)

Kettu 原生插件，用于把 **[TrellisX](https://github.com/Misaka10091/trellisx) 任务生命周期（`.trellis/`）** 与 Kettu 的双入口协作方式打通。

## 定位

- **纯净 Tier 1 内容型插件**：仅包含 `plugin.json`、`sh.kettu/`（角色与 `format: 2` 工作流）与技能，不含 MCP Server，无常驻进程、无额外工具 schema 上下文税。
- **零 Python 依赖**：工作流与角色统一调用 `@misaka10091/trellisx` 提供的原生 Node/TS `trellisx` CLI（短别名 `tlx`），自动兼容 linked git worktree。
- **双环境自动兼容**：在业务仓库中，`trellisx` 在 Kettu 环境（`KETTU_MCP_SESSION=1`）下自动路由至 `kettu` workflow，在非 Kettu 终端/IDE 中自动回退 `native` workflow，共享同一个 `.trellis/` 单一事实源。

## 插件内容

```text
trellisx-kettu-plugin/
├── plugin.json
├── README.md
├── LICENSE
├── sh.kettu/
│   ├── roles/
│   │   ├── trellis-explorer.md
│   │   ├── trellis-implementer.md
│   │   └── trellis-reviewer.md
│   └── workflows/
│       └── trellis-feature-delivery.yaml
└── skills/
    └── trellis-kettu/
        └── SKILL.md
```

## 前提：安装 `trellisx` CLI

从 npm 全局安装（或在 [trellisx](https://github.com/Misaka10091/trellisx) 仓库本地构建并链接）：

```sh
npm install -g @misaka10091/trellisx@latest
trellisx --version
```

在目标项目中初始化（`trellisx init` 默认写入 `.trellis/workflow.md` 并自动预置 `.trellis/workflows/kettu.md`，无需手动切换）：

```sh
trellisx init -u <your-name>
# 若为旧项目补齐本地 kettu workflow：
trellisx workflow --save kettu
```

## 安装到 Kettu

1. 克隆本仓库到本地：
   ```sh
   git clone https://github.com/Misaka10091/trellisx-kettu-plugin.git
   ```
2. 在 Kettu 中打开插件 / Marketplace 管理界面，选择「从本地文件夹安装插件」，选中本仓库根目录（包含 `plugin.json`）。
3. 也可以在 Kettu 会话中让助手使用 `install_extension` 工具，指定 `kind: "plugin"` 与本仓库本地目录。
4. 安装后可在 Kettu 中看到：
   - 角色：`trellis-explorer`、`trellis-implementer`、`trellis-reviewer`；
   - `format: 2` 工作流：`trellis-feature-delivery`；
   - 技能：`trellis-kettu`。

插件不包含 MCP Server，也不执行任何额外脚本。

## 双入口日常使用

### 入口 1：Kettu 主会话编排

```sh
trellisx context --json
trellisx task create "Feature title" --description "Scope and acceptance" --slug my-feature --json
trellisx spec match packages/cli/src/commands/task.ts --content --json
trellisx task get my-feature --docs --json
trellisx task start my-feature --json
trellisx journal add --title "Feature shipped" --summary "Checks passed." --task my-feature --json
trellisx task archive my-feature --json
```

派发实现或独立审查子会话时使用 Kettu `start_session` / `send_message` / `worktree`，在 prompt 开头带上 `no-trellis`（或设置 `TRELLIS_DISABLE_WORKFLOW_STATE=1`），并附任务目录/slug、相关 `.trellis/spec/` 路径与最小验收命令。子会话仍可通过 `trellisx spec match ... --content` 获取路径级规范注入。

### 入口 2：Kettu 可视化 Workflow

从工作流列表选择 `trellis-feature-delivery`，按节点推进：

`Brainstorm & PRD` → `Design & Plan` → `Implement` → `Independent Check` → `Accept` → `Finish & Archive`

每个节点共享同一个 `task_slug` 与 `.trellis/` 任务目录；审查通过进入 `Accept` 后由 `trellis-explorer` 以交互式协作模式接管，按需在当前任务目录/worktree 的可见终端自动启动本地预览服务（端口冲突时自动切换空闲端口，验收期间保持会话与服务存活且不改业务代码），待用户确认「验收并归档」或「退回实现」后先自动关闭预览服务，再推进归档或退回实现。进入 `Finish & Archive` 后先结合项目 `.trellis/spec/` 约束与当前分支/worktree/远端状态动态生成收尾选项（始终保留仅归档不操作 Git 的兜底，以及符合项目规范的 commit / merge / push / PR 等选项），按用户确认执行日志记录、任务归档与所选 Git 动作（`trellisx task archive` 与 `trellisx journal add` 本身不隐式执行 `git commit`）。

完整操作说明见 [skills/trellis-kettu/SKILL.md](skills/trellis-kettu/SKILL.md)。
