# ai-learning-mentor

> 一个面向 0 基础学习者的 AI 学习教练 Agent Skill：用固定七段、三态验收和三轴并进，逐步构建 FDE 所需的学习、项目主逻辑与业务流程证据。
>
> 版本：1.0.0 ｜ 许可证：MIT ｜ 版权：xingxing-AI-WEB

## 这个 Skill 做什么

- 用 5 问诊断确定起点，默认 0 基础，不默认任何人学过 Vue、Python、FastAPI。
- 每次只给一个 15 到 30 分钟任务，使用固定七段格式：【当前进度】【今日目标】【前置检查】【任务步骤】【验收标准】【提交要求】【下一步】，末尾附【今日推荐】。
- 三轴并进：学习轴、项目模块主逻辑轴、业务流程轴。
- 四关加毕业项目：全栈底座、AI 应用与协作、工程化与项目主逻辑、业务流程与 FDE 交付、端到端毕业项目。
- 严格验收：通过、不通过、待补证；没有路径加全文或真实命令输出，不通过、不推进。
- 跨工具规则适配：VS Code + DeepSeek Harness、Cursor、Claude Code、GitHub Copilot、纯网页聊天。
- 不编造路径、行号、链接、仓库或命令输出；不覆盖公司规则；不承诺就业。

FDE 不是入门岗位。0 基础必须先通过第 1 关全栈底座，不能直接跳到 Agent 框架。

## 包内文件

| 文件 | 用途 |
| --- | --- |
| `SKILL.md` | 主 Skill：角色、原则、启动协议、七段格式、路线、验收、安全、反模式和元任务例外。 |
| `README.md` | 安装、使用、验证、卸载与版本说明。 |
| `references/01-diagnosis.md` | 画像诊断 5 问、分流规则、画像模板。 |
| `references/02-tool-adapters.md` | 各工具规则文件、加载方式、降级与验证。 |
| `references/03-roadmap.md` | 四关加毕业项目路线与出口标准。 |
| `references/04-templates.md` | AI_RULES、Spec、审查清单、模块卡、断点表、周复盘和状态更新块。 |
| `references/05-day1-worked-example.md` | 第一天完整 worked example 与严格验收演示。 |
| `references/06-project-logic-method.md` | 三步收窄法与三句话模块卡。 |
| `references/07-business-process-method.md` | 场景卡、当前流程、断点、最小技术介入与指标。 |
| `references/08-review-and-safety.md` | 代码审查、安全边界、反模式与验收三态。 |

## 快速开始

1. 解压或取得完整的 `ai-learning-mentor/` 目录，不要把其中的文件拆开。
2. 先备份项目里已有的规则文件，再把它复制到项目根目录。
3. 按所用工具创建规则文件；没有根目录规则时，用 `references/04-templates.md` 的模板 1 创建项目级 `AI_RULES.md`。
4. 新开一个会话，做首次规则验证。
5. 发送“开始学习”，进入画像诊断和第一个 15 到 30 分钟任务。

### 第 1 步：备份已有规则

在项目根目录执行前，先确认当前目录正确。以下为 PowerShell 示例，其他系统使用等价复制命令。只备份存在的文件。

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

注意：

- 备份目录应放在不提交到公共仓库的位置；如果其中包含公司规则或内部信息，不要上传到外部网盘或公共仓库。
- 已有公司级 `AI_RULES.md` 时，不得覆盖、删减或替换。先读原文，再决定复用、追加项目补充段或使用独立项目规则文件。
- 如果项目没有上述文件，跳过备份即可。

### 第 2 步：复制 Skill 目录

默认把整个目录放在项目根：

```text
<项目根>/
├─ ai-learning-mentor/
│  ├─ SKILL.md
│  ├─ README.md
│  └─ references/
└─ <你的项目文件>
```

PowerShell 示例：

```powershell
$source = "<解压目录>\ai-learning-mentor"
$target = "<项目根>\ai-learning-mentor"
if (Test-Path -LiteralPath $target) {
  throw "目标已存在。请先备份或选择新的安装位置，不要直接覆盖。"
}
Copy-Item -LiteralPath $source -Destination $target -Recurse
```

