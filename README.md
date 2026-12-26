# Elsevier 风格论文写作与投稿模板

## 目录结构

```text
Elsevier-Paper-Templates-main/
├── 01.Cover Letter/       投稿信
├── 02.封面页/             作者与单位
├── 03.abstract/           独立摘要
├── 04.Highlights/         研究亮点
├── 05.Manuscripts/        论文主稿
│   ├── Word模板/          单栏与双栏
│   └── LaTeX模板/         5 个编译入口
├── 06.Data availability/  数据声明
├── 07.作者邮箱/           邮箱清单
├── 08.Author biography and photo/
│   ├── MiraChen.docx      作者简介
│   └── MiraChen.png       作者照片
└── README.md              使用说明
```

## 模板简介

本仓库提供 Elsevier 期刊论文写作与投稿材料模板，包含英文示例和中文使用说明。

- **论文主稿**　Word 提供单栏、双栏两种版式及 PDF 预览。LaTeX 提供 CAS 和 elsarticle 两套模板，共 5 个编译入口。
- **配套材料**　包括投稿信、封面页、摘要、研究亮点、数据可用性声明、作者邮箱清单和作者简介，共 7 份可编辑的 Word 文档，另附 1 张示例头像。

文件夹编号用于查找材料。部分文档仅供在线填写时参考。稿件格式、匿名要求和必交附件以目标期刊的 **Guide for Authors（作者指南）** 及投稿系统提示为准。

