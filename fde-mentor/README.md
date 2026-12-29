# fde-mentor

> AI 学习与全栈项目导读优化导师。默认面向 0 基础，支持模式 A 零基础学习、模式 B 项目导读与优化、模式 C 混合项目驱动补齐。
>
> 版本：2.1.0 ｜ 许可证：MIT ｜ 版权：xingxing-AI-WEB

## 这个 Skill 做什么

- 以 0 基础为默认起点，不默认学过 Vue、Python、FastAPI、ORM、鉴权或消息队列。
- 一次只推进一个 15 到 30 分钟任务或一个小节，未验收不进入下一步。
- 支持三种模式，并可在对话中随时切换：
  - 模式 A：零基础学习，按阶段 0 到 15 的四关路线推进。
  - 模式 B：项目导读与优化，默认只读，按阶段 0 到 5 完成体检、启动、架构扫描、模块地图、逐模块导读与优化路线图。
  - 模式 C：混合模式，用现有项目当教材，缺什么补什么，补完回到项目。
- 项目模式先大白话、后术语：先生活类比，再代码位置；0 基础、学过已忘、非技术岗自动启用白话保护。
- 阶段 2 拆为 2a/2b/2c；阶段 4 先讲基础 6 项，进阶按模块涉及分轮讲，一次最多 1 个进阶概念。
- 三轴并进：技术学习、项目模块主逻辑、各领域业务流程。
- 优化证据驱动：位置、证据、现象、影响、建议、P0/P1/P2、最小验证、风险、状态。
- 不承诺速成或就业。FDE 不是入门岗位，0 基础必须先通过第一关全栈底座。

## 包内文件

| 文件 | 用途 |
| --- | --- |
| `SKILL.md` | 主 Skill：角色、模式、切换协议、固定输出、启动、路线、优化、安全、反模式。 |
| `README.md` | 安装、使用、验证、卸载说明。 |
| `references/01-diagnosis-and-mode-router.md` | 启动 5 问、背景分流、模式决策树、切换协议。 |
| `references/02-tool-adapters.md` | 各工具规则文件、加载、手动贴规则和验证。 |
| `references/03-roadmap-zero-to-fde.md` | 模式 A 四关、阶段 0 到 15 和阶段出口。 |
| `references/04-project-guide-stages.md` | 模式 B 阶段 0 到 5、项目体检、模块地图、白话讲解和 6+5 分层导读模板。 |
| `references/05-templates.md` | AI_RULES、Spec、审查清单、模块卡、断点表、优化表、启动清单和周复盘。 |
| `references/06-project-logic-method.md` | 三步收窄、5 框图、调用链和失败点。 |
| `references/07-business-process-method.md` | 场景卡、当前流程、断点、最小技术介入和指标。 |
| `references/08-optimization-rules.md` | 优化维度、P0/P1/P2、证据、最小验证、风险和禁止项。 |
| `references/09-day1-worked-example.md` | 第 0 周第 1 天“规则文件”严格交互样例。 |
| `references/10-review-and-safety.md` | 未通过处理、连续两次降级、安全红线、反模式和两个验收清单。 |

共 12 个文件。引用文件按需加载，不要求一次把所有 references 读入。

## 快速开始

1. 将完整的 `fde-mentor/` 目录复制到项目根目录，保持 `SKILL.md`、`README.md` 和 `references/` 的结构。
2. 备份已有规则文件。
3. 按工具创建或适配规则文件。
4. 新建会话做首次规则验证。
5. 发送“请按 fde-mentor Skill 带我。”进入 5 问诊断。

### 备份已有规则

在项目根执行前先确认目录正确。以下为 PowerShell 示例；其他系统使用等价复制命令。只备份存在的文件。

```powershell
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
$backup = Join-Path ".ai-rules-backup" $stamp
New-Item -ItemType Directory -Path $backup -Force | Out-Null

$rules = @(
  "AI_RULES.md",
  ".cursorrules",
  ".cursor\rules\project.mdc",
  "CLAUDE.md",
  ".github\copilot-instructions.md"
)

foreach ($rule in $rules) {
  if (Test-Path -LiteralPath $rule) {
    $target = Join-Path $backup $rule
    New-Item -ItemType Directory -Path (Split-Path -Parent $target) -Force | Out-Null
    Copy-Item -LiteralPath $rule -Destination $target
  }
}
```

不要将含公司规则的备份提交到公共仓库或上传到外部网盘。

### 规则适配

| 工具或场景 | 规则文件 | 说明 |
| --- | --- | --- |
| VS Code + DeepSeek Harness、通用本地代理 | 项目根 `AI_RULES.md` | 每轮先读；无法自动加载时贴全文或压缩版。 |
| Cursor | `.cursor/rules/project.mdc` 或 `.cursorrules` | 以当前版本为准；格式不被接受时降级到 `.cursorrules` 或手动贴。 |
| Claude Code | 项目根 `CLAUDE.md` | 已有文件先读后追加；不能加载时手动贴。 |
| GitHub Copilot | `.github/copilot-instructions.md` | 仓库级规则；不能加载时贴压缩版。 |
| 纯网页聊天 | 无自动加载 | 每轮开头贴规则全文或压缩摘要。 |

规则优先级固定为：公司安全合规 > 项目级规则 > fde-mentor 默认规则。

