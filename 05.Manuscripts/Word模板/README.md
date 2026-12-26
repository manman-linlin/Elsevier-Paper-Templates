# Elsevier 风格 Word 论文模板

[单栏写作版](单栏Elsevier-template.docx) · [双栏展示版](双栏Elsevier_template.docx) · [Highlights 模板](../../04.Highlights/Highlights.docx)

| 单栏写作版 | 双栏展示版 |
|:---:|:---:|
| [![单栏首页](previews/single-column.png)](previews/single-column.pdf) | [![双栏首页](previews/double-column.png)](previews/double-column.pdf) |

两份 Word 使用同一篇英文示例 *When two pixels change a detection match*。从一个简单问题入手，当预测框平移两个像素，目标有多宽才能通过 0.75 的交并比阈值？文中给出了坐标约定、公式推导、算例、算法步骤和可复核的边界条件。所有数值来自几何计算，不代表模型性能。

模板沿用 `Els-` 系列样式。示例作者为 Mira Chen、Theo Bell 和 Elena Ruiz，通信作者为 Elena Ruiz。姓名、单位、邮箱及贡献分工均为虚构信息。

## 先选版本

| 用途 | 版面 | PDF 预览 |
| --- | --- | --- |
| 英文初稿、导师审阅、按刊物要求准备 Word 稿 | 正文单栏，192 × 262 mm，正文 11 磅 | [单栏全稿，8 页](previews/single-column.pdf) |
| 内部交流、检查双栏图表宽度和通栏插图效果 | 正文双栏，210 × 280 mm，正文 9.5 磅 | [双栏全稿，4 页](previews/double-column.pdf) |
| 单独提交研究亮点时参考 | 5 条可编辑的英文示例 | [Highlights](../../04.Highlights/Highlights.docx) |

