# Notes: *33. Domains, Converse Domains, and Fields of Relations (printed pp. 247–255, PDF 299–307)

## What was done
- Read `job.yml`, `conventions.md`, the skill's SKILL.md, `scans.md`, `pitfalls.md`, and the
  finished *32 (model for the structure: summary as a titled `paragraphs`; each numbered item a
  `paragraphs` titled with its printed star number, id `star-33-prop-33-NNN`; propositions
  restated in the summary are plain paragraphs with the star number as text).
- Pass 1: `manifest.md`.
- Pass 2: prose from `./scan pagetext 299 307` checked against the page images; all
  mathematics read from 270–300-dpi zooms (`zoom/p299a`–`p307b`), one at 500 dpi (`p303d`).
  The OCR's "[set sideways on the page: …]" blocks on PDF 300 and 306 are the OCR's own
  confusion: the pages are upright and those words are the ordinary text of the page, read
  from the image.
- Pass 3: `./scan validate`: clean; every reference has its target.

## Extent
From the heading on PDF 299 to *33·62 at the foot of PDF 307. *34 begins on PDF 308.
Show-through from neighbouring pages is not transcribed.

## Display count (page by page)
PDF 299: 5 (the three-line display after "We are to have", *33·01–·04 in the summary);
PDF 300: 5; PDF 301: 28 (6 in the summary, 21 items after the rule, Dem of ·14);
PDF 302: 16; PDF 303: 13; PDF 304: 16; PDF 305: 13; PDF 306: 13; PDF 307: 8.
Total 117; the file has 117 `md`. (The Dems of *33·32 and *33·47 run across a page turn; each
is one `md`, counted on the page where it starts, with the page comment between its `mrow`s.)

## Looks wrong in the original (kept as printed)
- PDF 301, *33·125: "[*30·4 . *32·123]" — *33·122 is presumably meant. Comment in the file.
- PDF 303, *33·25 Dem, last line: "[*21·33]" — *22·33 presumably meant (the step is class
  intersection). Confirmed at 500 dpi. Comment in the file.

## Faint marks (sensible reading kept)
- PDF 306, *33·43: the inverted comma of "E ! R‘y" is blotted (looks like an asterisk); read
  as ‘, as in the Dem. Comment in the file.

## Judgments for the reviewer
- **Summary run-in "*33·2·21·22."** (PDF 301): written as three `xref`s to the items, followed
  by the prose, as *32 does with ranges.
- **"D̆" and "D←‘α"** (PDF 299, end of the summary's definitions): `\breve{\mathrm{D}}` and
  `\overleftarrow{\mathrm{D}}\text{‘}\alpha`. Arrows over Ɑ and C in *33·61, ·62 (PDF 307):
  `\overleftarrow{\convdom}`, `\overleftarrow{C}` — check that the arrow over the `\text` glyph
  renders.
- **Relation letters between terms**: "αDR", "βƆR", "γCR", "xFR" are written
  `\alpha \mathrm{D} R`, `\beta \convdom R`, `\gamma C R`, `xFR` (no `\mathrel`), matching how
  *32 writes xRy.
- **Alignment** (typography only): Dem lines are aligned at the sign the page aligns; where a
  continuation line stands under a later sign of the line above, a `\phantom` places it
  (*33·28, ·32, ·34, ·431, ·5). In *33·16 and ·352 the first two lines (a ⊢-line ending in ⊃ and
  the line under it) are set flush at the alignment point.
- **Citation below the formula** in *33·241 (PDF 303): the page sets "[*33·24 . Transp . *24·51
  . *25·51]" on its own line; kept as a second `mrow`.
- **Membership sign in *33·47 Dem** "y ∼ε": `\sim\in`, as earlier entries.
- **References in prose**: *33·12·121·122, *33·41·42, *33·4·41, *33·5·51 are `xref`s inside the
  entry; Part II, Section E is an `xref` to `part-2-section-e`; *80, *83, *85 are `xref`s to
  `star-80`, `star-83`, `star-85`; *117, *201 and Part IV (Volume II) are printed text with
  `<!-- XREF -->` comments. Citations in square brackets inside formulas are text in the
  mathematics, as in *30–*32.
- **α / a, β**: all class variables in *33·1, ·123, ·3, ·35–·352, ·6 have the round open α
  of conventions.md; no italic a occurs in the entry.

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- Arrow over a reversed-D or italic C: `\overleftarrow{\convdom}`, `\overleftarrow{C}`; breve
  over D: `\breve{\mathrm{D}}` (PDF 299, 307).
- Substitution sign under a citation ("*33·43 R̆/R"): `\text{*33·43} \frac{\breve{R}}{R}`
  (PDF 306), as earlier entries use `\frac` for substitutions.
