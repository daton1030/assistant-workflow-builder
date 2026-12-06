# 助理工作流搭建器 · Assistant Workflow Builder

一个 Codex Skill，用于把一件反复发生的工作做成可复用的流程，也可用于诊断已有的助理工作流。它把真实资料、判断标准、执行步骤和验收后的写回放在同一条流程里。

## 使用

将仓库中的 `skills/assistant-workflow-builder` 目录复制到 Codex 项目的 `.agents/skills/`，或复制到个人的 `~/.agents/skills/`。在 Codex 中调用 `$assistant-workflow-builder`。

> 用 $assistant-workflow-builder 把每周项目复盘做成可复用流程。先用我提供的一份过往复盘试跑，给出产物、验收办法和下次接续位置。

> 用 $assistant-workflow-builder 诊断日常的资料整理流程。它已有固定输出，但新会话经常找不到上次的判断依据。请定位断点，用一个实际样本复验。

## 来源与许可证

方法灵感来自小志同学（志远）在生财有术个人 AI 助理大航海共学中的分享《个人超级 AI 助理搭建实战手册》。本仓库为独立整理，许可范围为仓库中的原创说明和示例。

[MIT License](LICENSE)
