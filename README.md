# Engineering Judgment Skills · 工程判断力练习

> AI 帮我做完了一个项目。下次遇到同样的问题，我能自己做出判断吗？

三个中文 Agent Skills，给日常开发留出一点亲自判断的机会。你可以在立项前质疑一个方向，在读代码时推演一次故障，或在新会话里检验自己到底学会了什么。

**[为什么做这组工具](docs/why.md)**　·　**[跟着案例练一遍](docs/guide.md)**　·　**[查看全部技能](skills)**

![一次工程决策，两种收获：项目交付与个人成长](assets/two-outcomes.svg)

## 选一个问题开始

| 你遇到的情况 | 可以直接试的指令 |
|---|---|
| [需求评审](skills/idea-review/SKILL.md) · 用户想把报告给同事看 | `/idea-review 一位用户说同事想看报告，值得开发完整的团队权限系统吗？` |
| [架构陪练](skills/arch-replay/SKILL.md) · 代码能跑，但不清楚为什么这么写 | `/arch-replay 陪练 后台进程领取任务后突然断电。先让我猜会发生什么。` |
| [独立考核](skills/arch-eval/SKILL.md) · 担心自己只会复述刚听过的答案 | `/arch-eval 迁移 考查任务接管，换一个行业，交卷前不要提示。` |

三个技能都可以单独使用。没有项目也可以用模拟案例。

## 安装

使用 Skills CLI 时，在终端运行以下命令，按提示选择技能和客户端。

```sh
npx skills add ConquerTime/engineering-judgment-skills
```

也可以下载仓库，把 [skills](skills) 下需要的子目录完整复制到客户端的技能目录。保留每个技能自己的目录名和其中的 `agents/` 配置。已有同名技能时，先比较本地改动。

- Claude Code 的个人技能目录为 `~/.claude/skills/`，用 `/arch-replay` 这样的斜杠命令。
- Codex 的个人技能可放在 `~/.agents/skills/`，用 `$arch-replay` 显式调用。本仓库的斜杠示例在 Codex 中把命令开头换成 `## 安装

使用 Skills CLI 时，在终端运行以下命令，按提示选择技能和客户端。

```sh
npx skills add ConquerTime/engineering-judgment-skills
```

也可以下载仓库，把 [skills](skills) 下需要的子目录完整复制到客户端的技能目录。保留每个技能自己的目录名和其中的 `agents/` 配置。已有同名技能时，先比较本地改动。

- Claude Code 的个人技能目录为 `~/.claude/skills/`，用 `/arch-replay` 这样的斜杠命令。
- Codex 的个人技能可放在 `~/.agents/skills/`，用 `$arch-replay` 显式调用。 即可。

安装后在新会话中试用。`idea-review` 允许按需触发。另两项通过 `disable-model-invocation` 和 `allow_implicit_invocation` 声明仅手动触发，其他客户端是否识别这些开关取决于其实现。

## 试一轮，不用准备代码

```text
/arch-replay 陪练 我调用了一个按次收费的报告生成服务，30 秒后没有收到响应。
我准备让程序直接重试。请一次只改变一个条件，等我回答后再继续。
```

先说出你认为会发生什么，再请它揭示服务商那边的情况。最后想一想，哪条证据能让你放心地按下「重试」？

- **[设计思考 · 当 AI 替我们走完了弯路，普通人去哪里长经验？](docs/why.md)** 从一次旧进程覆盖新结果的事故推演，谈为什么交付、陪练和考核需要不同的 AI 行为。
- **[实操教程 · 从报告超时到物流分箱](docs/guide.md)** 三段可复制的练习，两处可折叠的参考回答，以及如何回到自己的项目查证。

## 使用边界

这些技能由 Markdown 指令和客户端配置组成。它们要求只读分析，不主动修改项目或触发真实业务操作。使用私有项目时，仍需按你的客户端权限和数据政策控制可访问的内容。考核反馈只反映本次作答。

## 许可

[MIT](LICENSE) © 2026 ConquerTime
