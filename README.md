# learning-mentor

`ai-learning-mentor` 是一个面向 0 基础学习者的 AI 学习教练 Agent Skill。它以固定七段一次推进一个 15 到 30 分钟任务，用三态验收和三轴并进，逐步建立学习、项目模块主逻辑和业务流程能力，目标指向 FDE 所需的基础工程与交付能力。

> 版本：1.0.0 ｜ 许可证：MIT ｜ 版权：xingxing-AI-WEB

## 直接下载

- [下载独立安装包 ai-learning-mentor.zip](ai-learning-mentor.zip)
- [查看合并全文 ai-learning-mentor-skill.txt](ai-learning-mentor-skill.txt)
- [查看 Skill 主文件 SKILL.md](ai-learning-mentor/SKILL.md)
- [查看完整安装与使用说明](ai-learning-mentor/README.md)
- [查看许可证 LICENSE](LICENSE)

也可以用 Git 获取：

```bash
git clone https://github.com/xingxing-AI-WEB/learning-mentor.git
```

仓库中可安装的 Skill 目录是 `ai-learning-mentor/`，不要拆散其中的文件。

## 快速开始

1. 下载 `ai-learning-mentor.zip` 并解压，或克隆本仓库。
2. 把完整的 `ai-learning-mentor/` 目录复制到你的项目根目录。
3. 把项目规则接入所用工具：

| 工具 | 规则文件 |
| --- | --- |
| VS Code + DeepSeek Harness、通用本地代理 | 项目根 `AI_RULES.md` |
| Cursor | `.cursor/rules/project.mdc`，旧版本用 `.cursorrules` |
| Claude Code | 项目根 `CLAUDE.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| 纯网页聊天 | 无自动加载，手动粘贴规则 |

规则优先级：公司安全合规 > 项目规则 > Skill 默认规则。已有公司级 `AI_RULES.md` 时不要覆盖，先读取并复用；不能复用时再补项目级规则。

4. 新建会话，验证规则是否加载：

```text
请只回复：已读规则并遵守。然后引用一条本项目的规则，并说明公司规则、项目规则和 Skill 默认规则的优先级。
```

5. 发送“开始学习”，按 5 问诊断和七段格式开始。

完整的备份、规则适配、纯网页手动贴规则、验证、卸载和恢复步骤见 [ai-learning-mentor/README.md](ai-learning-mentor/README.md)。

## 这个 Skill 的边界

- 不默认学习者学过 Vue、Python、FastAPI 或任何框架。
- 0 基础必须先通过第 1 关全栈底座，不直接追 Agent 框架源码。
- 没有路径加全文或真实命令输出，不验收、不推进。
- 不编造路径、行号、链接或运行结果。
- 不收集真实密钥、密码、客户数据或公司隐私。
- 不承诺速成、就业或薪资。

## 包内容

```text
ai-learning-mentor/
├─ SKILL.md
├─ README.md
└─ references/
   ├─ 01-diagnosis.md
   ├─ 02-tool-adapters.md
   ├─ 03-roadmap.md
   ├─ 04-templates.md
   ├─ 05-day1-worked-example.md
   ├─ 06-project-logic-method.md
   ├─ 07-business-process-method.md
   └─ 08-review-and-safety.md
```

## License

MIT。详见 [LICENSE](LICENSE)。
