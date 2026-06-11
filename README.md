# peer-review-template

A minimal Quarto template for writing peer reviews, rendered to PDF via Typst.

## Features

- PDF output via Typst (fast rendering, clean typography)
- Numbered sections and subsections
- Table of contents
- APA citation style (easily swapped)
- Structured around a standard review format: summary, computational review, main comments, minor comments, and a signed reviewer section

## Requirements

- [Quarto](https://quarto.org) (1.4 or later recommended)
- [Typst](https://typst.app) — installed automatically by Quarto if not already present

## Usage

1. Clone or download this repository
2. Open `review.qmd` in your editor
3. Fill in the `title` fields in the YAML header with the paper title and your name
4. If you sign your reviews, then update the **Reviewer** section at the bottom with your name, institution, and ORCID
5. Write your review under each section heading — replace the placeholder heading labels (e.g., `### Comment 1`) with something meaningful for each comment (e.g., `### Unclear statistical approach`)
6. Add any references to `references.bib` and cite with `@key` or `[@key]`
7. Render with `quarto render review.qmd` in the terminal

## Structure

```
peer-review-template/
  review.qmd        # main review document
  references.bib    # add references here as needed
  apa.csl           # APA citation style
  README.md
  LICENSE
```

## Review structure

The template follows this section structure:

1. **Summary** — overall impression of the paper
2. **Computational review** — reproducibility, code, data, open science practices
3. **Main comments** — substantive issues, each as a numbered subsection with a descriptive label
4. **Minor comments** — smaller issues, each as a numbered subsection
5. **Reviewer** — signature, with ORCID if desired

## Customisation

- **Font size or margins** — edit the `typst` block in the YAML header
- **Citation style** — swap `apa.csl` for any CSL file from the [Zotero style repository](https://www.zotero.org/styles)
- **Sections** — add or remove `##` sections to suit the journal's review criteria

## License

© Rich Ramsey, ETH Zürich. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).