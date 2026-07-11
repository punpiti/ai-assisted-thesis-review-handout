# GitHub Pages Release Package

This folder is the public-ready static site package for the AI-Assisted Thesis
Review handout.

## Public files

- `index.html` - landing/download page for GitHub Pages
- `assets/research-methodology-handout-en.pdf` - English public handout
- `assets/research-methodology-handout-th.pdf` - Thai public handout
- `assets/research-methodology-handout-en.md` - latest English Markdown file
- `assets/research-methodology-handout-th.md` - latest Thai Markdown file
- `assets/research-methodology-handout.bib` - optional BibTeX reference entry
- `assets/versions/YYYY-MM/` - monthly immutable snapshots of PDFs, Markdown files, BibTeX, and checksums

The PDF source page is:

```text
https://punpiti.github.io/ai-assisted-thesis-review-handout/
```

## Thai handout status

The Thai PDF is included after the user confirmed the handout is complete. The
current public copy passed a `pdfinfo` smoke check as a 26-page A4 PDF.

## Versioning policy

- Public version format: `YYYY.MM`, starting with `2026.07`.
- Keep the latest files at `assets/research-methodology-handout-*.pdf` and
  `assets/research-methodology-handout-*.md`.
- Also copy every monthly public release to
  `assets/versions/YYYY-MM/research-methodology-handout-*-vYYYY-MM.*`.
- Generate `SHA256SUMS` inside each monthly version folder after copying files.
- Keep the BibTeX file as an optional convenience for people who want a
  reference entry.
- If a Thai-language edit changes content, logic, examples, review criteria, or
  distribution policy rather than only translation/style, sync the same content
  change to the English edition before publishing.

## Publish Options

Option A: make this folder the root of a new GitHub Pages repository.

Option B: copy these files into a `docs/` folder of an existing repository and
set GitHub Pages to serve from `main /docs`.

Before publishing, verify:

```bash
pdfinfo assets/research-methodology-handout-en.pdf
pdfinfo assets/research-methodology-handout-th.pdf
qpdf --check assets/research-methodology-handout-en.pdf
qpdf --check assets/research-methodology-handout-th.pdf
```

Expected baseline:

- Pages: 26
- Page size: A4
- English title: Research Methodology Handout
- Thai title: เอกสารประกอบการเรียน Research Methodology