**[下载完整模板（ZIP）](https://github.com/manman-linlin/Elsevier-Paper-Templates/archive/refs/heads/main.zip)**　无需注册 GitHub 账号或安装 Git。

[**v1.0.0 分项下载**](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/tag/v1.0.0)　[Word 主稿](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/download/v1.0.0/Elsevier-Word-Templates.zip) · [投稿附件](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/download/v1.0.0/Elsevier-Submission-Materials.zip) · [LaTeX CAS](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/download/v1.0.0/Elsevier-LaTeX-CAS.zip) · [LaTeX elsarticle](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/download/v1.0.0/Elsevier-LaTeX-elsarticle.zip)

[下载与解压](#下载与解压) · [快速开始](#快速开始) · [投稿材料清单](#投稿材料清单) · [投稿示例](#投稿示例) · [用 LaTeX 写作](#用-latex-写作) · [投稿前检查](#投稿前检查) · [常见问题](#常见问题) · [来源与许可](#来源与许可)

## 下载与解压

完整模板包含全部 8 个文件夹。仅需某一类材料时，可直接选择上方的分项下载链接。两个 LaTeX 分项压缩包可直接上传至 Overleaf。以下步骤适用于完整模板。

1. **下载压缩包。** 点击上方的“下载完整模板”，或在[仓库首页](https://github.com/manman-linlin/Elsevier-Paper-Templates)点击文件列表右上方的绿色 **Code** 按钮，选择 **Download ZIP**。
2. **解压文件。** 在浏览器的下载记录或电脑的“下载”文件夹中找到 `Elsevier-Paper-Templates-main.zip`。在 Windows 上右键单击压缩包，选择“全部解压缩”或“全部提取”。在 macOS 上双击压缩包即可解压。
3. **选取材料。** 打开解压后的目录，按 `01` 至 `08` 的编号查找所需文件。将文件复制到论文工作目录后再编辑，以保留原始模板。

`.docx` 文件可用 Word 编辑，`.pdf` 文件用于预览排版，`README.md` 为本页使用说明。

**单独下载文件**　以[投稿信](01.Cover%20Letter/Cover%20Letter.docx)为例，打开文件链接，点击页面右上方的下载图标（**Download raw file**）或 **Download**。即使网页未显示文档预览，仍可下载后用 Word 打开。操作图示见 [GitHub 文件下载指南](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-files-from-github)。

## 快速开始

- **已有主稿**　如稿件格式符合期刊要求，可直接对照[投稿材料清单](#投稿材料清单)准备附件。
- **使用 Word**　打开 `05.Manuscripts` → `Word模板`，根据写作和排版需求[选择单栏或双栏版](#用-word-写作)。
- **使用 LaTeX 或 Overleaf**　打开 `05.Manuscripts` → `LaTeX模板`，根据期刊指定的文档类及引用格式[选择主文件](#用-latex-写作)。

| Word 单栏写作版 | Word 双栏展示版 | LaTeX CAS 双栏 |
|:---:|:---:|:---:|
| [![Word 单栏论文首页](05.Manuscripts/Word模板/previews/single-column.png)](05.Manuscripts/Word模板/previews/single-column.pdf) | [![Word 双栏论文首页](05.Manuscripts/Word模板/previews/double-column.png)](05.Manuscripts/Word模板/previews/double-column.pdf) | [![LaTeX CAS 双栏论文首页](05.Manuscripts/LaTeX模板/previews/cas-dc.png)](05.Manuscripts/LaTeX模板/previews/cas-dc.png) |
| [模板](05.Manuscripts/Word模板/单栏Elsevier-template.docx) · [PDF](05.Manuscripts/Word模板/previews/single-column.pdf) | [模板](05.Manuscripts/Word模板/双栏Elsevier_template.docx) · [PDF](05.Manuscripts/Word模板/previews/double-column.pdf) | [源码](05.Manuscripts/LaTeX模板/cas/main-dc.tex) · [指南](05.Manuscripts/LaTeX模板/README.md) |

### 用 Word 写作

[单栏版](05.Manuscripts/Word模板/单栏Elsevier-template.docx)适用于初稿撰写和合作者审阅。[双栏版](05.Manuscripts/Word模板/双栏Elsevier_template.docx)可用于检查双栏排版下的图表宽度、文字大小和分页效果。

1. 打开所选模板，例如 `单栏Elsevier-template.docx`，通过“文件 → 另存为”保存为 `Manuscript.docx`。
2. 替换论文标题、作者、单位、通信邮箱、摘要和关键词。双击页眉，修改作者简称和短标题。
3. 粘贴正文时选择“仅保留文本”，再从“开始 → 样式”中选择 `Els-body-text`。保留原有分节符，避免改变栏数和分页。
4. 右键单击示例图片，选择“更改图片”。图 2 为可编辑图表，选中后可通过“图表设计 → 编辑数据”修改数值。
5. 在 Windows 版 Word 正文中按 `Ctrl+A`，再按 `F9` 更新题注和交叉引用。导出 PDF 后，逐页检查图表边界、图注位置和分页。

公式编辑、通栏插图及自动编号的操作步骤见 [Word 写作指南](05.Manuscripts/Word模板/README.md)。

## 投稿材料清单

下表列出投稿系统中常见的英文名称及对应材料。左栏链接指向文件夹，右栏链接指向具体文件或主稿模板目录。

| 编号与英文名称 | 对应材料及填写说明 |
|---|---|
| [01 · Cover Letter](01.Cover%20Letter/) | [投稿信](01.Cover%20Letter/Cover%20Letter.docx)　注明期刊名称、论文标题和文章类型，简述研究问题、主要发现及其与期刊读者的关系。核实信末各项声明。 |
| [02 · Title Page](02.封面页/) | [封面页](02.封面页/封面页.docx)　按署名顺序列出作者，通过上标标明所属单位，并注明通信作者及其邮箱。 |
| [03 · Abstract](03.abstract/) | [独立摘要](03.abstract/abstract.docx)　摘要内容应与定稿一致，并符合字数限制。若系统分别设置标题、摘要和关键词输入框，摘要栏仅填写摘要正文。 |
| [04 · Highlights](04.Highlights/) | [研究亮点](04.Highlights/Highlights.docx)　示例包含 5 条英文要点，每条概括一项发现。实际条数、字符上限及空格计数方式以期刊要求为准。 |
| [05 · Manuscript](05.Manuscripts/) | [Word](05.Manuscripts/Word模板/) 或 [LaTeX](05.Manuscripts/LaTeX模板/)　按期刊要求选择主稿格式。标注为 Blinded Manuscript 或 Manuscript without Author Details 的上传项对应匿名稿。 |
| [06 · Data Availability Statement](06.Data%20availability/) | [数据可用性声明](06.Data%20availability/Data%20availability.docx)　说明数据来源、版本和获取方式。公开数据可提供 DOI 或网址，受限数据应说明访问限制及适用的申请条件。 |
| [07 · Author Details](07.作者邮箱/) | [作者邮箱清单](07.作者邮箱/作者邮箱.docx)　按署名顺序整理邮箱，供在线录入时核对。右键单击邮箱并选择“编辑超链接”，同时修改显示文字和链接中的邮件地址。 |
| [08 · Author Biography / Photo](08.Author%20biography%20and%20photo/) | [英文简介](08.Author%20biography%20and%20photo/MiraChen.docx) 与 [示例头像](08.Author%20biography%20and%20photo/MiraChen.png)　按期刊要求提供。每位作者的简介和照片可采用相同的文件名，仅扩展名不同，如 `MiraChen.docx` 和 `MiraChen.png`。 |

## 投稿示例

以下以采用双匿名审稿的 Word 稿件为例。假设投稿页面列出 5 项要求，其中 3 项需上传文件，另 2 项需在线填写。

| 投稿页面提示 | 操作 |
|---|---|
| Upload → Title Page | 使用 `02` 中的封面页填写完整署名信息，保存为 `Title Page.docx` 并上传。 |
| Upload → Blinded Manuscript | 保留完整定稿，另存副本为 `Blinded Manuscript.docx`。按匿名要求移除姓名、单位等信息，检查页眉、致谢、批注和文档属性后上传。 |
| Upload → Highlights | 根据论文结果改写 `04` 中的研究亮点，保存为 `Highlights.docx` 并上传。 |
| Enter Abstract | 将 `03` 中的摘要正文粘贴至输入框，保存后核对特殊符号和换行。 |
| Add Authors | 对照 `02` 和 `07`，按署名顺序录入姓名、单位和邮箱，指定通信作者。 |

本例仅需上传封面页、匿名主稿和研究亮点。若系统提供审稿版 PDF 预览，提交前应核对正文、页眉及文件属性。Windows 版 Word 的文档检查步骤见[匿名送审说明](05.Manuscripts/Word模板/README.md#匿名送审)。

> 正式投稿通过目标期刊的投稿系统完成。请勿将未公开稿件、作者邮箱清单或照片上传至本公开仓库。

## 用 LaTeX 写作

根据期刊要求选择 [`cas/`](05.Manuscripts/LaTeX模板/cas/) 或 [`elsarticle/`](05.Manuscripts/LaTeX模板/elsarticle/) 文件夹，完整复制其中的源文件、样式、图片和文献库。同一目录下的主文件共用正文和参考文献，切换版式或引用格式时只需更换编译入口。

| 文档类 | 版式或引用格式 | 编译入口 |
|---|---|---|
| CAS | 单栏 | [main-sc.tex](05.Manuscripts/LaTeX模板/cas/main-sc.tex) |
| CAS | 双栏 | [main-dc.tex](05.Manuscripts/LaTeX模板/cas/main-dc.tex) |
| elsarticle | 数字编号 | [main-num.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num.tex) |
| elsarticle | 作者与编号 | [main-num-names.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num-names.tex) |
| elsarticle | 作者与年份 | [main-harv.tex](05.Manuscripts/LaTeX模板/elsarticle/main-harv.tex) |

**Overleaf**　选择上方的 CAS 或 elsarticle 分项压缩包，在 Overleaf 中选择 **New Project → Upload Project**，直接上传 ZIP。将上表对应的文件设为主文件，编译器选用 pdfLaTeX。如使用完整仓库，需先将 `cas` 或 `elsarticle` 文件夹内的内容单独压缩，确保主文件位于 ZIP 根目录。

**本地编译**　安装包含 pdfLaTeX、BibTeX 和 latexmk 的 TeX 发行版。以 CAS 双栏为例，在 `cas` 目录中打开终端，运行以下命令生成 `main-dc.pdf`。

```sh
latexmk -pdf main-dc.tex
```

`paper.tex` 用于编辑题名、作者和摘要，`body.tex` 用于撰写正文，`references.bib` 用于管理参考文献。

**双匿名送审**　默认生成署名稿。使用匿名副本时，在所选主文件的 `\documentclass` 方括号内保留原有选项并追加 `,doubleblind`。例如，CAS 双栏的文档类声明为 `\documentclass[a4paper,fleqn,doubleblind]{cas-dc}`。重新编译后，检查正文、页眉、邮件链接和 PDF 属性中的“作者”字段。

**匿名 PDF 与匿名源码需分别检查。** 若期刊还要求上传匿名源码，在投稿副本的 `paper.tex` 中删除 `% BEGIN AUTHOR` 与 `% END AUTHOR` 之间的内容，保留外层条件语句。另行核对致谢、基金、作者贡献、文件名及补充材料，排除可识别作者身份的信息和旧版编译文件。

[LaTeX 中文指南](05.Manuscripts/LaTeX模板/README.md) · [LaTeX guide in English](05.Manuscripts/LaTeX模板/README.en.md)

## 投稿前检查

各文件独立保存，修改主稿后，附件和投稿系统中的内容不会自动更新。Word、LaTeX 与配套材料采用同一篇示例论文，正文篇幅及图表编号随版本而异。投稿前以最终主稿为准。

- [ ] 主稿、附件和投稿系统中的标题、摘要、署名顺序、单位和通信邮箱一致。
- [ ] 已替换示例内容，并检查页眉、邮件链接、文档属性及图表中的嵌入数据。
- [ ] 全体作者已同意投稿。如需提交作者照片，已取得本人授权。
- [ ] 已核实作者贡献、投稿状态、基金、致谢、利益冲突、数据可用性及适用的 AI 使用声明。
- [ ] 匿名稿的正文、文件名、批注、修订记录和补充材料符合期刊的匿名要求。
- [ ] 已更新图表编号和文献引用，并逐页检查最终 PDF 的图注、公式、通栏图表和分页。

可使用 Word 的“查找”功能逐项搜索示例文字，如 `Example Journal of Computer Vision`、`When two pixels`、`M. Chen`、`Mira Chen`、`Theo Bell`、`Elena Ruiz`、`Example University` 和 `example.org`。

## 常见问题

<details>
<summary>投稿信与 Highlights 如何表述同一项研究结果？</summary>

投稿信侧重研究结果的意义，Highlights 则概括具体发现。以 Word 示例论文的表 1 为例，宽 14 像素的检测框水平平移 2 像素后，交并比（IoU）恰好为 0.75。投稿信可据此说明阈值判定规则对评估结果的影响。Highlights 可直接指出，在该条件下，采用 `IoU ≥ 0.75` 时匹配成功，采用 `IoU > 0.75` 时匹配失败。

</details>

<details>
<summary>修改 LaTeX 正文后，预览为何未更新？</summary>

`cas/` 和 `elsarticle/` 各有独立的 `paper.tex` 和 `body.tex`。编译入口应与修改的文件位于同一目录。例如，修改 `cas/body.tex` 后，应编译 `cas/main-sc.tex` 或 `cas/main-dc.tex`。若参考文献显示问号，可检查引用键并重新运行 latexmk。

</details>

<details>
<summary>数据可用性声明应如何修改？</summary>

示例声明说明了如何根据给定的检测框尺寸和位移复算结果，无需外部数据集。实际投稿时，需按研究情况说明数据来源、版本、获取方式和访问限制，公开数据应提供可用的链接或标识符。声明可按期刊要求写入正文、在线填写或作为独立文件上传。

</details>

<details>
<summary>如何反馈模板使用问题？</summary>

可通过 [GitHub Issues](https://github.com/manman-linlin/Elsevier-Paper-Templates/issues) 提交问题，注明模板文件名、Word 或 TeX 版本、操作步骤、预期效果和实际结果。建议使用仓库中的示例文件复现问题。公开截图或日志前，应移除姓名、邮箱、本机路径和未公开数据。

</details>

## 来源与许可

Word 版式参考及相关论文出处见 [Word 写作指南](05.Manuscripts/Word模板/README.md)。LaTeX 部分保留了[上游源码](05.Manuscripts/LaTeX模板/upstream/)及原始声明，各组件的版本、来源和许可范围见 [NOTICE](05.Manuscripts/LaTeX模板/NOTICE.md)。本仓库未另设统一许可证。

英文示例由 AI 辅助起草。示例中的作者、机构、邮箱、履历和投稿声明均为虚构，Mira Chen 的头像由 AI 生成。

## 更新记录

[**v1.0.0**](https://github.com/manman-linlin/Elsevier-Paper-Templates/releases/tag/v1.0.0) · 2026-12-26　统一主稿与附件的示例信息，清理 Word 文档及内嵌工作簿的示例属性，完善 LaTeX 双匿名送审设置，提供 4 个独立下载包。5 个 LaTeX 入口均已在本地通过署名和匿名编译测试。
