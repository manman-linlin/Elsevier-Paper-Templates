# Elsevier LaTeX templates

[简体中文](README.md) · English

Choose a single- or double-column CAS layout, or one of three citation styles for an elsarticle preprint. The entry points within each folder share the same front matter, body and bibliography. Switch the file you compile to change the output.

| [CAS single column](cas/main-sc.tex) | [CAS double column](cas/main-dc.tex) | [elsarticle preprint](elsarticle/main-num.tex) |
|:---:|:---:|:---:|
| [![Single-column first page](previews/cas-sc.png)](previews/cas-sc.png) | [![Double-column first page](previews/cas-dc.png)](previews/cas-dc.png) | [![Numeric preprint first page](previews/elsarticle-num.png)](previews/elsarticle-num.png) |

Click any page to enlarge it. The sample manuscript uses a worked geometry example to demonstrate equations, a vector figure, a table and cross-references. The paper is in English and the source comments are in Chinese.

## Pick an entry point

| Format | Main file | Example citation |
|---|---|---|
| CAS, single column | [cas/main-sc.tex](cas/main-sc.tex) | `[1]` |
| CAS, double column | [cas/main-dc.tex](cas/main-dc.tex) | `[1]` |
| elsarticle, numbered | [elsarticle/main-num.tex](elsarticle/main-num.tex) | `[1]` |
| elsarticle, author with number | [elsarticle/main-num-names.tex](elsarticle/main-num-names.tex) | `Everingham et al. [1]` |
| elsarticle, author and year | [elsarticle/main-harv.tex](elsarticle/main-harv.tex) | `Everingham et al. (2010)` |

This is a community collection. Check the target journal's instructions for the required document class, review format and supplementary files.

## Compile

Copy the entire [cas](cas/) or [elsarticle](elsarticle/) directory for your paper. Each is a separate project. Use a TeX distribution with pdfLaTeX, BibTeX and latexmk. Open a terminal in the directory containing this guide (`05.Manuscripts/LaTeX模板`) and run either pair of commands below.

```sh
cd cas
latexmk -pdf main-dc.tex
```

```sh
cd elsarticle
latexmk -pdf main-num.tex
```

Substitute any main file in the same directory. The PDF appears next to the main file. For a manual build, run pdfLaTeX once, BibTeX on the base name, then pdfLaTeX twice. Repeat the last step if the log requests another pass.

**Overleaf** — Zip the contents of the chosen directory so the main files are at the root of the archive. Upload the ZIP, select the main file from the table and choose pdfLaTeX.

## Write your paper

| File | What to edit |
|---|---|
| `paper.tex` | Replace the title, authors, affiliations, email, abstract and keywords. Update the running title and author names for CAS. Enable the optional graphical abstract or highlights only if needed. |
| `body.tex` | Replace the example with your sections. Use `\input{...}` to organize longer manuscripts. |
| `figures/` | Store PDF, PNG or JPG figures here. Replace the sample drawing with `\includegraphics[width=.9\linewidth]{figures/result.pdf}`. |
| `references.bib` | Add your BibTeX records. Cite them using `\citep{key}` or `\citet{key}`. |
| `main-*.tex` | Choose the document class options, additional packages and citation style. Compile this file. |

Both CAS entries use numeric citations by default. Change the `natbib` option from `numbers` to `authoryear` for author–year citations. Use `figure*` or `table*` to span two columns.

The elsarticle examples use `preprint,12pt`. Add `review` to the class options for double spacing. The example uses `\examplecite` to demonstrate the three citation styles with one body file.

If a file is missing, compile from the directory containing the chosen main file. Keep its class files, styles and subdirectories together. Install any missing standard packages with your TeX distribution. For unresolved citations, check the keys and rerun the full build with the same base name.

## Documentation and credits

The [upstream files](upstream/) contain the original examples and manuals. See [NOTICE.md](NOTICE.md) for component versions, copyright and source information.

[CAS manual](upstream/els-cas-templates/doc/elsdoc-cas.pdf) · [elsarticle manual](upstream/elsarticle/doc/elsdoc.pdf) · [Example bibliography record](https://www.robots.ox.ac.uk/~vgg/projects/pascal/VOC/pubs/everingham10.html)