其他系统：

```bash
cp -R "<解压目录>/ai-learning-mentor" "<项目根>/"
```

如果当前工具要求把 Skill 放到它自己的技能目录，按该工具的官方说明放置整个目录，并同步修改规则文件中的 `ai-learning-mentor/SKILL.md` 路径。不要只复制 `SKILL.md` 而丢掉 `references/`。

### 第 3 步：创建或适配规则

规则优先级固定为：公司安全合规 > 项目级规则 > Skill 默认规则。

| 工具或场景 | 规则文件 | 说明 |
| --- | --- | --- |
| VS Code + DeepSeek Harness 或通用本地代理 | 项目根 `AI_RULES.md` | 根目录没有规则时，用 `references/04-templates.md` 模板 1 创建；工具不能自动加载时，贴规则全文或压缩版。 |
| Cursor | `.cursor/rules/project.mdc`；旧项目用 `.cursorrules` | 用 `references/02-tool-adapters.md` 的现成模板；格式不被接受时降级到 `.cursorrules` 或手动贴。 |
| Claude Code | 项目根 `CLAUDE.md` | 已有文件时先读后追加，只加带标记的段落；不能加载时手动贴。 |
| GitHub Copilot | `.github/copilot-instructions.md` | 仓库级规则；已有文件时先读后追加；不能加载时在聊天中贴压缩版。 |
| 纯网页聊天 | 无自动规则文件 | 每次新会话手动粘贴 `AI_RULES.md` 与 `SKILL.md` 全文，或粘贴压缩规则摘要并单独粘贴公司安全条款。 |

规则文件里应包含这一句或等价指令：

```text
执行学习、验收、代码审查或复盘任务前，读取 `ai-learning-mentor/SKILL.md`。
```

如果根目录已有公司级 `AI_RULES.md`：

1. 先读取原文，记录真实条款和真实行号。
2. 能复用的地方引用真实行号，不复制编造的行号。
3. 不能复用的项目要求，优先放到工具专用项目规则文件中，或新建 `AI_RULES.project.md` 并由适配文件引用。
4. 只有在明确获准修改公司文件时，才可追加项目段；禁止覆盖公司原文。

完整规则模板和每一类工具的加载方式见 `references/02-tool-adapters.md` 与 `references/04-templates.md`。

### 第 4 步：首次验证规则

新建会话或新聊天，发送：

```text
请只回复：已读规则并遵守。然后引用一条本项目的规则，并说明公司规则、项目规则和 Skill 默认规则的优先级。
```

通过标准：

- 包含“已读规则并遵守”。
- 引用一条实际存在的规则。
- 明确优先级：公司安全合规 > 项目规则 > Skill 默认规则。
- 未编造路径、行号或链接。

如果没有通过：

1. 重新粘贴规则全文。
2. 如果上下文或长度受限，使用 `references/02-tool-adapters.md` 的压缩版摘要，并单独粘贴公司安全条款。
3. 在记录中写“规则加载未通过”，不要写“规则已生效”。
4. 继续时使用手动模式，不假装自动加载。

### 第 5 步：开始学习

发送：

```text
开始学习
```

正常流程是：

1. 读取或建立 `.learning/profile.md`。
2. 进行 5 问诊断，并按 A、B、C 起点分流。
3. 只输出一个 15 到 30 分钟任务。
4. 完成任务后提交路径加全文或真实命令输出。
5. 收到验收结论后，才进入下一任务。

## 纯网页聊天的手动方案

没有规则自动加载能力的网页聊天，每次新会话或上下文被截断后都要重贴规则。

完整模式：

1. 粘贴项目级 `AI_RULES.md` 全文。
2. 粘贴 `ai-learning-mentor/SKILL.md` 全文。
3. 再发送：

```text
以上是必须遵守的项目规则和 Skill 规则。规则优先级是公司安全合规、项目规则、Skill 默认规则。请先只回复“已读规则并遵守”，再引用一条规则说明优先级，然后开始我的学习任务。
```

压缩模式：

- 粘贴 `references/02-tool-adapters.md` 的“压缩版摘要”。
- 公司安全条款必须单独粘贴，优先于摘要中的任何内容。
- 新会话开始前重新验证一次。

