# Harness Engineering 模板库

面向长时运行 coding agent 的模板文档库。目标：每轮会话结束后，下一轮能无猜测地继续工作。

## 快速开始

1. 复制 4 个核心文件到项目根目录：`AGENTS.md`、`mise.toml`、`claude-progress.md`、`feature_list.json`
2. 替换模板里的命令、路径、功能名称和验证步骤
3. 确认 `mise --version` 可用，运行 `mise run init` 验证

多 agent 共用时，让 `CLAUDE.md` 只写 `@AGENTS.md`，避免双份指令漂移。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `AGENTS.md` | 根指令：开工流程、工作规则、完成定义、收尾要求 |
| `mise.toml` | 统一启动/验证入口（`init` / `verify` / `dev`） |
| `claude-progress.md` | 会话进度日志：已验证状态、会话记录、下一步 |
| `feature_list.json` | 功能状态唯一事实来源：优先级、验证步骤、证据 |
| `session-handoff.md` | 长会话交接摘要，可选 |
| `clean-state-checklist.md` | 收尾检查清单 |
| `evaluator-rubric.md` | 单次 agent 输出的六维评审表 |
| `quality-document.md` | 代码库质量快照，跟踪长期变化 |
| `index.md` | 各模板的详细使用指南 |

## 核心规则

- 一次只做一个功能；只有一个功能处于 `in_progress`
- 没有验证证据不能标记 `passing`
- 不跳过验证；不悄悄放宽验证规则
- 依赖仓库内持久化文件，而非聊天记录
- 收尾更新进度与功能状态，确保 `mise run init` 仍可跑通，再提交

## 标准命令

- `mise run init` — 安装依赖 + 验证（标准启动）
- `mise run verify` — 基础验证
- `mise run dev` — 启动开发服务器
