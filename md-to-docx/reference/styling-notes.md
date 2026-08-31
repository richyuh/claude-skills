# Styling Notes — making the .docx look professional

Pandoc's default `.docx` is correct but plain. To control the look, use a **reference template** (`--reference-doc=template.docx`). Pandoc copies the template's *styles* (not its content) onto your converted document.

## Create the template once
```bash
pandoc -o ~/.claude/skills/md-to-docx/reference/template.docx \
  --print-default-data-file reference.docx
```
Open it in Word and modify the named styles, then save (keep it as `.docx`):

| Markdown element | Word style to edit |
|---|---|
| `# H1` | Heading 1 |
| `## H2` | Heading 2 |
| `### H3` | Heading 3 |
| body text | Normal |
| `> quote` | Block Text |
| code/`code` | Source Code / Verbatim Char |
| tables | Table |
| title block | Title, Subtitle, Author, Date |

Set fonts, sizes, colors, paragraph spacing, and line spacing on those styles. Every conversion that passes `--reference-doc` inherits them.

## Document metadata (title page / header fields)
Add a YAML block at the top of the Markdown source:
```markdown
---
title: "Product Specification — Acme Connect"
subtitle: "Partner Integration Guide"
author: "Your Company"
date: "2026-06-14"
---
```
Pandoc renders these into the title block using the template's Title/Subtitle/Author/Date styles.

## Common quality fixes
- **Table of contents not updating page numbers:** `--toc` builds it; in Word, right-click the TOC → Update Field if needed.
- **Code blocks look cramped:** edit the "Source Code" style (background shading, monospace font) in the template.
- **Too much heading whitespace:** adjust "Space Before/After" on the Heading styles.
- **Want PDF directly:** `--pdf-engine=weasyprint` (pip install weasyprint) or convert the finished `.docx` from Word for the most faithful corporate styling.
