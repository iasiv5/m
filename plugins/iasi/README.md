# iasi

`iasi` 是当前 marketplace 里的 GitHub Copilot 插件，提供需求澄清、实施规划、工程设计、交接、知识沉淀、复盘、agent 文档写作和 Goal-Driven 提示词组装等 skills。

它包含以下可复用资产：

- 9 个上游同步 skills（统一经 `iasiv5/skills` 同步；`writing-plans`、`handoff` 源自早期本地适配，适配已回流上游）：`writing-plans`、`handoff`、`grilling`、`codebase-design`、`domain-modeling`、`grill-with-docs`、`improve-codebase-architecture`、`retro`、`writing-for-agents`
- 1 个本地维护 skill：`goal-driven`（`disable-model-invocation: true`，仅手动调用）
- `copilot-thought-logging` workspace-wide instruction
- `hooks/hooks.json` 空 hooks 占位文件

九个上游 skills 统一从 `iasiv5/skills` 同步、保持原版英文标准 SKILL.md，其中 `writing-plans` 与 `handoff` 源自早期本地适配（`agents/interface.yaml` 宿主适配已回流上游），覆盖实施计划、交接、方案拷打、深模块设计、领域建模、架构改进、复盘和 agent 文档写作等场景。`goal-driven` skill 是本地维护的纯模板组装器：把用户给出的 goal 与可验证 criteria 组装成一份可部署的 Goal-Driven master/subagent 提示词（含可验证性门禁；组装器本身不运行循环，且禁用模型自动调用）。

## 插件结构
```text
.
├── .github/plugin/plugin.json
├── hooks/
│   └── hooks.json
├── instructions/
│   └── copilot-thought-logging.instructions.md
├── ATTRIBUTIONS.md
├── CHANGELOG.md
└── skills/
    ├── .your-skill-collection.json
    ├── update.sh
    ├── writing-plans/
    ├── handoff/
    ├── grilling/
    ├── codebase-design/
    ├── domain-modeling/
    ├── grill-with-docs/
    ├── improve-codebase-architecture/
    ├── retro/
    ├── writing-for-agents/
    └── goal-driven/

```

## 安装方式

请把仓库 `iasiv5/m` 作为 marketplace 源添加，再选择安装其中的 `iasi` 插件。

如果只添加了 marketplace 源，但没有继续选择插件项，插件不会自动启用。

## 使用方式

- 在聊天中直接输入 `/writing-plans`、`/handoff`、`/grilling`、`/codebase-design`、`/domain-modeling`、`/grill-with-docs`、`/improve-codebase-architecture`、`/retro`、`/writing-for-agents` 或 `/goal-driven` 手动调用 skill
- 或在你发起实施规划、工程设计、知识整理或 agent 文档写作等请求时，让 Copilot 根据资产描述自动加载可自动调用的 skills（`writing-plans`、`writing-for-agents`、`grilling`、`domain-modeling`、`codebase-design`）；`handoff`、`grill-with-docs`、`improve-codebase-architecture`、`retro`、`goal-driven` 带有 `disable-model-invocation: true`，只能手动调用

## 当前边界

- 已包含：10 个 skills（9 个上游同步 + 1 个本地维护）、1 条 workspace-wide instruction、1 个空 hooks 占位文件；不含 custom agents 与单独的 command prompts
- 未包含：非空 hooks 实现
- 未包含：MCP server
- 未包含：依赖本地绝对安装路径的分发逻辑
