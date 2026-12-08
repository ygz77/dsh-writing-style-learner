<p align="center">
  <img src="icon.svg" width="80" height="80" alt="Writing Style Learner" />
</p>

<h1 align="center">Writing Style Learner · 写作风格学习器</h1>

<p align="center">
  让 DSH 学会你的字体、字号、三线表、图注编号和行文习惯——之后每篇实验报告、每份思想汇报都按同一套风格写，长对话、长文档也不漂移。
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
  <a href="https://www.npmjs.com/package/dsh-writing-style-learner"><img alt="npm" src="https://img.shields.io/npm/v/dsh-writing-style-learner.svg?style=flat-square"></a>
  <a href="#安装"><img alt="DSH version" src="https://img.shields.io/badge/DSH-%E2%89%A5%200.2.1--rc.5-blueviolet?style=flat-square"></a>
  <a href="https://github.com/ygz77/dsh-writing-style-learner"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ygz77/dsh-writing-style-learner.svg?style=flat-square"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#配置">配置</a> ·
  <a href="#常见问题">常见问题</a>
</p>

---

## 它解决什么问题

写实验报告、思想汇报、课程作业这类「格式固定、每次都要重来」的材料时，最烦的往往不是内容，而是：

- 每次都要重新交代字体字号、页边距、三线表样式、图注编号规则；
- 对话一长，模型就开始忘掉开头定好的格式，逐渐「跑偏」；
- 换一个会话、换一节电池，之前调好的模板又得从头教一遍。

Writing Style Learner 把「教一次」变成「存下来」：

|  | 不用插件 | 用了插件 |
|---|---|---|
| 开始写作 | 每次重贴模板、逐条交代格式 | 一句「按实验报告风格写」 |
| 长对话 | 风格逐渐漂移 | 每一步重新注入档案，不漂移 |
| 新会话 | 全部归零 | 激活的档案自动生效 |
| 切换文体 | 手动重写提示词 | `activate_writing_style` 一键切换 |

## 核心特性

| 特性 | 说明 |
|---|---|
| **提炼风格** | 从样例中抽取结构、文本风格、编号、表格、字体、格式、插图、规则、示例等维度，不适用的维度写「无」 |
| **固化档案** | 风格存成 JSON 档案，不依赖上下文，重启、换会话都不丢 |
| **每步注入** | 通过 `ctx.systemPrompt.section()` 注入系统提示，**每一步重新渲染**，长对话、上下文压缩、新会话都不会忘 |
| **显式触发** | 不需要填表：贴一段文字、拖一个文档，用 `/writing-style` 触发学习即可 |
| **零内置风格** | 插件本身**不带任何预设风格**，`Writing-Style` 目录只在第一次保存时创建 |

支持的文体：实验报告、思想汇报、学术论文、公文、邮件、文案、小说……任何有「样例」的写作都能学。

## 快速开始

### 环境要求

- DeepSeek Harness **`>= 0.2.1-rc.5`**（见 `package.json` 的 `engines.dsh`）。
- 不需要额外依赖：插件只用 `node:fs` 读写 JSON。

### 安装

> 下面用 profile 名 `web`、目录 `D:\code\dsh-writing-style-learner` 举例，替换成你本机的真实值即可。
> profile 名就是 `dsh <name>` 里的那个名字；用 `dsh --help` 能看到可用模板（`web`、`tui` 等）。
> **如果你在用 DSH 桌面版**：它的 `desktop` profile 由应用自己管理，终端里的 `dsh plugin --profile desktop ...` 会报 `profile "desktop" is managed exclusively by the Electron application`——桌面用户请直接用「方式一」的图形界面安装。

**方式一：在 DSH 图形界面里安装（桌面版推荐）**

1. 打开侧边栏的 **插件**；
2. 选择 **添加插件**（或「安装本地目录」）；
3. 选择本仓库目录，或粘贴 `github:ygz77/dsh-writing-style-learner`。

**方式二：CLI 本地目录安装（改代码、调样式时用这个）**

先把仓库放到本地，进入仓库根目录，再执行。`.` 会按**当前目录**解析成插件包路径：

Windows PowerShell：

```powershell
cd D:\code\dsh-writing-style-learner
dsh plugin --profile web add .
```

macOS / Linux：

```sh
cd ~/code/dsh-writing-style-learner
dsh plugin --profile web add .
```

也可以不 `cd`，直接写绝对路径：

```powershell
dsh plugin --profile web add D:\code\dsh-writing-style-learner
```

几个注意点：

- 目录里必须能看到 `package.json` 和 `cordis.patch.yml`；
- 如果 `dsh` 命令不在 PATH 里（DSH 桌面版常见），请走「方式一」；
- 插件是**按 profile 安装**的：装进 `web`，只有 `web` profile 里会出现它。

