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

## 整理说明

这套模板是我根据自己以往向 Elsevier 旗下期刊投稿的实际流程整理的。一篇论文写完后，投稿系统可能还会要求单独填写摘要、上传研究亮点，或逐位录入作者的单位和邮箱。为了方便查找和复用，我把当时准备的材料按用途分成了上面的 8 个文件夹。

公开分享前，我用英文示例替换了原稿内容，用虚构信息替换了真实的作者资料，并补充了中文使用说明。无论你是准备第一次投稿，还是已经写完论文、只差几份附件，都可以按需取用。

> 本仓库为个人整理的非官方模板。文件夹编号仅用于查找。具体要交哪些文件、采用什么格式、是否需要匿名，请以目标期刊的 **Guide for Authors（作者指南）** 和投稿系统提示为准。

**[下载整套模板（ZIP 压缩包）](https://github.com/manman-linlin/Elsevier-Paper-Templates/archive/refs/heads/main.zip)**　无需注册 GitHub 账号，也无需安装 Git。

[下载与解压](#下载与解压) · [快速开始](#快速开始) · [准备投稿附件](#投稿材料清单) · [模拟一次投稿](#投稿示例) · [用 LaTeX 写论文](#用-latex-写作) · [投稿前检查](#投稿前检查) · [常见问题](#常见问题) · [来源与许可](#来源与许可)

## 下载与解压

1. **下载到电脑。** 点击上方的“下载整套模板”。也可以回到[仓库首页](https://github.com/manman-linlin/Elsevier-Paper-Templates)，在文件列表右上方点击绿色的 **Code** 按钮，再选 **Download ZIP**。两种方式任选其一。
2. **找到并解压。** 在浏览器的下载记录或电脑的“下载”文件夹里找到 `Elsevier-Paper-Templates-main.zip`。Windows 用户右键点击压缩包，选择“全部解压缩”或“全部提取”。Mac 用户双击压缩包即可。
3. **找到模板。** 打开解压后的文件夹，直到看到 `01.Cover Letter` 到 `08.Author biography and photo` 这 8 个文件夹。`.docx` 是可以用 Word 编辑的文档，`.pdf` 用来预览排版。`README.md` 的内容就是本页说明，可以继续在浏览器里看。
4. **保留一份原样模板。** 在电脑上新建一个“我的论文投稿”文件夹，把要用的文件复制进去再修改。直接在压缩包里编辑，容易找不到保存后的文件。

**只下载一份附件。** 以[投稿信](01.Cover%20Letter/Cover%20Letter.docx)为例，点击文件链接后，在文件页面右上方找向下的箭头（**Download raw file**）或 **Download**。即使网页无法预览 Word 文档，也可以下载后用 Word 打开。还可以查看 [GitHub 官方下载图解](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-files-from-github)。

> GitHub 供大家下载模板。请把自己的稿件和作者资料保存在私人文件夹中，正式投稿时登录期刊的投稿系统。请勿把未发表论文、邮箱清单或个人照片上传到这个公开仓库。

## 快速开始

- **已经写好主稿**　如果现有格式符合期刊要求，可以保留原稿，直接对照[投稿材料清单](#投稿材料清单)补齐附件。
- **打算用 Word 写**　打开 `05.Manuscripts` → `Word模板`，从[单栏版](#用-word-写作)开始。只用 Word 的读者可以跳过 LaTeX 部分。
- **打算用 LaTeX 或 Overleaf 写**　进入 `05.Manuscripts` → `LaTeX模板`，按[期刊指定的格式选择主文件](#用-latex-写作)。

### 用 Word 写作

| Word 单栏写作版 | Word 双栏展示版 | LaTeX CAS 双栏 |
|:---:|:---:|:---:|
| [![Word 单栏论文首页](05.Manuscripts/Word模板/previews/single-column.png)](05.Manuscripts/Word模板/previews/single-column.pdf) | [![Word 双栏论文首页](05.Manuscripts/Word模板/previews/double-column.png)](05.Manuscripts/Word模板/previews/double-column.pdf) | [![LaTeX CAS 双栏论文首页](05.Manuscripts/LaTeX模板/previews/cas-dc.png)](05.Manuscripts/LaTeX模板/previews/cas-dc.png) |
| [模板](05.Manuscripts/Word模板/单栏Elsevier-template.docx) · [PDF](05.Manuscripts/Word模板/previews/single-column.pdf) | [模板](05.Manuscripts/Word模板/双栏Elsevier_template.docx) · [PDF](05.Manuscripts/Word模板/previews/double-column.pdf) | [源码](05.Manuscripts/LaTeX模板/cas/main-dc.tex) · [指南](05.Manuscripts/LaTeX模板/README.md) |

1. **另存为自己的主稿。** 打开[单栏版](05.Manuscripts/Word模板/单栏Elsevier-template.docx)（`单栏Elsevier-template.docx`），点“文件 → 另存为”，保存为 `Manuscript.docx`。想先看成稿效果，可以打开 `previews` 里的 PDF。[双栏版](05.Manuscripts/Word模板/双栏Elsevier_template.docx)适合查看双栏图文排版，投稿时按期刊要求选用。
2. **先换首页，再换正文。** 依次替换题名、作者、单位、通信邮箱、摘要和关键词。双击页眉，修改作者简称和短标题。粘贴正文时选择“仅保留文本”，在“开始 → 样式”里选 `Els-body-text`。保留原有分节符，以免打乱栏数和分页。
3. **替换图表，更新编号。** 右键单击示例图片可选择“更改图片”。图 2 是可编辑图表，选中后用“图表设计 → 编辑数据”替换示例数值。Windows 版 Word 可在正文中按 `Ctrl+A` 全选，再按 `F9` 更新题注和交叉引用。
4. **导出 PDF 复查。** 逐页查看图片是否清晰、表格是否超出页边距、标题和图注是否被拆到下一页。需要新增公式、通栏插图或自动编号时，请看 [Word 写作指南](05.Manuscripts/Word模板/README.md)。

## 投稿材料清单

先打开目标期刊的作者指南，确认文章类型和审稿方式。下表把投稿系统中常见的英文名称和本地文件对应起来。左栏的编号对应上面的文件夹，点击英文名称可打开该文件夹。右栏可直接找到对应的模板。

| 编号与系统提示 | 对应模板与填写要点 |
|---|---|
| [01 · Cover Letter](01.Cover%20Letter/) | [投稿信](01.Cover%20Letter/Cover%20Letter.docx)　换成目标期刊名、论文题名和文章类型。用简短的一段说明研究解决了什么问题、主要发现是什么、为什么适合这本期刊。逐条核实信末的投稿声明。 |
| [02 · Title Page](02.封面页/) | [封面页](02.封面页/封面页.docx)　按署名顺序填写所有作者，核对单位上标、通信作者标记和邮箱。若期刊要求单独提供署名信息，可用这一份。 |
| [03 · Abstract](03.abstract/) | [独立摘要](03.abstract/abstract.docx)　从定稿复制摘要，核对字数限制。若系统只提供摘要输入框，粘贴摘要正文即可，题名和关键词填在各自的栏目。 |
| [04 · Highlights](04.Highlights/) | [研究亮点](04.Highlights/Highlights.docx)　参考文件中的 5 条英文示例，每条写一个具体发现。按期刊要求调整条数和每条的字符数，留意空格是否计入。 |
| [05 · Manuscript](05.Manuscripts/) | [Word](05.Manuscripts/Word模板/) 或 [LaTeX](05.Manuscripts/LaTeX模板/)　选择一种格式准备主稿。看到 Blinded Manuscript 或 Manuscript without Author Details 时，按要求准备匿名副本。 |
| [06 · Data Availability Statement](06.Data%20availability/) | [数据声明](06.Data%20availability/Data%20availability.docx)　说明数据来自哪里、如何获取、是否有限制。公开数据写明版本和链接，受限数据说明限制与申请条件。按系统要求放在正文、输入框或独立文件中。 |
| [07 · Author Details](07.作者邮箱/) | [邮箱清单](07.作者邮箱/作者邮箱.docx)　按封面页顺序整理邮箱，供逐位录入作者时核对。右键邮箱，选择“编辑超链接”，同时修改显示文字和链接中的邮件地址。 |
| [08 · Author Biography / Photo](08.Author%20biography%20and%20photo/) | [英文简介](08.Author%20biography%20and%20photo/MiraChen.docx) 与 [示例头像](08.Author%20biography%20and%20photo/MiraChen.png)　期刊要求时再准备。每位作者的简介和照片用同一个姓名命名，如 `MiraChen.docx` 与 `MiraChen.png`。 |

## 投稿示例

假设你用 Word 写完了论文，期刊采用双匿名审稿。投稿页面要求上传 **3 份文件**，并在线填写摘要和作者信息。下表演示如何逐项准备。

| 页面提示 | 你需要做的事 |
|---|---|
| Upload → Title Page | 从 `02` 准备完整署名的封面页，另存为 `Title Page.docx`。 |
| Upload → Blinded Manuscript | 保留 `05` 的完整定稿，另存为 `Blinded Manuscript.docx`。按期刊要求移除署名、单位等身份信息，并检查页眉、致谢、批注和文档属性。 |
| Upload → Highlights | 从 `04` 准备 `Highlights.docx`，逐条核对亮点与正文结果。 |
| Enter Abstract | 从 `03` 复制最终摘要到文本框，保存后检查特殊符号和换行。 |
| Add Authors | 对照 `02` 和 `07` 逐位填写姓名、单位及邮箱，核对作者顺序并选定通信作者。 |

这个例子只上传前三行的文件。后两行在网页里填写，**不用把整套 ZIP 或全部 8 个文件夹上传**。如果系统还要求投稿信或数据声明，再从 `01` 或 `06` 补充。如果系统提供审稿人视角的 PDF 预览，提交前打开它，确认匿名稿里没有出现作者资料。

## 用 LaTeX 写作

如果期刊指定了文档类，请按要求选择。把对应的 [`cas/`](05.Manuscripts/LaTeX模板/cas/) 或 [`elsarticle/`](05.Manuscripts/LaTeX模板/elsarticle/) 文件夹完整复制到自己的论文目录。不要只下载单个 `.tex` 文件，编译还会用到同一文件夹中的样式、图片和参考文献。

| 文档类 | 版式或引用格式 | 编译入口 |
|---|---|---|
| CAS | 单栏 | [main-sc.tex](05.Manuscripts/LaTeX模板/cas/main-sc.tex) |
| CAS | 双栏 | [main-dc.tex](05.Manuscripts/LaTeX模板/cas/main-dc.tex) |
| elsarticle | 数字编号 | [main-num.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num.tex) |
| elsarticle | 作者与编号 | [main-num-names.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num-names.tex) |
| elsarticle | 作者与年份 | [main-harv.tex](05.Manuscripts/LaTeX模板/elsarticle/main-harv.tex) |

**在 Overleaf 上写作**　打开所选的 `cas` 或 `elsarticle` 文件夹，选中里面的全部文件和子文件夹，单独压缩成一个 ZIP。打开这个 ZIP 时应能直接看到上表对应的主文件。上传到 Overleaf 后，选定主文件，使用 pdfLaTeX 编译。

**在电脑上编译**　安装包含 pdfLaTeX、BibTeX 和 latexmk 的 TeX 发行版。在复制出的 `cas/` 目录中运行以下命令，即可生成双栏示例 `main-dc.pdf`。

```sh
latexmk -pdf main-dc.tex
```

在 `paper.tex` 中修改题名、作者和摘要，在 `body.tex` 中撰写正文，用 `references.bib` 管理参考文献。

[LaTeX 中文指南](05.Manuscripts/LaTeX模板/README.md) · [LaTeX guide in English](05.Manuscripts/LaTeX模板/README.en.md)

## 投稿前检查

**各文件独立保存，修改一处不会同步到其他文件。** Word 主稿与投稿信共用示例题名，LaTeX 示例的题名和作者人数均有不同。封面页和邮箱清单使用虚构姓名，主稿使用占位署名。

- [ ] 以定稿为准，逐项核对题名、摘要、署名顺序、单位及通信邮箱，确保附件与投稿系统中的信息一致。
- [ ] 用 Word 的“查找”逐份搜索 `Example Journal of Computer Vision`、`When two pixels`、`First Author`、`Mira Chen`、`Theo Bell`、`Elena Ruiz`、`Example University` 和 `example.org`，清除残留的示例内容。
- [ ] 单独检查页眉、邮件链接、文档属性和图表中的示例数据。需要作者照片时，换成经本人授权的照片。
- [ ] 确认全体作者同意投稿，核实作者贡献、投稿状态、基金、致谢、利益冲突、数据可用性及适用的 AI 使用声明。
- [ ] 如需匿名送审，按期刊要求分离作者信息，检查正文、文件名、批注、修订记录和补充材料。
- [ ] 更新图表编号和文献引用，逐页检查最终 PDF，确认图注、公式、通栏图表和分页显示正常。

## 常见问题

<details>
<summary>怎样从同一项结果写出投稿信和 Highlights？</summary>

在 Word 主稿的表 1 中，宽 14 像素的检测框水平平移 2 像素后，交并比（IoU）恰好等于 0.75。投稿信用这个边界案例说明评估规则为何会影响结论。Highlights 则把发现压缩成一句话，明确指出用 `≥ 0.75` 时匹配成功，用 `> 0.75` 时匹配失败。

</details>

<details>
<summary>为什么修改了正文，LaTeX 预览却没有变化？</summary>

`cas/` 和 `elsarticle/` 各有自己的 `paper.tex` 和 `body.tex`。确认编译入口与修改的文件在同一目录，并将对应的 `main-*.tex` 设为主文件。参考文献显示问号时，检查引用键并重新运行 latexmk。

</details>

<details>
<summary>示例数据声明可以直接用于自己的论文吗？</summary>

请按实际研究重写。示例数据声明引用了 Word 主稿的表 1–4 和图 2 的嵌入式工作簿。替换数据或改用 LaTeX 后，请逐项核对图表编号、数据来源与复算方法。

</details>

<details>
<summary>怎样反馈模板问题，同时保护未公开的稿件？</summary>

在 GitHub 上[反馈模板问题](https://github.com/manman-linlin/Elsevier-Paper-Templates/issues)时，请提供模板路径、Word 或 TeX 环境版本、复现步骤和预期效果。尽量用仓库自带的示例复现问题。请勿将真实稿件提交到公共仓库，并在分享截图、日志或附件前移除姓名、邮箱、本机路径及未公开数据。

</details>

## 来源与许可

Word 版式参考及论文出处见 [Word 写作指南](05.Manuscripts/Word模板/README.md)。LaTeX 模板保留了 [上游源码](05.Manuscripts/LaTeX模板/upstream/) 和原始声明，组件版本、来源及许可范围见 [NOTICE](05.Manuscripts/LaTeX模板/NOTICE.md)。本仓库未另设统一许可证。

英文示例由 AI 辅助起草。示例作者、机构、邮箱、履历及投稿声明均为虚构，Mira Chen 的头像由 AI 生成。

## 更新记录

**2026-12-26**　按个人投稿流程整理 8 个文件夹，补充下载与解压说明、版式预览、投稿系统填写示例和提交前检查清单。已使用 pdfLaTeX、BibTeX 和 latexmk 在本地验证全部 5 个 LaTeX 入口。
