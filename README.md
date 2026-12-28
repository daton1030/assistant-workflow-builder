# 分身有术

**给自己一支带得走的 AI 团队。** 从一个助手开始，把改稿的理由留在文件里。换个助手，也能照着做。

## 安装

把这行发给 Codex，装到当前项目。

```sh
npx -y skills add daton1030/assistant-workflow-builder -a codex -p -y
```

<details>
<summary>安装条件、备份与其他工具</summary>

需要 [Node.js 22.20+](https://github.com/vercel-labs/skills#quick-start) 和 Git。重装前先备份同名技能。若未识别，在项目里新开对话。

其他助手可读 [SKILL.md](skills/assistant-workflow-builder/SKILL.md)。授权后才保存，换工具要重查权限。安装不会自动组队、登录或发送。

</details>

## 试一次交接

> 用分身有术拟一份读书会通知。周六 14:00，带一本书。本期从北楼 201 改到南楼 302。提前签到还没定。仅作演示，不发送。

![原对话获准后写入文件，新助手读取记录接手](docs/illustrations/session-handoff.svg)

**下期还去南楼吗？** [主办方已确认](examples/quick-start/event/changes.md)，下期回北楼 201。值得留下的规则是「写地点前，先查当期确认单」。

<a id="用在自己的事上"></a>

## 八项能力，办一场读书会

你定目标，AI 建议分工。谁已接手，看回执。

![秘书接单，复盘助理查证，负责人拍板](docs/illustrations/team-roles.svg)

| 能力 | 这期怎么做 |
| --- | --- |
| 目标驱动 | 让读者知道去哪、带什么 |
| [团队协作](skills/assistant-workflow-builder/references/digital-team-in-plain-language.md) | 场务核地点，编辑改稿 |
| 能力建设 | 漏看改址单，就加一步核对 |
| [三库架构](skills/assistant-workflow-builder/references/handoff.md) | 分工、方法、原件分开存 |

![查变更、核场次、交新稿、留下修改依据](docs/illustrations/task-loop.svg)

| 能力 | 下期怎么验 |
| --- | --- |
| 经验积累 | 能说清上次为何改址 |
| 跨平台迁移 | 换工具改稿，原助手读回 |
| 持续进化 | 再换一场，也会先查地点 |
| [交付验收](skills/assistant-workflow-builder/references/review.md) | 质量相同，少改了几次？ |

<a id="再试一次这回不贴背景"></a>

**换个对话再试。** 只给[原稿](examples/quick-start/event/current.md)和[变更单](examples/quick-start/event/changes.md)。合格的草稿只改地点，保留时间和带书要求，把签到留给你决定。

<a id="哪些由你定"></a>

[十项偏好](skills/assistant-workflow-builder/references/choices.md) · [写周报](examples/quick-start/weekly-report-copy-paste.md) · [跟进客户](examples/quick-start/role-demo/README.md) · [方法来源](skills/assistant-workflow-builder/SKILL.md) · [MIT](LICENSE)
