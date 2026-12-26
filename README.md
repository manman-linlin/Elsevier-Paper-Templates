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

我把之前给 Elsevier 旗下期刊投稿时用过的材料整理成了这套模板，分享给有需要的同学和老师。这 8 个文件夹沿用了我当时的分类，里面的论文内容和作者资料都换成了示例。

有些材料看起来有点重复，比如主稿里已经有摘要了，我还在 `03.abstract` 里单独存了一份。这样碰到需要在网页上填写摘要的地方，就可以直接复制。几位作者的邮箱也提前按署名顺序放在一起，填表时就不用来回翻邮件了。

**这些材料不一定都要交。** 如果论文已经写好，只差一封投稿信，直接用 `01.Cover Letter` 里的 Word 文档就行。

> 这是我个人整理的非官方模板。投稿前，建议先看一下目标期刊的 **Guide for Authors（作者指南）**，确认稿件格式、是否需要匿名，以及要交哪些附件。

**[下载整套模板（ZIP 压缩包）](https://github.com/manman-linlin/Elsevier-Paper-Templates/archive/refs/heads/main.zip)**　不用注册 GitHub 账号，也不用安装 Git。

[下载与解压](#下载与解压) · [快速开始](#快速开始) · [投稿材料清单](#投稿材料清单) · [投稿示例](#投稿示例) · [用 LaTeX 写作](#用-latex-写作) · [投稿前检查](#投稿前检查) · [常见问题](#常见问题) · [来源与许可](#来源与许可)

## 下载与解压

如果是第一次用 GitHub，直接点上面的“下载整套模板”就可以了。也可以回到[仓库首页](https://github.com/manman-linlin/Elsevier-Paper-Templates)，点文件列表右上方绿色的 **Code** 按钮，再选 **Download ZIP**。

在电脑的“下载”文件夹里找到 `Elsevier-Paper-Templates-main.zip`，先解压再打开。

- **Windows** 用户右键单击压缩包，选择“全部解压缩”或“全部提取”。
- **Mac** 用户双击压缩包就能解压。

解压后就能看到编号从 `01` 到 `08` 的文件夹。想看排版效果，打开 `.pdf` 就好。想用 Word 编辑，打开 `.docx`。`README.md` 就是你正在看的这份说明。

建议把要用的文件复制到自己的论文文件夹里再改，留一份干净的模板，下次还能用。

**只想下载一份文件？** 以[投稿信](01.Cover%20Letter/Cover%20Letter.docx)为例，点开链接，再点文件页面右上角的向下箭头（**Download raw file**）或 **Download**。网页上看不到文档内容也没关系，下载后用 Word 打开就行。找不到按钮时，可以对照 [GitHub 的下载图解](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-files-from-github)看一下。

## 快速开始

- **论文已经写好了？** 只要格式符合期刊要求，就不用重新排版。对照[投稿材料清单](#投稿材料清单)，看看还缺哪几份附件。
- **准备用 Word 写？** 打开 `05.Manuscripts` 里的 `Word模板` 文件夹，可以先从[单栏版](#用-word-写作)写起。
- **习惯用 LaTeX 或 Overleaf？** 模板在 `05.Manuscripts` 里的 `LaTeX模板` 文件夹。往下看[怎么选主文件](#用-latex-写作)。

可以先点开下面的图片看看排版效果。两个 Word 版本都附了完整的 PDF。

| Word 单栏写作版 | Word 双栏展示版 | LaTeX CAS 双栏 |
|:---:|:---:|:---:|
| [![Word 单栏论文首页](05.Manuscripts/Word模板/previews/single-column.png)](05.Manuscripts/Word模板/previews/single-column.pdf) | [![Word 双栏论文首页](05.Manuscripts/Word模板/previews/double-column.png)](05.Manuscripts/Word模板/previews/double-column.pdf) | [![LaTeX CAS 双栏论文首页](05.Manuscripts/LaTeX模板/previews/cas-dc.png)](05.Manuscripts/LaTeX模板/previews/cas-dc.png) |
| [模板](05.Manuscripts/Word模板/单栏Elsevier-template.docx) · [PDF](05.Manuscripts/Word模板/previews/single-column.pdf) | [模板](05.Manuscripts/Word模板/双栏Elsevier_template.docx) · [PDF](05.Manuscripts/Word模板/previews/double-column.pdf) | [源码](05.Manuscripts/LaTeX模板/cas/main-dc.tex) · [指南](05.Manuscripts/LaTeX模板/README.md) |

### 用 Word 写作

写初稿时，我建议先用[单栏版](05.Manuscripts/Word模板/单栏Elsevier-template.docx)，给导师或合作者看也方便。如果想知道图片缩到一栏宽以后，图里的字还能不能看清，可以试试[双栏版](05.Manuscripts/Word模板/双栏Elsevier_template.docx)。

1. 打开 `单栏Elsevier-template.docx`，点“文件 → 另存为”，给自己的稿件起个名字，比如 `Manuscript.docx`。
2. 从首页开始，把标题、作者、单位、邮箱、摘要和关键词换成自己的。页眉里也有作者简称和短标题，双击页眉就能改。
3. 把已有的正文粘贴进来时，选“仅保留文本”，再到“开始 → 样式”里选 `Els-body-text`。尽量保留原来的分节符，删掉它可能会改变栏数和分页。
4. 换图片时，右键单击图片，选“更改图片”。图 2 可以直接改数据，点一下图表，再选“图表设计 → 编辑数据”。
5. 如果用的是 Windows 版 Word，在正文里按 `Ctrl+A`，再按 `F9` 更新题注和交叉引用。最后导出一份 PDF，看看表格有没有超出页边距，图和图注有没有分到两页。

如果要加公式、插入跨两栏的图片，或者让图表自动编号，可以翻一下 [Word 写作指南](05.Manuscripts/Word模板/README.md)。

## 投稿材料清单

我把投稿页面上常见的英文名称和对应的模板放在了一起。比如，系统提示上传 **Title Page**，就去 `02.封面页` 找。点左栏可以打开文件夹，点右栏可以直接看对应的模板。

| 投稿系统里看到的名称 | 对应的材料和写法 |
|---|---|
| [01 · Cover Letter](01.Cover%20Letter/) | [投稿信](01.Cover%20Letter/Cover%20Letter.docx)　先写清楚投哪本期刊、论文题目和文章类型。再用一小段话告诉编辑，你研究了什么、发现了什么，以及这本期刊的读者为什么会关心。信末的声明也要按实际情况改。 |
| [02 · Title Page](02.封面页/) | [封面页](02.封面页/封面页.docx)　把所有作者按署名顺序列出来。检查姓名右上角的序号是否对应正确的单位，再核对通信作者的星号和邮箱。 |
| [03 · Abstract](03.abstract/) | [独立摘要](03.abstract/abstract.docx)　直接从定稿里复制一份，再看看字数有没有超限。如果网页上有单独的摘要框，只粘贴摘要正文就好，标题和关键词填在各自的栏目里。 |
| [04 · Highlights](04.Highlights/) | [研究亮点](04.Highlights/Highlights.docx)　每条写一个具体发现。这里放了 5 条英文示例，实际写几条、每条最多多少个字符、空格算不算，都要看期刊的要求。 |
| [05 · Manuscript](05.Manuscripts/) | [Word](05.Manuscripts/Word模板/) 或 [LaTeX](05.Manuscripts/LaTeX模板/)　两种格式选一种就好。看到 Blinded Manuscript 或 Manuscript without Author Details，就要另外准备一份隐去作者信息的稿件。 |
| [06 · Data Availability Statement](06.Data%20availability/) | [数据声明](06.Data%20availability/Data%20availability.docx)　告诉读者去哪里找数据。公开数据可以给出版本和链接，访问受限的数据要说明限制和申请条件。根据期刊要求，写进正文、填到网页里或单独上传。 |
| [07 · Author Details](07.作者邮箱/) | [邮箱清单](07.作者邮箱/作者邮箱.docx)　按封面页上的署名顺序列好邮箱，方便填表时核对。改邮箱时记得右键选“编辑超链接”，把显示的文字和链接里的邮件地址一起改掉。 |
| [08 · Author Biography / Photo](08.Author%20biography%20and%20photo/) | [英文简介](08.Author%20biography%20and%20photo/MiraChen.docx) 和 [示例头像](08.Author%20biography%20and%20photo/MiraChen.png)　期刊有要求再准备。同一位作者的简介和照片可以用相同的文件名，比如 `MiraChen.docx` 和 `MiraChen.png`，方便一一对应。 |

## 投稿示例

假设你用 Word 写好了论文，准备投一本采用双匿名审稿的期刊。投稿页面上列了下面 5 项，其中只有前 3 项标着 **Upload**，需要上传文件。剩下两项直接在网页上填就好。

| 页面提示 | 具体怎么做 |
|---|---|
| Upload → Title Page | 用 `02` 里的封面页写好完整的作者信息，保存为 `Title Page.docx`。 |
| Upload → Blinded Manuscript | 把 `05` 里的定稿另存为 `Blinded Manuscript.docx`，只在副本里去掉姓名、单位等身份信息。别漏了页眉、致谢、批注和文档属性。 |
| Upload → Highlights | 把 `04` 里的示例换成自己的研究亮点，对照正文再核实一遍，保存为 `Highlights.docx`。 |
| Enter Abstract | 从 `03` 复制摘要，粘贴到网页上。保存后看一眼，特殊符号和换行有没有变。 |
| Add Authors | 打开 `02` 的封面页和 `07` 的邮箱清单，按署名顺序添加作者，填好单位和邮箱，再选出通信作者。 |

在这个例子里，封面页上要写全作者信息，匿名主稿里则要去掉这些信息。如果系统能预览审稿人收到的 PDF，提交前最好打开确认一下。

> 整套 ZIP 留在自己电脑上就好。正式投稿请到期刊的投稿系统里操作。这个 GitHub 仓库是公开的，请不要把未发表的论文、作者邮箱或个人照片传到这里。

## 用 LaTeX 写作

先看看期刊要求用哪套模板，再把 [`cas/`](05.Manuscripts/LaTeX模板/cas/) 或 [`elsarticle/`](05.Manuscripts/LaTeX模板/elsarticle/) 整个文件夹复制出来。只下载一个 `.tex` 文件的话，编译时可能找不到样式、图片或参考文献。

同一个文件夹里的几个主文件共用一份正文。比如想把 CAS 单栏换成双栏，换个主文件编译就行，不用把正文再复制一遍。

| 文档类 | 版式或引用格式 | 编译入口 |
|---|---|---|
| CAS | 单栏 | [main-sc.tex](05.Manuscripts/LaTeX模板/cas/main-sc.tex) |
| CAS | 双栏 | [main-dc.tex](05.Manuscripts/LaTeX模板/cas/main-dc.tex) |
| elsarticle | 数字编号 | [main-num.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num.tex) |
| elsarticle | 作者与编号 | [main-num-names.tex](05.Manuscripts/LaTeX模板/elsarticle/main-num-names.tex) |
| elsarticle | 作者与年份 | [main-harv.tex](05.Manuscripts/LaTeX模板/elsarticle/main-harv.tex) |

用 **Overleaf** 时，打开选好的 `cas` 或 `elsarticle` 文件夹，把里面的文件和子文件夹一起压缩成 ZIP。打开这个压缩包，应该能直接看到上表中的主文件。上传到 Overleaf 后，选好主文件，编译器用 pdfLaTeX。

如果想**在自己的电脑上编译**，先装好包含 pdfLaTeX、BibTeX 和 latexmk 的 TeX 发行版。以 CAS 双栏为例，在 `cas` 文件夹里打开终端，运行下面这条命令，就能得到 `main-dc.pdf`。

```sh
latexmk -pdf main-dc.tex
```

开始写自己的论文时，在 `paper.tex` 里改标题、作者和摘要，在 `body.tex` 里写正文，参考文献放在 `references.bib` 里。

[LaTeX 中文指南](05.Manuscripts/LaTeX模板/README.md) · [LaTeX guide in English](05.Manuscripts/LaTeX模板/README.en.md)

## 投稿前检查

临投稿前，论文标题可能还会改几个字。**改了主稿，其他文件不会跟着变。** 别忘了看一眼投稿信、封面页和网页里填的标题。Word 和 LaTeX 示例的标题和作者人数也有差别，核对时以自己的定稿为准。

- [ ] 主稿、附件和投稿系统里的标题、摘要、作者顺序、单位和通信邮箱都对得上。
- [ ] 示例里的期刊名、作者、单位和邮箱都已替换，页眉、邮件链接、文档属性和图表里的数据也检查过了。
- [ ] 全体作者都同意投稿。如果需要提交作者照片，也已征得本人同意。
- [ ] 作者贡献、投稿状态、基金、致谢、利益冲突、数据声明和期刊要求的 AI 使用声明都符合实际情况。
- [ ] 如果需要匿名送审，已检查正文、文件名、批注、修订记录和补充材料，避免透露作者身份。
- [ ] 图表编号和文献引用已更新。逐页看过最终的 PDF，图注、公式、跨栏图表和分页都正常。

担心漏掉示例内容，可以用 Word 的“查找”搜一下 `Example Journal of Computer Vision`、`When two pixels`、`First Author`、`Mira Chen`、`Theo Bell`、`Elena Ruiz`、`Example University` 和 `example.org`。

## 常见问题

<details>
<summary>同一个结果，写在投稿信和 Highlights 里有什么区别？</summary>

投稿信里，可以多说一句这个结果为什么值得关注。写 Highlights 时，直接说你发现了什么就好。

拿 Word 示例的表 1 来说，一个宽 14 像素的检测框水平移动 2 像素后，交并比（IoU）正好是 0.75。投稿信里可以提醒编辑，评估规则里一个很小的差别就可能改变判断。写 Highlights 时，可以直接写成“同一个检测框，用 `IoU ≥ 0.75` 判定时匹配成功，换成 `IoU > 0.75` 就匹配失败”。

</details>

<details>
<summary>改了 LaTeX 正文，为什么预览还是原来的内容？</summary>

先看看改的是哪个文件夹。`cas/` 和 `elsarticle/` 里各有一份 `paper.tex` 和 `body.tex`。比如你改了 `cas/body.tex`，就要选 `cas/` 里的 `main-sc.tex` 或 `main-dc.tex` 来编译。参考文献显示问号时，可以先检查引用键，再运行一次 latexmk。

</details>

<details>
<summary>数据声明可以直接照用吗？</summary>

建议按你自己的数据来源和获取方式重新写。示例里提到的表 1–4，以及图 2 里嵌入的工作簿，都是 Word 示例论文里的内容。换成自己的图表后，记得检查声明里提到的编号和计算方法还能不能对上。

</details>

<details>
<summary>模板用起来有问题，怎么反馈？</summary>

欢迎在 GitHub 上[留言反馈](https://github.com/manman-linlin/Elsevier-Paper-Templates/issues)。说一下你用的是哪份模板、哪个版本的 Word 或 TeX、在哪一步遇到了问题，以及原本想要什么效果。尽量用模板自带的示例来说明。发截图或日志前，记得遮住姓名、邮箱、电脑上的文件路径和未公开的数据。

</details>

## 来源与许可

想了解 Word 版式参考了哪些论文，可以看 [Word 写作指南](05.Manuscripts/Word模板/README.md)。LaTeX 部分保留了[上游源码](05.Manuscripts/LaTeX模板/upstream/)和原始声明，各组件的版本、来源及许可范围列在 [NOTICE](05.Manuscripts/LaTeX模板/NOTICE.md) 里。本仓库未另设统一许可证。

英文示例由 AI 辅助起草。示例中的作者、机构、邮箱、履历和投稿声明都是虚构的，Mira Chen 的头像由 AI 生成。

## 更新记录

**2026-12-26**　整理了投稿时用到的 8 个文件夹，补充了下载步骤、版式预览、投稿示例和检查清单。5 个 LaTeX 主文件都已用 pdfLaTeX、BibTeX 和 latexmk 在本地编译通过。