**方式三：从 GitHub 源码安装**

```sh
dsh plugin --profile web add github:ygz77/dsh-writing-style-learner
```

**方式四：从 npm 安装**

```sh
dsh plugin --profile web add dsh-writing-style-learner
```

### 确认安装成功

1. 重启 DSH（启用热更新的 profile 可能无需重启）；
2. 在 **插件** 面板看到 **Writing Style Learner**，状态为已启用；
3. 新建会话，输入 `/writing-style`，能看到命令提示。

### 30 秒用起来

最稳妥的入口是斜杠命令：把样例和写作要求一起跟在 `/writing-style` 后面。

```text
/writing-style 学习这篇实验报告的写法，以后都按这个风格写，然后写实验三的报告：Transformer 训练与推理性能对比。
    [粘贴样例文字，或把 .docx / .md 拖进输入框]
```

- 命令会把 `/writing-style` 后面的内容（及附件）原样交给模型；
- 模型解析风格 → 调用 `save_writing_style` 保存并激活 → 按风格写作；
- 没有管理子命令，也不需要提前建档案。

> 不要只发一句「学习这个风格」：实测模型对这种口头请求的自动调用并不稳定，容易只口头答应而不保存。用 `/writing-style` 显式触发最可靠。

### 管理风格档案

全部用自然语言即可，模型会调用对应的工具：

| 你说 | 模型调用 | 效果 |
|---|---|---|
| 「列出我存过哪些写作风格」 | `list_writing_styles` | 查看所有档案 |
| 「切换到思想汇报风格」 | `activate_writing_style` | 切换激活档案 |
| 「现在用的是什么风格」 | `show_writing_style` | 查看当前激活的档案 |
| 「删掉实验报告风格」 | `clear_writing_style` | 删除档案 |

## 工作原理

```text
样例（文字 / 附件）
      │
      ▼
模型分析样例 ──► save_writing_style(title, profile, name, folder)
      │                    │
      │                    ├─ 写 <workspace>/Writing-Style/profiles.json
      │                    ├─ 写 <workspace>/Writing-Style/<folder>/<name>.json
      │                    └─ 设为当前激活档案
      ▼
每一步生成：systemPrompt.section("writing-style") 重新渲染档案并注入
      │
      ▼
正文 / 标题 / 列表 / 表格 / 图注 / 编号 / 排版 全程遵循同一风格
```

档案长这样（截取自一份真实的学习结果）：

```json
{
  "name": "lab-report-buaa",
  "title": "北航《深度学习系统》实验报告",
  "profile": {
    "summary": "北航《深度学习系统》课程实验报告：封面页＋五章正文，说明性、工程化，重事实与结论对应。",
    "text_style": "书面工程说明体，句子偏长，多用分号与破折号补充；先摆现象与代码做法，再给判断依据与结论。",
    "numbering": "章节编号手写在标题里：一 实验概述、二 实验配置……；二级用 3.1，三级用 3.2.1。",
    "tables": "只用三线表：宽 7110 DXA 居中，表头加粗居中 12pt，表体无框线，表注 9pt。",
    "fonts": "正文宋体 11.5pt、行距 1.25 倍；一级标题微软雅黑加粗 15pt；代码 Consolas 8pt。",
    "formatting": "A4，页边距上下左右 2.5cm；代码块灰底 F4F4F4、四周边框 C0C0C0。",
    "rules": [
      "全文不出现口语、表情与感叹号",
      "每个步骤固定三段式：代码功能 → 核心代码 → 本次运行结果"
    ]
  }
}
```

> 字体、字号、页边距这类特征，插件只负责**记录成规则**；真正落到文件上（例如生成 `.docx`）由模型和你使用的排版工具执行。

### 风格维度

`profile` 是自由对象，建议覆盖以下维度（不适用的写「无」）：

| 维度 | 记录内容 |
|---|---|
| `summary` | 一两句话概括整体语气与文风 |
| `text_style` | 语气语调、句式结构、用词偏好、人称、标点、修辞、段落节奏、惯用表达 |
| `illustrations` | 图如何描述、图注写法与编号、图的位置、正文如何引用图 |
| `numbering` | 章节/标题编号（`1.`、`1.1`、`一、`、`（一）`）、列表符号、层级缩进 |
| `tables` | 表格结构、表头样式、表注与编号、边框与对齐（含三线表粗细）、何时用表 |
| `fonts` | 中英文字体族、各级字号、加粗/斜体/下划线、颜色、封面特殊字体 |
| `formatting` | 标题层级、缩进与行距、对齐、页边距、空行、强调方式、日期数字格式 |
| `rules` | 必须遵守的显式规则，一条一项 |
| `examples` | 可选：能体现风格的简短片段 |

