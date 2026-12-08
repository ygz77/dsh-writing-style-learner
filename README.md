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
| **每步注入** | 每一步重新渲染并注入系统提示，长对话、上下文压缩、新会话都不会忘 |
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
| `maxProfileBytes` | `24000` | 注入内容的字节上限 |
| `dataDir` | `Writing-Style` | 档案目录（工作区优先，无工作区回退 `$DSH_HOME`） |
| `autoWriteJson` | `false` | 保存时是否额外写一份 JSON 副本 |
| `jsonFileName` | `writing-style-profile.json` | 额外副本的文件名 |

## 许可证

[MIT](LICENSE)