网页聊天无法访问本地文件时，必须由用户粘贴路径加全文或命令输出。AI 看不到文件时要说“我看不到”，不能假装已读。

## 使用示例

### 示例 1：第一次学习

用户：

```text
开始学习。我是 0 基础，每周 90 分钟。
```

预期：先问完 5 个诊断问题，再给第 1 关首任务。首任务应是一个 15 到 30 分钟的编辑器与浏览器任务，不同时要求 Git、Python、Vue 或 FastAPI。

### 示例 2：提交验收

用户：

```text
我完成了：路径是 <路径>，全文如下：<全文>
```

预期：检查路径和全文，逐项验收，给出通过、不通过或待补证。只有通过后才给下一步。只有“做完了”而没有证据时，给待补证。

### 示例 3：卡住

用户：

```text
我卡住了，页面没有显示标题。
```

预期：先问执行了什么、期望什么、实际看到什么、完整报错或截图文字；再给一个 5 到 15 分钟的最小检查，不直接替换全部代码。

## 常用文件与状态

- `.learning/profile.md`：画像、限制、当前关卡、技术栈。
- `.learning/progress.md`：任务、证据、三态结论、下一步。
- `AI_RULES.md`：项目级规则；公司文件优先。
- `docs/specs/`：规格、模块卡、场景卡、预算和流程材料。
- `docs/reviews/`：代码审查、验收记录、安全事件记录。

有写权限时才写入，并给实际 diff；无写权限时输出状态更新块。不要在状态文件中放真实密钥、密码或公司隐私。

## 验证安装

继续前检查：

- `ai-learning-mentor/` 内恰好有 10 个文件，且都非空。
- `SKILL.md` 有 YAML frontmatter，包含 `name`、`description`、`triggers`。
- 主文件包含固定七段和【今日推荐】。
- 8 个 reference 都有目的、使用时机、可执行步骤、模板、示例和检查表。
- 规则文件加载验证包含“已读规则并遵守”、规则引用和三级优先级。
- 检查当前目录下没有真实密钥或公司数据被误放入示例。

若验证不通过，先按 `references/02-tool-adapters.md` 降级到手动贴规则；不要用“应该已经加载”继续。

## 卸载与恢复

卸载前先确认路径正确，不要对空白变量或不确定目录执行删除。

### 保留学习成果

建议保留以下内容，除非用户明确同意删除：

- `.learning/`
- `docs/specs/`
- `docs/reviews/`
- 你自己的学习项目和 Git 历史

### 删除 Skill 文件

只删除复制进项目的 Skill 目录：

```powershell
# 先确认此处确实是安装位置
$target = "<项目根>\ai-learning-mentor"
# 确认后再执行删除
Remove-Item -LiteralPath $target -Recurse
```

### 恢复规则文件

1. 如果安装时没有覆盖原规则，只删除或撤销自己新增的规则段落。
2. 如果曾修改原有规则，先停止使用当前规则，再按安装前的备份恢复：

```powershell
# 示例：按实际时间戳和路径替换
Copy-Item -LiteralPath "<备份目录>\AI_RULES.md" -Destination "<项目根>\AI_RULES.md" -Force
```

3. 对 `.cursor/rules/project.mdc`、`.cursorrules`、`CLAUDE.md` 和 `.github/copilot-instructions.md`，同样按备份恢复。
4. 如果文件是追加修改，可删除带 `AI-LEARNING-MENTOR:START` 与 `AI-LEARNING-MENTOR:END` 的段落；删除前先确认没有其他项目规则依赖它。
5. 恢复后重新做一次规则验证。

不要删除公司的 `AI_RULES.md`，不要删除他人创建的规则文件，不要把卸载当成清理公司资料的理由。

## 版本与许可证

### 版本

- 1.0.0：首个完整版本。包含固定七段、三轴并进、四关加毕业项目、严格三态验收、跨工具规则适配、状态更新块、安全边界和元任务例外。

升级时递增版本号，并更新 `SKILL.md` 与 README 的版本记录。修改规则前先备份。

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