## 数据与备份

档案**按会话工作区隔离**：

| 情况 | 位置 |
|---|---|
| 有工作区 | `<workspace>/Writing-Style/profiles.json`，例如 `D:\Desktop\研究生资料\课程\深度学习系统\Writing-Style\profiles.json` |
| 无工作区 | `$DSH_HOME/Writing-Style/` |
| 每个风格的独立副本 | `<workspace>/Writing-Style/<folder>/<name>.json` |

目录结构示例：

```text
Writing-Style/
├── profiles.json                    # 聚合存储：所有档案 + 当前激活的 activeName
└── 实验报告/
    └── lab-report-buaa.json         # 每个风格一个子文件夹，文件夹名可自定义（folder）
```

- 插件包本身**不含任何风格数据**，文件夹只在第一次保存时出现；
- 想备份或换电脑，直接拷贝整个 `Writing-Style` 目录；
- **卸载插件不会删除** `Writing-Style`（它在工作区，不在插件包里）；
- 不同工作区互不影响：A 课程的报告风格不会跑到 B 项目的写作里。

## 配置

在 profile 的 `cordis.patch.yml` 中找到 Writing Style Learner 那一行，在 `config` 里覆盖默认值（改完重启 DSH）：

```yaml
config:
  maxProfileBytes: 60000   # 档案注入上限，默认 24000 字节
  sectionOrder: 120        # 注入位置往后挪一点
```

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `sectionName` | `writing-style` | 系统提示的 section 名 |
| `sectionOrder` | `100` | 在组装提示中的位置 |
| `maxProfileBytes` | `24000` | 注入内容的字节上限（UTF-8；中文约 3 字节/字，24000 字节约 8000 汉字） |
| `dataDir` | `Writing-Style` | 档案目录；相对路径按工作区解析，缺省带回退 `$DSH_HOME` |
| `autoWriteJson` | `false` | 保存时是否额外写一份 JSON 副本 |
| `jsonFileName` | `writing-style-profile.json` | 额外副本的文件名 |

`save_writing_style` 还支持 `folder`（子文件夹名，默认等于档案键名）和 `file_path`（把完整档案额外导出到指定路径）。

## 常见问题

**Q：说了「学习这个风格」，模型没有保存？**

这是已知的体验问题：模型不一定自动调用工具。请改用 `/writing-style <样例内容>` 显式触发，或在对话里明确说「调用 `save_writing_style` 保存并激活这个风格」。同时确认插件已启用。

**Q：风格在新会话里还在吗？**

在同一个工作区里，`profiles.json` 记录了 `activeName`，新会话会继续沿用；换了工作区则是另一套档案。

**Q：档案太长会被截断吗？**

会。注入内容超过 `maxProfileBytes` 时按字节截断，并附一句「（风格档案过长，已按字节预算截断）」。把上限调大即可，但别超过上下文预算。

**Q：字体、字号、页边距能自动排版吗？**

插件只把特征记成规则文本；是否真正落到文档，取决于随后用 `docx`/`pptx` 等工具生成时是否严格按规则执行。想要「字面级别」的还原，请在样例里给出精确字号，并在生成后验收。

**Q：多个工作区会互相污染吗？**

不会。档案按工作区隔离，各自有独立的 `Writing-Style`。

**Q：卸载插件会丢风格吗？**

不会，风格在工作区里；重装后同一工作区直接可用。

**Q：支持哪些文体？**

任意。插件零内置模板，完全由你提供的样例决定。

## 兼容性

- DSH `>= 0.2.1-rc.5`；
- Host 插件：`inject = ["tools", "systemPrompt"]`，另注册 `/writing-style` 斜杠命令；
- 纯 `node:fs` 持久化，无外部依赖；
- 提供 `zh` / `en` 界面文案（`locale/`）与插件图标（`icon.svg`）。

## 开发与调试

```sh
git clone https://github.com/ygz77/dsh-writing-style-learner.git
cd dsh-writing-style-learner
dsh plugin --profile web add .
```

改完 `index.js` 后重启 DSH（或依赖 HMR）即可生效；风格数据直接看工作区的 `Writing-Style/profiles.json` 验证。

```text
.
├── index.js             # Host 插件：5 个工具 + 系统提示注入 + /writing-style 命令
├── cordis.patch.yml     # 插件行声明
├── package.json         # engines.dsh、dsh.bundle、exports
├── icon.svg             # 插件图标
├── locale/{zh,en}.json  # 界面文案
├── README.md
└── LICENSE
```

## 许可证

[MIT](LICENSE)
