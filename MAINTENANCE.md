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