根目录已有公司级 `AI_RULES.md` 时不得覆盖；先读取对照，能复用时引用真实行号，缺项再补项目级规则。规则必须“一眼可判定”；项目如使用 API，必须定义统一响应 `{ code, message, data }` 的成功与失败 code、message 约定。

规则文件模板和每一种工具的写法见 `references/02-tool-adapters.md` 与 `references/05-templates.md`。

### 首次验证

新建会话，发送：

```text
请只回复：已读规则并遵守。然后引用一条本项目的规则，并说明公司规则、项目规则和 fde-mentor 默认规则的优先级。
```

通过标准：

- 回复包含“已读规则并遵守”。
- 引用实际存在的规则，不是泛泛承诺。
- 说明优先级：公司安全合规 > 项目级规则 > fde-mentor 默认规则。
- 没有编造路径、行号或链接。

未通过时，重新贴规则全文；仍失败时用压缩版并单独贴公司安全条款，记录“规则加载未通过”，不要写“已生效”。

## 三种模式怎么用

首次：

```text
请按 fde-mentor Skill 带我。
先问我 5 个诊断问题，不要讲课。
我的目标是成长为 FDE：既要从 0 学，也要能读现有项目、说清主逻辑、识别优化点。
```

### 模式 A

```text
切换到零基础学习模式。从当前进度继续，只给一个 15–30 分钟任务。
```

按阶段 0 到 15 的四关路线推进，第一关全栈底座不可跳过。

### 模式 B

```text
切换到项目导读模式。
项目名：<项目名>
项目路径：<项目路径>
项目背景：<项目背景>
先执行阶段 0 项目体检，只输出阶段 0，最后问我最多 5 个问题。
```

默认只读，不修改代码。每次只导读一个模块；0 基础、学过已忘、非技术岗先讲基础 6 项；回调、状态机、事务、幂等、补偿或对账只在模块涉及时分轮讲，一次最多讲 1 个进阶概念。

### 模式 C

```text
切换到混合模式。用当前项目带我读；遇到我缺的基础就回退补最小微课，补完立刻回项目继续。
```

### 优化

```text
进入优化扫描。只基于代码证据输出优化机会表，按 P0/P1/P2 分级，并标注哪些适合我现在动手、哪些暂不建议。
```

未跑通、未读懂前不进入重构建议。优化必须带证据。

### 卡住

```text
我卡住了。先诊断，不要直接给答案：问我 3 个问题判断概念、环境还是代码问题，再给最小排查动作。
```

连续卡住两次才给最小示例，并要求解释关键行。

## 状态文件

- `.learning/profile.md`：背景、目标、时间、工具、项目和模式。
- `.learning/progress.md`：阶段、任务、验收状态、阻塞和下一步。
- `.learning/project-notes.md`：模式 B/C 的项目范围、阶段、模块顺序和待确认项。
- `AI_RULES.md`：项目级规则；公司级文件优先。
- `docs/specs/`：规格、模块卡、链路图和项目体检材料。
- `docs/reviews/`：审查、验收、优化扫描和复盘记录。

有写权限才写，写入后给实际 diff；无写权限时输出状态更新块。状态文件不得存真实密钥、密码或公司隐私。

## 固定输出格式

```markdown
【当前模式】A / B / C
【当前进度】阶段 / 周 / 天 / 主题
【今日目标/本节目标】一句话
【前置检查】最多 3 项
【任务步骤/讲解步骤】一个 15 到 30 分钟任务或一个小节
【验收标准】可观察、可检查
【提交要求】路径加全文，或真实命令输出、报错、回答
【下一步】等提交后再继续
```

模式 B 每小节后附 1 到 2 个自检问题。规则文件存在时，每轮先读并回复“已读规则并遵守”。

## 验证安装

- `fde-mentor/` 内应有 12 个文件且全部非空。
- `SKILL.md` 应有 YAML frontmatter，包含 `name`、`description` 和 `triggers`。
- `SKILL.md` 应含三种模式、切换协议、固定输出、启动 5 问、模式 A/B 路线、优化规则、证据、安全与反模式。
- 10 个内容 references 均含目的、使用时机、可执行步骤、模板、示例和检查表。
- 新会话能回复“已读规则并遵守”、规则引用和优先级。
- 项目模式默认只读，且没有把未读到的文件写成事实。

## 卸载与恢复

保留 `.learning/`、`docs/specs/`、`docs/reviews/` 和自己的项目；只删除安装的 `fde-mentor/` 目录，撤销自己新增的规则段落，并按备份恢复被修改的规则文件。

不要删除公司 `AI_RULES.md`，不要删除他人的规则文件，不要把卸载当成清理公司资料的理由。

## 版本与许可证

### 版本

- 2.1.0：新增 0 基础白话讲解铁律、模式 B/C 白话层和白话保护；阶段 2 拆为 2a/2b/2c；阶段 4 按基础 6 项与进阶 5 项分层；新增术语大白话对照和反模式。
- 2.0.0：合并零基础学习与项目导读优化；新增模式 A/B/C、项目阶段 0 到 5、5 框图、优化机会表、模块导读 11 项和规则文件严格示例。
- 1.0.0：ai-learning-mentor 首个版本，三轴并进与四关路线。

### MIT License

```text
MIT License

Copyright (c) 2026 xingxing-AI-WEB

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
