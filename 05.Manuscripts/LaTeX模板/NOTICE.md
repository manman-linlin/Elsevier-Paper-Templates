# 来源与许可 / Sources and notices

本仓库由社区整理，与出版商独立维护。各上游组件保留原版权和许可声明。版本号指本仓库收录的文件。再分发时请一并保留对应源码、清单及声明。

This collection is maintained independently of the publisher. The versions below identify the bundled files. Upstream components retain their original copyright and license notices. Keep the corresponding sources, manifests and notices with any redistribution.

| Component | Files and provenance | Notices |
|---|---|---|
| [Elsevier CAS 2.4](https://ctan.org/pkg/els-cas-templates) · 2024-05-04 | [Upstream bundle](upstream/els-cas-templates/). The CAS classes, common style, bibliography style and thumbnails in [cas](cas/) are unchanged copies. | Elsevier Ltd. See the [manifest](upstream/els-cas-templates/manifest.txt), [README](upstream/els-cas-templates/README) and individual file headers. |
| [elsarticle 3.5](https://ctan.org/pkg/elsarticle) · 2026-01-09 | [Upstream bundle](upstream/elsarticle/). The bibliography styles are unchanged. The local [class](elsarticle/elsarticle.cls) was generated from [elsarticle.dtx](upstream/elsarticle/elsarticle.dtx) using [elsarticle.ins](upstream/elsarticle/elsarticle.ins). | Elsevier Ltd. See the [manifest](upstream/elsarticle/manifest.txt), [README](upstream/elsarticle/README) and individual file headers. |
| [stfloats 3.4](https://ctan.org/pkg/sttools) · 2025-06-18 | [Source and installer](upstream/stfloats/) from the stfloats component of sttools. The generated [stfloats.sty](cas/stfloats.sty) matches the TeX Live distribution file. | Sigitas Tolušis, VTeX UAB. See the [source header](upstream/stfloats/stfloats.dtx). |

上游文件所用的 [LaTeX Project Public License](https://www.latex-project.org/lppl/) 版本及适用范围以各文件中的声明为准。这里未给整个仓库另设统一许可证。

The [LaTeX Project Public License](https://www.latex-project.org/lppl/) versions and terms are specified in the respective upstream files. This collection does not impose a new repository-wide license.

## 整理内容 / Local additions

写作目录新增五个主文件、首页和正文示例、BibTeX 示例、可编辑的几何示意图及使用文档。CAS 的 [layout.tex](cas/layout.tex) 在文档层处理空 ORCID 脚注、关键词框宽度和 PDF 作者信息编码。预览图由写作入口编译生成。示例中的作者、单位和邮箱均为占位信息。两套模板的 `paper.tex` 在 `doubleblind` 模式下跳过作者信息，避免向 PDF 属性写入署名。

The five entry points, example manuscript, editable diagram, documentation and rendered previews were prepared for this collection. The CAS [layout file](cas/layout.tex) handles empty ORCID footnotes, keyword placement and PDF author encoding at document level. Author names, affiliations and email addresses in the starter manuscripts are placeholders. Both `paper.tex` files skip author details in `doubleblind` mode to keep names out of PDF metadata.

The sample BibTeX entry follows the [Oxford Visual Geometry Group publication record](https://www.robots.ox.ac.uk/~vgg/projects/pascal/VOC/pubs/everingham10.html). The numerical example follows directly from the displayed equations.