[Computer Vision and Image Understanding 的作者指南](https://www.sciencedirect.com/journal/computer-vision-and-image-understanding/publish/guide-for-authors#writing-and-formatting)和 [Image and Vision Computing 的作者指南](https://www.sciencedirect.com/journal/image-and-vision-computing/publish/guide-for-authors#writing-and-formatting)都要求 Word 稿件使用单栏。双栏版用于展示。选定期刊后请另行核对页型、行距、匿名方式、引文体例和附件要求。示例使用数字顺序引用，未针对某一本期刊定制。

## 替换一篇论文

1. **另存副本。** 首页从论文标题开始。先修改题目、作者姓名及上标、单位地址、通信邮箱、关键词和摘要。双击页眉，替换左侧的作者简称 `M. Chen et al.` 和右侧的短标题。同步修改文末 CRediT 贡献声明中的姓名。
2. **保留样式和节。** 以“仅保留文本”粘贴自己的段落，在“开始 → 样式”中套用下表的样式。一级、二级和三级标题有自动编号，正文前不要再输入一遍章节号。
3. **替换图表和公式。** 图 1 和图 3 是内嵌示意图，右键“更改图片”可保留原来的位置。高清原图见 [figures](figures/)。图 2 是带 Excel 数据的原生图表，选中后用“图表设计 → 编辑数据”。所有表格都可直接修改，单击公式可以编辑分式和变量。
4. **更新编号。** 图、表、公式、算法和文献序号使用 Word 的 SEQ 域，正文用 REF 域指向书签。新增对象时请通过“引用 → 插入题注”和“交叉引用”建立新编号与引用。现有序列名为 `Figure`、`Table`、`Equation`、`Algorithm` 和 `ArticleRef`。样式只控制外观。复制已有段落后，请给新对象设置独立的书签。
5. **更新引用并检查。** 在 Windows 版 Word 正文中按 Ctrl+A、F9，若存在前向引用再更新一次。检查有无找不到引用源的提示。若改用 Zotero 或 EndNote，请一并替换示例正文引用及文末列表。
6. **核实声明。** 逐项核对 CRediT、经费、利益冲突、数据可用性、生成式 AI 使用情况和致谢。方括号中的英文是填写提示，提交前应按真实情况改写或移除。
7. **复查导出的 PDF。** 在 Microsoft Word 中检查题注与对象是否同页、长公式是否越过栏宽、DOI 和页码是否正常。字体替换或改用其他编辑器可能改变分页。

## 匿名送审

1. 保留完整署名稿，另存一份匿名副本。按期刊要求移除副本中的署名、单位、通信邮箱和页眉作者简称，并检查 CRediT 贡献声明、经费、致谢、图表及嵌入的工作簿。
2. 在 Windows 版 Word 中选择“文件 → 信息 → 检查问题 → 检查文档”。核对批注、修订记录和文档属性，按需要清除身份信息。另存文件后重新检查标题、作者和备注，避免编辑软件自动写入账户信息。
3. 导出 PDF 后，检查每页页眉和 PDF 的“属性 → 作者”，并搜索作者姓名、单位和邮箱。上传前检查文件名及补充材料。

## 样式对照

| Word 样式 | 适用位置 |
| --- | --- |
| `Els-Title`、`Els-Author`、`Els-Affiliation` | 题名、作者行、单位 |
| `Els-Abstract-text`、`Els-keywords` | 摘要正文和关键词 |
| `Els-1storder-head`、`Els-2ndorder-head`、`Els-3rdorder-head` | 自动编号的三级章节标题 |
| `Els-body-text` | 各级标题后的第一段及后续正文。每段首行缩进 12 磅（约 4.23 毫米） |
| `Els-NoIndent` | 需要顶格的续句，例如公式后接着说明同一句中的符号 |
| `Els-equation` | 公式所在段落，设置居中和右对齐制表位 |
| `Els-illustration`、`Els-figure-caption` | 插图与图下注释 |
| `Els-table-caption`、`Els-table-text` | 表题和表内文字 |
| `Els-appendixhead`、`Els-reference-head`、`Els-reference` | 附录标题、无编号标题、参考文献条目 |

在一级、二级、三级标题或附录标题后按 Enter，Word 会自动切换到 `Els-body-text`。正文换行、跨栏或跨页时由 Word 自然续排，无需手动输入空格或制表符。摘要保持顶格，参考文献采用悬挂缩进。

## 可以直接尝试的例子

- **改变阈值。** 打开图 2 的嵌入数据，H2 至 H4 为三条曲线的位移，H5 为水平参考线。把 H5 从 0.75 改为 0.90，并将 E1 的图例改为 `IoU = 0.90`。位移为 2 时，框宽至少需要 38 像素才达标，超过当前图表的横轴范围。正文和表格需同步修改。
- **使用通栏图。** 双栏版第 3 页图 3 前后各有一个连续分节符。插图所在节为单栏，随后恢复双栏。打开“开始 → 显示/隐藏编辑标记”可查看分节位置。替换插图时保留两个分节符。
- **验证边界。** 表 1 展示等号是否计入匹配，表 3 区分坐标取整和结果显示取整。表 4 展示相同 IoU 如何对应不同的误差。附录给出相同框、交换顺序、边界接触三个测试。
- **准备 Highlights。** 独立文件给出 5 条英文示例，按目标期刊要求增删。两本上述期刊的指南要求 3 至 5 条，每条最多 85 个字符，含空格。请用真实贡献替换并根据目标期刊指南核对。

## 版式参考

- [Xu 等，Heliyon 10 (2024) e29501](https://doi.org/10.1016/j.heliyon.2024.e29501) 提供单栏正文与首页信息层级的参考。
- [Velastegui 等，Computer Vision and Image Understanding 248 (2024) 104102](https://doi.org/10.1016/j.cviu.2024.104102) 提供双栏正文、通栏对象、题注和页眉的参考。

这两篇论文的引言首段和后续正文均有约 12 磅的首行缩进。两份模板沿用这一排法。具体投稿格式以目标期刊的作者指南为准。模板没有沿用出版商标志、期刊卷期、收稿日期或文章 DOI。文末七条文献包含各自的 DOI 链接。示例正文由 AI 辅助起草，几何图和曲线由坐标与计算结果绘制。
