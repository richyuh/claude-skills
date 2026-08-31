# Subskill: Typography & Final Formatting (Pass 5)

This is where the document stops looking like an imported Markdown file. Apply in the target tool (Google Docs or Word) after import. Pandoc gets you structure; this gets you a finished look.

## Font pairing
A spec/report has to handle three things: body prose, headings, and inline code/identifiers (`Patient`, `/metadata`). Pick a pairing, not a pile of fonts — at most two families.

**Default (modern, engineering/product feel), optimized for glyph clarity:**
- **Body + headings:** IBM Plex Sans — clearly distinct `1`, `l`, `I`.
- **Code:** JetBrains Mono — slashed zero, unmistakable `0/O` and `1/l/I`, built for dense scanning.
- One-family option: IBM Plex Sans + IBM Plex Mono (same type system).

**Alternatives:**
- Clean & common: **Inter** (body/headings) + **Source Code Pro** (code).
- Formal "report" feel: serif body (**Source Serif Pro** or **Lora**) + sans headings (**Inter**/**Lato**) + Source Code Pro. Serif body signals legal/clinical-formal; sans signals product/engineering — pick by audience.

All of the above are on Google Fonts (font dropdown → **More fonts**).

**Avoid:** Arial / Times New Roman defaults (read as "unstyled draft"), Calibri (pandoc's docx default — generic; upgrade after import), decorative/condensed faces, and more than two families.

## Sizes & spacing
Sans body (Inter / IBM Plex Sans):
- **Body:** 11pt (Inter/Plex run slightly large; don't go to 12 — 10.5pt also fine if it feels big).
- **H1 / title:** 22–24pt
- **H2 / section:** 16pt
- **H3 / subsection:** 13pt
- **Inline/code blocks:** 10pt monospace
- **Line spacing:** 1.15
- **Paragraph spacing:** ~8–10pt after each paragraph (cleaner than blank lines).
Serif body: bump to 11–12pt; keep the heading scale.

## Page setup (Google Docs)
- **Margins:** File → Page setup → Margins (inches). "Set as default" to reuse. Or drag the gray/white boundary on the ruler (View → Show ruler if hidden).
- **Pages vs Pageless:** File → Page setup → Pages. Pages format gives real margins and page breaks (use for a formal/printable spec); Pageless has no margins.
- **Headers/footers:** Insert → Headers & footers (put doc title / page number / date here — *not* as body metadata, which Pass 1 stripped). If you don't see it, you may be in Pageless — switch to Pages.

## Word equivalents
- Fonts/sizes: Home → Styles → modify the Normal / Heading 1–3 styles so the whole doc updates at once (don't hand-format each heading).
- Margins: Layout → Margins. Headers/footers: Insert → Header/Footer.
- Save a once-styled file as the pandoc `--reference-doc` template (see `pandoc-export.md`) to make the look automatic on future exports.

## Sanity check
A typical tightened spec lands around a few pages once styled. If it balloons, the body size is too large or the margins too wide. If it reads cramped, raise line spacing to 1.15 and add paragraph spacing before shrinking the font.
