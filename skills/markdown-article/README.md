# Markdown Article

在 Markdown 文章里写下修改要求，让 Codex 就地研究、核验和修订，尽量保留你的语气、结构和引用方式。

## 使用前

- 行内代码和代码块之外的所有 `**...**` 都是作者指令，完成后会被删除。原文若用粗体表示强调，请先改用其他形式。
- 文章会原地更新。请让 Codex 能访问并修改目标文件；需要查证时，还需有可用的检索工具或你提供的资料。
- 格式脚本使用 Python 标准库，建议 Python 3.11+；无需安装 PyYAML、Pandoc 或 Word。独立复核模式需要宿主支持子代理。

## 安装

从本仓库的 `skills/markdown-article/` 取得以下文件，保留目录结构，放入用户目录下的 `.agents/skills/markdown-article/`：

```text
markdown-article/
├── SKILL.md
├── README.md
├── agents/openai.yaml
├── assets/author-notes.css
├── assets/vscode-author-notes.settings.json
├── references/vscode-preview.md
└── scripts/
    ├── _markdown_blocks.py
    ├── align_markdown_tables.py
    └── normalize_heading_spacing.py
```

Windows 用户目录通常是 `C:\Users\你的用户名`，macOS/Linux 为 `~`。已有安装沿用原位置，避免重复安装。若 Codex 未发现新 skill，重启后再试。发现机制见 [OpenAI 官方说明](https://learn.chatgpt.com/docs/build-skills)。

## 第一次使用

在文章中加入一条指令，例如：

```markdown
# 我的文章

本节讨论远程办公的影响。

**请补充一段关于远程办公利弊的分析，并注明关键证据的来源。**
```

然后在 Codex 中发送（替换为你的真实路径）：

```text
请用 $markdown-article 处理 C:\文章\示例.md 中的作者指令。
```

完成后检查正文和来源：新增内容应融入文章，已完成的粗体指令应消失。下一轮直接添加新指令，继续处理同一文件即可。

## 按需增加复核

- 默认 L0：`**补充这段论述的一手来源。**`，主代理直接处理。
- L1：`**/review 核验这项计算及其适用条件。**`，增加一名独立复核者。
- L2：`**/roundtable 检验这一结论最有力的支持与反证。**`，红蓝两名复核者分别找反证和支持。

复核者只提供意见，最终由主代理判断并编辑。复核会增加耗时和模型用量；重要结论仍需要你阅读确认。

## 给作者看的解释：/explain

写下 `**/explain 这两段是不是重复了？删掉第二段会丢掉什么？**`，Codex 会在相关段落旁留下原提示词和回答，供你对照阅读。两者都放在可整块删除的作者说明里。

```markdown
> <span class="author-note">🔴 作者说明（供作者阅读，可整段删除）</span>
>
> 原提示词　`/explain 这两段是不是重复了？删掉第二段会丢掉什么？`
>
> 两段都提到销量下降。只有第二段列了各地区的销量，能看出降幅主要来自华东。建议保留这组数据，删去重复的总量描述。
```

标题下的第一段用行内代码保留原提示词，只去掉外层的 `**`。如果同时使用了 `/review` 或 `/roundtable`，这些指令也会原样保留。后续处理时，Codex 不会重新执行这里的提示词，说明会一直保留到你要求修改、删除或整合。

请保留固定首行。说明的每行都以 `>` 开头，段间空行也写成 `>`，不带 `>` 的空行结束说明。普通引用不会被当作作者说明。

推荐按 [VS Code 配置说明](references/vscode-preview.md) 选择：源码编辑区安装 Highlight 扩展并合并随包设置，显示整块浅红底和滚动条标记；内置预览配置 CSS，显示整块红字。源码规则只适用于 Markdown，但也可能高亮代码围栏内的相同字面示例。未配置或使用 Codex 预览时，仍有红点和删除提示。转换为 DOCX 后，同一标记生成宋体、11 pt、红色、左对齐的说明，链接和行内代码同样处理，不添加背景色。

## 稿件状态与日期的对齐

标题下面的稿件状态、日期等说明，应使用独立的 `doc-meta` 标记。`markdown-article` 在编辑这类内容时会保留原文并添加标记；`markdown-docx` 据此采用黑色、12 pt、左对齐、无首行缩进的样式，正文继续使用原来的两端对齐。

```markdown
<span class="doc-meta">内部决策讨论稿\
政策核查截至某日</span>
```

行末反斜杠表示硬换行，避免依赖看不见的两个尾随空格。完整段落放在同一个 `span` 内；不要给普通正文套用这个标记。

## 研究资料与格式整理

处理 `示例.md` 时，会在旁边创建 `示例.research/`：`materials/` 保存实际采用的资料，`notes.md` 保存简要证据与计算依据，`discussion.md` 记录 L2 讨论。后续修改会优先复用这些材料。

Codex 会用 [标题空行脚本](scripts/normalize_heading_spacing.py) 整理全文标题，用 [表格对齐脚本](scripts/align_markdown_tables.py) 整理本轮新增或修改的表格；通常无需手动运行。两者都依赖同目录的 [_markdown_blocks.py](scripts/_markdown_blocks.py)，分享时不要漏掉。表格对齐效果请在等宽字体下查看。

完整行为约定见 [SKILL.md](SKILL.md)。
