# Elsevier LaTeX 论文模板

简体中文 · [English](README.en.md)

本目录提供 **CAS 单栏、双栏** 和 **elsarticle 三种引用格式**，共 5 个编译入口。同一目录下的主文件共用题名、正文和参考文献。

| [CAS 单栏](cas/main-sc.tex) | [CAS 双栏](cas/main-dc.tex) | [elsarticle 预印本](elsarticle/main-num.tex) |
|:---:|:---:|:---:|
| [![CAS 单栏首页](previews/cas-sc.png)](previews/cas-sc.png) | [![CAS 双栏首页](previews/cas-dc.png)](previews/cas-dc.png) | [![elsarticle 数字引用版首页](previews/elsarticle-num.png)](previews/elsarticle-num.png) |

点击图片可查看首页。示例论文 *When two pixels change a detection match* 与 Word 版共用题名、署名、摘要和主要算例。LaTeX 正文为精简版，配有 1 幅矢量图和 2 张表，图表编号以当前稿件为准。

## 选择主文件

先看目标期刊要求的文档类。CAS 的两个入口切换栏数，elsarticle 的三个入口切换文献引用格式。

| 用途 | 编译入口 | 示例引用 |
|---|---|---|
| CAS 单栏 | [cas/main-sc.tex](cas/main-sc.tex) | `[1]` |
| CAS 双栏 | [cas/main-dc.tex](cas/main-dc.tex) | `[1]` |
| elsarticle 数字编号 | [elsarticle/main-num.tex](elsarticle/main-num.tex) | `[1]` |
| elsarticle 作者加编号 | [elsarticle/main-num-names.tex](elsarticle/main-num-names.tex) | `Everingham et al. [1]` |
| elsarticle 作者年份 | [elsarticle/main-harv.tex](elsarticle/main-harv.tex) | `Everingham et al. (2010)` |

本仓库是社区整理版。示例使用英文正文和中文源码注释。投稿前请核对目标期刊的版式、匿名和附件要求。

## 快速开始

**本地编译**　安装带有 pdfLaTeX、BibTeX 和 latexmk 的 TeX 发行版。复制整个 [cas](cas/) 或 [elsarticle](elsarticle/) 目录作为论文工程，保留其中的文档类、样式和图片。在本指南所在的目录（`05.Manuscripts/LaTeX模板`）打开终端，运行以下任一组命令。

```sh
cd cas
latexmk -pdf main-dc.tex
```

```sh
cd elsarticle
latexmk -pdf main-num.tex
```

把文件名换成表中的其他入口即可。PDF 生成在主文件所在目录。若已进入复制出的工程目录，直接执行第二行。

**Overleaf**　将所选目录的**内容**打包成 ZIP，使 `main-*.tex` 位于压缩包根目录。上传项目后选择表中的主文件，编译器选 pdfLaTeX。无需上传 `upstream/` 和 `previews/`。

<details>
<summary>没有 latexmk 时，如何手动编译？</summary>

在 `cas/` 下以双栏为例。BibTeX 使用主文件名，不带扩展名。

```sh
pdflatex main-dc.tex
bibtex main-dc
pdflatex main-dc.tex
pdflatex main-dc.tex
```

如果日志仍提示标签发生变化，再运行一次 pdfLaTeX。其他入口按相同顺序替换文件名。

</details>

## 署名与匿名送审

默认编译生成署名稿。需要双匿名审稿时，在选定的 `main-*.tex` 的 `\documentclass` 方括号内添加 `doubleblind`，保留其他选项。例如，CAS 双栏可使用 `\documentclass[a4paper,fleqn,doubleblind]{cas-dc}`，elsarticle 数字引用版可使用 `\documentclass[preprint,12pt,doubleblind]{elsarticle}`。

1. **生成匿名 PDF。** 在独立副本中修改选项后重新编译。模板跳过 `paper.tex` 中的作者、单位、通信邮箱及作者贡献等信息，清空 PDF 作者属性。若作者信息仍保留在源码中，移除 `doubleblind` 后重新编译可恢复署名。
2. **核对送审文件。** 检查 PDF 首页、页眉页脚、文档属性和链接。正文、致谢、基金、图表和补充材料中的身份信息仍需按期刊要求逐项处理。
3. **提交匿名源码。** 编译选项不会删除源文件中的信息。若需上传匿名源码，请在送审副本中删除 `paper.tex` 内 `% BEGIN AUTHOR` 与 `% END AUTHOR` 之间的全部内容，保留条件语句并重新编译。检查文件名、注释及压缩包内容，避免包含署名稿、旧编译产物或无关文件。

## 开始写作

| 要改的内容 | 文件 | 操作 |
|---|---|---|
| 标题、作者、单位、摘要、关键词 | `paper.tex` | 替换示例信息。CAS 还需修改短标题和短作者名 |
| 章节、公式、图表、标签 | `body.tex` | 可以整体替换。长文可按章节拆成多个 `\input{...}` |
| 参考文献 | `references.bib` | 添加 BibTeX 条目，在正文用 `\citep{key}` 或 `\citet{key}` 引用 |
| 插图 | `figures/` | 放入 PDF、PNG 或 JPG，按正文注释将示例图换成 `\includegraphics` |
| 文档类选项、宏包、引用格式 | `main-*.tex` | 编译选定的主文件。不要单独编译 `paper.tex` 或 `body.tex` |

- **CAS** 默认使用数字引用。改用作者年份制时，将所选入口中 `natbib` 的 `numbers` 改为 `authoryear`。双栏下的通栏图表可用 `figure*` 和 `table*`。
- **elsarticle** 默认使用 `preprint,12pt`。需要双倍行距时，可在文档类选项中加入 `review`。示例中的 `\examplecite` 用于展示不同入口的引用效果，可随正文一起替换。
- **可选前置页** 的图形摘要与 Highlights 在 `paper.tex` 中默认注释。按需启用整段，并替换示例文字或图片。

## 常见问题

**编译时找不到文件**　请先检查工作目录。主文件应与 `paper.tex`、`body.tex` 和 `references.bib` 同级。CAS 还需保留 `layout.tex`、`stfloats.sty` 和 `thumbnails/`。其余缺失的通用宏包可通过 TeX 发行版的包管理器安装。

**参考文献显示问号**　请检查引用键与 `references.bib` 是否一致，并对当前主文件运行完整的 BibTeX 编译流程。切换入口后要重新编译。

**没有预期的版式**　请确认选中的是表里的主文件。`cas/` 和 `elsarticle/` 是两个独立工程，修改其中一个不会同步到另一个。

## 文档与来源

原始发行文件保存在 [upstream](upstream/) 中，供查阅完整示例和高级选项。写作入口使用独立的示例正文和图表，无需 `example-image-a`。仓库保留上游版权声明，组件版本和来源见 [NOTICE.md](NOTICE.md)。

[CAS 使用手册](upstream/els-cas-templates/doc/elsdoc-cas.pdf) · [elsarticle 使用手册](upstream/elsarticle/doc/elsdoc.pdf) · [示例文献记录](https://www.robots.ox.ac.uk/~vgg/projects/pascal/VOC/pubs/everingham10.html)
