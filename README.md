# Elsevier 风格论文写作与投稿模板

本仓库提供 **Word 单栏与双栏模板**、**5 个 LaTeX 编译入口** 和 **7 份可编辑的投稿附件**。英文示例配有中文指南，涵盖主稿排版、图表引用、投稿信和作者资料。

[快速开始](#快速开始) · [投稿材料清单](#投稿材料清单) · [投稿前检查](#投稿前检查) · [常见问题](#常见问题) · [来源与许可](#来源与许可)

| Word 单栏写作版 | Word 双栏展示版 | LaTeX CAS 双栏 |
|:---:|:---:|:---:|
| [![Word 单栏论文首页](05.Manuscripts/Word模板/previews/single-column.png)](05.Manuscripts/Word模板/previews/single-column.pdf) | [![Word 双栏论文首页](05.Manuscripts/Word模板/previews/double-column.png)](05.Manuscripts/Word模板/previews/double-column.pdf) | [![LaTeX CAS 双栏论文首页](05.Manuscripts/LaTeX模板/previews/cas-dc.png)](05.Manuscripts/LaTeX模板/previews/cas-dc.png) |
| [模板](05.Manuscripts/Word模板/单栏Elsevier-template.docx) · [PDF](05.Manuscripts/Word模板/previews/single-column.pdf) | [模板](05.Manuscripts/Word模板/双栏Elsevier_template.docx) · [PDF](05.Manuscripts/Word模板/previews/double-column.pdf) | [源码](05.Manuscripts/LaTeX模板/cas/main-dc.tex) · [指南](05.Manuscripts/LaTeX模板/README.md) |

> 本项目由社区独立维护。投稿前，请查阅目标期刊的 *Guide for Authors*，核对所选文章类型的版式、引用格式、匿名要求和必交附件。

## 快速开始

下载并解压仓库，将选定的模板复制到私人工作目录。已有主稿的作者可直接打开[投稿材料清单](#投稿材料清单)。

### 用 Word 写作

1. **选择版式。** 撰写初稿或邀请合作者审阅时，推荐使用[单栏版](05.Manuscripts/Word模板/单栏Elsevier-template.docx)。需要检查通栏插图、表格宽度和分页效果时，可参考[双栏版](05.Manuscripts/Word模板/双栏Elsevier_template.docx)。
2. **替换正文。** 另存副本，粘贴时选择“仅保留文本”，再套用 `Els-` 系列样式。保留分节符，并单独修改页眉中的作者简称和短标题。
3. **更新图表和引用。** 公式与表格可直接编辑。示例图 2 带有嵌入式数据，可在“图表设计”中选择“编辑数据”。在 Windows 版 Word 正文中按 `Ctrl+A`，再按 `F9` 更新题注和交叉引用。

[Word 写作指南](05.Manuscripts/Word模板/README.md) 包含样式对照、通栏插图、自动编号和版式参考。

### 用 LaTeX 写作

先按期刊要求选择文档类，再复制完整的 [`cas/`](05.Manuscripts/LaTeX模板/cas/) 或 [`elsarticle/`](05.Manuscripts/LaTeX模板/elsarticle/) 目录。同一目录下的主文件共用正文和文献库。

| 文档类 | 版式或引用格式 | 编译入口 |
|---|---|---|
| CAS | 单栏 | [main-sc.tex](05.Manuscripts/LaTeX模板/cas/main-sc.tex) |
| CAS | 双栏 | [main-dc.tex](05.Manuscripts/LaTeX模板/cas/main-dc.tex) |
| elsarticle | 数字编号 | [main-num.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num.tex) |
| elsarticle | 作者与编号 | [main-num-names.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num-names.tex) |
| elsarticle | 作者与年份 | [main-harv.tex](05.Manuscripts/LaTeX模板/elsarticle/main-harv.tex) |

**本地编译**　安装包含 pdfLaTeX、BibTeX 和 latexmk 的 TeX 发行版。在复制出的 `cas/` 目录中运行以下命令，即可生成双栏示例 `main-dc.pdf`。

```sh
latexmk -pdf main-dc.tex
```

在 `paper.tex` 中修改题名、作者和摘要，在 `body.tex` 中撰写正文，用 `references.bib` 管理参考文献。

**Overleaf**　将所选目录内的文件和子目录打包成 ZIP，确保 `main-*.tex` 位于压缩包根目录。上传后选定上表中的主文件，使用 pdfLaTeX 编译。

[LaTeX 中文指南](05.Manuscripts/LaTeX模板/README.md) · [LaTeX guide in English](05.Manuscripts/LaTeX模板/README.en.md)

## 投稿材料清单

8 个目录按查阅顺序编号。点击左栏可浏览目录，点击右栏可打开对应文件。实际提交哪些材料、按什么顺序上传，以目标期刊的投稿系统为准。

| 目录 | 文件与填写要点 |
|---|---|
| [01.Cover Letter](01.Cover%20Letter/) | [投稿信](01.Cover%20Letter/Cover%20Letter.docx)　说明拟投期刊、文章类型、研究问题、主要发现及其对读者的意义。 |
| [02.封面页](02.封面页/) | [封面页](02.封面页/封面页.docx)　按署名顺序列出作者，用上标对应单位，用星号标明通信作者。 |
| [03.abstract](03.abstract/) | [独立摘要](03.abstract/abstract.docx)　从定稿复制题名和摘要，核对投稿系统中的字数限制。 |
| [04.Highlights](04.Highlights/) | [研究亮点](04.Highlights/Highlights.docx)　参考 5 条英文示例，按期刊要求调整条数和字符数。 |
| [05.Manuscripts](05.Manuscripts/) | [Word](05.Manuscripts/Word模板/) 或 [LaTeX](05.Manuscripts/LaTeX模板/)　选择一套主稿，按审稿方式准备署名版或匿名版。 |
| [06.Data availability](06.Data%20availability/) | [数据声明](06.Data%20availability/Data%20availability.docx)　说明数据来源、版本、获取方式与限制，按实际情况提供 DOI、网址或申请流程。 |
| [07.作者邮箱](07.作者邮箱/) | [邮箱清单](07.作者邮箱/作者邮箱.docx)　按封面页顺序填写。右键选择“编辑超链接”，同时修改显示文字和邮件地址。 |
| [08.Author biography and photo](08.Author%20biography%20and%20photo/) | [英文简介](08.Author%20biography%20and%20photo/MiraChen.docx) 与 [示例头像](08.Author%20biography%20and%20photo/MiraChen.png)　同一作者的简介与照片按姓名配对，仅扩展名不同。 |

## 投稿前检查

**各文件独立保存，修改一处不会同步到其他文件。** Word 主稿与投稿信共用示例题名，LaTeX 示例的题名和作者人数均有不同。封面页和邮箱清单使用虚构姓名，主稿使用占位署名。

- [ ] 以定稿为准，逐项核对题名、摘要、署名顺序、单位及通信邮箱，确保附件与投稿系统中的信息一致。
- [ ] 搜索 `First Author`、`Mira Chen`、`Example University` 和 `example.org`，检查页眉、邮件链接、文档属性与图片。用经本人授权的照片替换示例头像。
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

提交 Issue 时，请提供模板路径、Word 或 TeX 环境版本、复现步骤和预期效果。尽量用仓库自带的示例复现问题。请勿将真实稿件提交到公共仓库，并在分享截图、日志或附件前移除姓名、邮箱、本机路径及未公开数据。

</details>

## 来源与许可

Word 版式参考及论文出处见 [Word 写作指南](05.Manuscripts/Word模板/README.md)。LaTeX 模板保留了 [上游源码](05.Manuscripts/LaTeX模板/upstream/) 和原始声明，组件版本、来源及许可范围见 [NOTICE](05.Manuscripts/LaTeX模板/NOTICE.md)。本仓库未另设统一许可证。

英文示例由 AI 辅助起草。示例作者、机构、邮箱、履历及投稿声明均为虚构，Mira Chen 的头像由 AI 生成。

## 更新记录

**2026-12-26**　将主稿和附件整理为 8 个编号目录，补充版式预览、投稿材料索引与检查清单。已使用 pdfLaTeX、BibTeX 和 latexmk 在本地验证全部 5 个 LaTeX 入口。
