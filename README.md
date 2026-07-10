# GitHub Pages Release Package

This folder is the public-ready static site package for the AI-Assisted Thesis
Review handout.

## Public files

- `index.html` - landing/download page for GitHub Pages
- `assets/research-methodology-handout-en.pdf` - English public handout

## Thai handout status

The Thai PDF is intentionally not copied into this public package yet. The
project README records it as a draft, translated only through topic 11. Add it
later only after content completion and PDF QA.

Suggested future public filename:

```text
assets/research-methodology-handout-th.pdf
```

## Publish Options

Option A: make this folder the root of a new GitHub Pages repository.

Option B: copy these files into a `docs/` folder of an existing repository and
set GitHub Pages to serve from `main /docs`.

Before publishing, verify:

```bash
pdfinfo assets/research-methodology-handout-en.pdf
```

Expected baseline:

- Pages: 25
- Page size: A4
- Title: Research Methodology Handout

