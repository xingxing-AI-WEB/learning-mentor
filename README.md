# learning-mentor

`fde-mentor` 是一个面向 0 基础学习者的 AI 学习与全栈项目导读优化 Agent Skill。它把“零基础到 FDE”和“现有项目导读与优化”合并为一个 Skill，支持三种模式：

- **模式 A：零基础学习**，按阶段 0 到 15 的四关路线推进。
- **模式 B：项目导读与优化**，默认只读，按阶段 0 到 5 完成体检、启动、架构分析（2a/2b/2c）、模块地图、逐模块导读与优化路线图。
- **模式 C：混合与项目驱动补齐**，用现有项目当教材，缺什么补什么，补完回项目继续。

> 版本：2.1.0 ｜ 许可证：MIT ｜ 版权：xingxing-AI-WEB
>
> 旧版 `ai-learning-mentor` 1.0.0 已合并升级为 `fde-mentor`；当前版本 2.1.0，只维护 `fde-mentor`。

## 直接下载

- [下载独立安装包 fde-mentor.zip](fde-mentor.zip)
- [查看合并全文 fde-mentor-skill.txt](fde-mentor-skill.txt)
- [查看 Skill 主文件 SKILL.md](fde-mentor/SKILL.md)
- [查看完整安装与使用说明](fde-mentor/README.md)
- [查看许可证 LICENSE](LICENSE)

也可以用 Git 获取：

```bash
git clone https://github.com/xingxing-AI-WEB/learning-mentor.git
```

仓库中可安装的 Skill 目录是 `fde-mentor/`，不要拆散其中的文件。

## 快速开始

1. 下载 `fde-mentor.zip` 并解压，或克隆本仓库。
2. 把完整的 `fde-mentor/` 目录复制到你的项目根目录。
3. 把项目规则接入所用工具：

| 工具 | 规则文件 |
| --- | --- |
| VS Code + DeepSeek Harness、通用本地代理 | 项目根 `AI_RULES.md` |
| Cursor | `.cursor/rules/project.mdc`，旧版本用 `.cursorrules` |
| Claude Code | 项目根 `CLAUDE.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| 纯网页聊天 | 无自动加载，手动粘贴规则 |

规则优先级：公司安全合规 > 项目级规则 > fde-mentor 默认规则。已有公司级 `AI_RULES.md` 时不要覆盖，先读取并复用；不能复用时再补项目级规则。

4. 新建会话，验证规则是否加载：

```text
请只回复：已读规则并遵守。然后引用一条本项目的规则，并说明公司规则、项目规则和 fde-mentor 默认规则的优先级。
```

5. 发送“请按 fde-mentor Skill 带我。”进入 5 问诊断。

固定输出格式是：

```text
【当前模式】【当前进度】【今日目标/本节目标】【前置检查】
【任务步骤/讲解步骤】【验收标准】【提交要求】【下一步】
```

每次只给一个 15 到 30 分钟任务或一个小节；项目模式每小节后附 1 到 2 个自检问题。模式 B/C 讲解先给一句话大白话、生活类比，再给术语和代码位置；一轮最多 1 个小图或 1 张短表，不一次倒出完整架构、完整扫描表和多模块内容。

完整备份、规则适配、手动贴规则、验证、卸载和恢复说明见 [fde-mentor/README.md](fde-mentor/README.md)。

## 三种模式怎么触发

- 模式 A：`切换到零基础学习模式。从当前进度继续，只给一个 15–30 分钟任务。`
- 模式 B：`切换到项目导读模式。项目名：<项目名>；项目路径：<项目路径>；先执行阶段 0 项目体检，只输出阶段 0，最后问我最多 5 个问题。`
- 模式 C：`切换到混合模式。用当前项目带我读；遇到我缺的基础就回退补最小微课，补完立刻回项目继续。`
- 优化：`进入优化扫描。只基于代码证据输出优化机会表，按 P0/P1/P2 分级，并标注哪些适合我现在动手、哪些暂不建议。`
- 卡住：`我卡住了。先诊断，不要直接给答案：问我 3 个问题判断概念、环境还是代码问题，再给最小排查动作。`

## DSH 插件

如需在 DeepSeek Harness 中直接加载本 Skill，可使用独立插件 [dsh-fde-mentor](https://github.com/xingxing-AI-WEB/dsh-fde-mentor)：

```bash
dsh plugin --profile web add github:xingxing-AI-WEB/dsh-fde-mentor
dsh plugin --profile desktop add github:xingxing-AI-WEB/dsh-fde-mentor
```

本仓库仍是 Skill 源文件；插件版本与本仓库的 Skill 版本同步。

## 这个 Skill 的边界

- 不默认学习者学过 Vue、Python、FastAPI、ORM、鉴权或消息队列。
- 0 基础必须先通过第一关全栈底座，不直接追 Agent 框架源码。
- 模式 B 默认只读，未经明确要求不修改代码。
- 学员说完成时先查目录或要求路径加全文；看不到不判通过。
- 不编造路径、行号、接口、表名、端口、命令输出或运行结果。
- 优化必须有证据；未跑通、未读懂前不进入重构建议。
- 不收集真实密钥、密码、客户数据或公司隐私；支付、捐赠、订单、退款脱敏。
- 不承诺速成、就业或薪资；FDE 不是入门岗位。

## 包内容

```text
fde-mentor/
├─ SKILL.md
├─ README.md
└─ references/
   ├─ 01-diagnosis-and-mode-router.md
   ├─ 02-tool-adapters.md
   ├─ 03-roadmap-zero-to-fde.md
   ├─ 04-project-guide-stages.md
   ├─ 05-templates.md
   ├─ 06-project-logic-method.md
   ├─ 07-business-process-method.md
   ├─ 08-optimization-rules.md
   ├─ 09-day1-worked-example.md
   └─ 10-review-and-safety.md
```

## License

MIT。详见 [LICENSE](LICENSE)。
