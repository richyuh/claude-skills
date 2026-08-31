# Subskill: Pandoc Export Without Stray Artifacts (Pass 4)

Convert the cleaned Markdown to `.docx` (the format Google Docs imports cleanly) or PDF using **pandoc**. The `md-to-docx` skill wraps the basic conversion; this file adds the artifact fixes and the mandatory verification that make the output presentable.

## Precondition
```bash
pandoc --version || echo "install with: brew install pandoc"
```
For PDF, pandoc needs a PDF engine (`--pdf-engine=weasyprint` or `wkhtmltopdf`). If none is present, produce `.docx` and tell the user to export to PDF from Word/Docs.

## Core command
```bash
pandoc INPUT.md \
  --from gfm-gfm_auto_identifiers \
  --to docx \
  -o OUTPUT.docx
```

### Why `--from gfm-gfm_auto_identifiers` (the key fix)
Plain `--from gfm` makes pandoc add an **anchor ID (bookmark) to every heading**. Word keeps them; Google Docs renders them as **blue bookmark-ribbon icons** next to each heading — ugly and unwanted in a partner-facing doc. Subtracting the `gfm_auto_identifiers` extension stops the anchors being created, so there are **zero bookmarks**. This was the single most-requested fix in practice.

### Optional flags (use only if the user wants them)
- `--toc --toc-depth=3` — table of contents.
- `--number-sections` — auto-number headings (use this instead of manual `1.` prefixes; see `structure-and-scope.md`).
- `--reference-doc=TEMPLATE.docx` — apply a styled template (fonts/spacing/branding). Omit if no template exists; pandoc's defaults are clean. Note: most fine typography is faster to apply in the target tool — see `typography.md`.

## Verify EVERY export (non-negotiable)
A conversion is not done until checked. Run all of these:

```bash
# 1. No heading bookmarks (expect 0)
echo -n "bookmarks: "; unzip -p OUTPUT.docx word/document.xml | grep -o '<w:bookmarkStart' | wc -l | tr -d ' '

# 2. Real Word tables survived (compare to source table count)
echo -n "tables: ";    unzip -p OUTPUT.docx word/document.xml | grep -o '<w:tbl>' | wc -l | tr -d ' '

# 3. No raw Markdown leaked through (round-trip)
pandoc OUTPUT.docx -t plain | grep -nE '(^#{1,6} )|\*\*|\]\(http|^\s*\|' \
  && echo "WARN: raw markdown detected" || echo "clean: no raw markdown"

# 4. Title renders as the first line
pandoc OUTPUT.docx -t plain | head -1
```
- **bookmarks must be 0.** If not, you used `gfm` instead of `gfm-gfm_auto_identifiers`.
- **tables must match** the source's table count. If lower, a `| ... |` block didn't parse — investigate the source syntax.
- **round-trip must be clean.** Raw `#`/`**`/`|` in the output means pandoc didn't parse some construct; fix the source, don't ship.

## Regenerate after every edit
The `.docx` is a build artifact, not a source of truth. After any change to the Markdown, **delete the stale docx and regenerate** so they never drift. When renaming the final file, rename the `.md` and regenerate the `.docx` under the new name rather than editing the binary.

## Report
Give the output path and the verification result ("0 bookmarks, 3/3 tables intact, round-trip clean").
