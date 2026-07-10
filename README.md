# GitHub Pages Release Package

This folder is the public-ready static site package for the AI-Assisted Thesis
Review handout.

## Public files

- `index.html` - landing/download page for GitHub Pages
- `assets/research-methodology-handout-en.pdf` - English public handout
- `assets/research-methodology-handout-th.pdf` - Thai public handout

## Thai handout status

The Thai PDF is included after the user confirmed the handout is complete. The
current public copy passed a `pdfinfo` smoke check as a 25-page A4 PDF.

## Publish Options

Option A: make this folder the root of a new GitHub Pages repository.

Option B: copy these files into a `docs/` folder of an existing repository and
set GitHub Pages to serve from `main /docs`.

Before publishing, verify:

```bash
pdfinfo assets/research-methodology-handout-en.pdf
pdfinfo assets/research-methodology-handout-th.pdf
```

Expected baseline:

- Pages: 25
- Page size: A4
- English title: Research Methodology Handout
- Thai title: เอกสารประกอบการเรียน Research Methodology
