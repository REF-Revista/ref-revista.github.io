# REF maintenance guide

GitHub Pages: Settings → Pages → Deploy from a branch → main → / (root). Save if enabled.

## Publish an article
Create a Markdown file in _posts named YYYY-MM-DD-short-title.md. Start with:
```yaml
---
title: "Article title"
author: "Author name"
category: "História económica"
status: "Documento de trabalho"
---
```
Then add the abstract, article and references. Optional pdf field: /assets/papers/file.pdf. Upload the PDF separately. Never publish private submissions or personal information in this public repository.

Articles appear automatically on the homepage and Publications page. Drafts should remain offline or in a private repository. Edit _data/navigation.yml for navigation and assets/style.css for design. Edit the corresponding Markdown file for each section. Git history tracks changes.

The English page is an initial overview, not a complete bilingual edition. Confirm all editorial policies and contact information before opening submissions. GitHub Pages is static and does not provide a peer-review backend.

## Article images and charts
Use optional front matter fields cover (local image path), cover_alt, cover_credit (author, date, licence), cover_source (original URL). Obtain permission or use openly licensed photographs; preserve attribution. Homepage photos currently load from Wikimedia Commons and depend on external availability.
For charts, add a charts list in article front matter. Each entry needs title, unit, labels (array of periods), values (equal-length numeric array), caption, source and source_url. Use verified observations only; do not replace missing values with zero. The article layout renders a bar chart and an accessible data table. Negative values are supported. Add multiple entries for multiple figures. No external chart library is required. Use Markdown figures for additional chart types or photographs with source and licence captions.

## Editorial pillars
Set `pilar: eventos`, `pilar: analise` or `pilar: contribuicoes` in post front matter to list the article in its editorial section. All posts remain in Publicações. Link related articles using their permalinks.
