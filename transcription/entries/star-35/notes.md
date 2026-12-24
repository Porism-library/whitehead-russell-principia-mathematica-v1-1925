# Notes: *35. Relations with Limited Domains and Converse Domains (printed pp. 265–276, PDF 317–328)

## What was done
- Read `job.yml`, `conventions.md`, the skill's SKILL.md, `scans.md` and `pitfalls.md`, and the
  finished, reviewed *34 (with its notes and review), used as the model for structure: the summary
  is a titled `paragraphs`; each numbered item is a `paragraphs` titled with its printed star
  number, id `star-35-prop-35-NNN`; propositions restated in the summary are plain paragraphs with
  the star number as text; citations in square brackets are `\text{}` inside the mathematics; Dem
  labels are hand `\tag{}`s; Dems are aligned at the sign the page aligns.
- Pass 1: `manifest.md`.
- Pass 2: prose from `./scan pagetext 317 328`, checked against the page images; all mathematics
  read from 256–270-dpi zooms (`zoom/p317a`–`p328a`), with 500–600-dpi zooms where a reading needed
  settling (`p317d`, `p318c`, `p320d`, `p321c`, `p321e`, `p323e`, `p324c`, `p326b`, `p326c`). The
  OCR's mathematics is unusable and was not used; its "[set sideways on the page: …]" blocks are its
  own confusion (the pages are upright).
- Pass 3: `./scan validate`: clean; every reference has its target.

## Extent
From the heading on PDF 317 to *35·942 on PDF 328; the rest of PDF 328 is blank. *36 begins on
PDF 329. Small vertical strokes in the left margin of PDF 325 and 327 (the OCR's "|") are not
marks of the text.

## Display count (page by page)
PDF 317: 2; 318: 15 (one in the prose, 14 propositions); 319: 18 (2 in the summary, 16 after the
rule); 320: 14; 321: 22; 322: 18; 323: 16; 324: 14; 325: 10; 326: 14; 327: 12; 328: 7. Total 162;
the file has 162 `md`. The Dems of *35·75 (PDF 324–325) and *35·881 (PDF 326–327) run across a
page turn: each is one `md`, counted on the page where it starts, with the page comment between
its `mrow`s.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 320, *35·22 Dem, third line `≡ : x ε α : (∃z) . xRz . zSy .` ends with a single dot where
  the other lines end with a colon (600 dpi, `p320d`). Comment in the file.
- PDF 323, *35·48 Dem, last line `x(P|α↿R)z`: no brackets round α↿R. Comment in the file.
  (Not necessarily a misprint: *35·24 defines α↿R|S, but here the limitation is on the second
  factor.)

## Faint marks (sensible reading kept, comment in the file where it is inside a formula)
- PDF 317, summary: a faint low speck after "R‘y" before "exist" (OCR "R‘y.exist"): not a full
  stop.
- PDF 319, *35·12 Dem, first line: the dot after `≡` is slightly drawn out, like a dash; read
  `≡ .`.
- PDF 320, *35·21 Dem: a speck over the y of the fourth line's `xRy`.
- PDF 321, *35·35 Dem, first line ends `xRy . .` in the OCR: a faint speck before the bold dot
  (600 dpi, `p321c`); one dot kept.
- PDF 321, *35·354 Dem, second line: a grey speck after the final dot (600 dpi, `p321e`).
- PDF 326, *35·831 Dem, line after [*4·25·31·37]: a speck between y and ~.

## Judgments for the reviewer
- **Limiting signs.** α↿R (barb left) is `\upharpoonleft`, R↾β (barb right) `\upharpoonright`,
  as in conventions.md and list-of-definitions.ptx; the page prints them like a 1 and a ⌈ with a
  barb. The up arrow of *35·04 (α↑β) is `\uparrow`, as list-of-definitions writes it. R⫡α in the
  summary (PDF 317, "alternative notation", the field-limiting sign of *36) is the book macro
  `\fieldlim`.
- **Dotted and undotted signs.** Between relations the page prints ∩̇, ∪̇, ⊂̇ (dot inside), −̇, V̇,
  Λ̇, ∃̇!; between classes the undotted signs. Checked at 600 dpi on *35·412 (PDF 318: `β ∪ β'`
  undotted, `R↾β ∪̇ R↾β'` dotted) and *35·643 (PDF 323). In *35·76 (PDF 325) V is undotted on the
  page (V↿R, R↾V, x ε V) and is kept so; in *35·81–·82 V̇ is dotted. `= Λ` after a class
  (`α ∩ D‘R = Λ`, `D‘(α↑α) = Λ`) is undotted; `= Λ̇` after a relation is dotted, as printed.
- **~ε** ("is not a member") is written `\sim \in` (PDF 326, *35·831).
- **Alignment** (typography only). Each Dem is aligned at the sign the page aligns (≡, ⊃ or =).
  Where a continuation stands under a later sign of the line above, a `\phantom` places it
  (*35·451, ·83, ·93, ·831). A closing line with no aligned sign has its `\amp` at its end. In
  *35·831 the page sets the lines from [*4·42] on with ≡ close after the citation for want of room;
  here all are aligned at one column, and [*4·25·31·37] stands alone on its row as on the page.
  In *35·89 the page sets the second line's ≡ under the first line; the file puts the column at the
  first line's end, and the last line ("~(∃!β) . ⊃ : …") is set to the left of the column, so that
  it ends under the line above.
- **Citations on their own line** (*35·18, ·432, ·832, ·88): a second `mrow`, as *34·85.
- **Substitution** in *35·892: `\left[\text{*35·891} \frac{\alpha}{\beta}\right]`, the tall
  brackets as printed.
- **E!R‘y** (PDF 318, first line): the R carries no breve on the page; kept as printed.
- **References.** *35·7, *35·88, *35·93, *35·81·812 are `xref`s inside the entry; "*36" in the
  summary (PDF 317) is an `xref` to the entry `star-36`. Citations inside formulas are text, as in
  *33 and *34.
- **Latin/Greek.** α and a: only α occurs (classes); checked on the zooms (open loop, no top hook).
  No ν/v question: disjunction is the heavy upright v, written `\vee` (*35·831, ·88, ·891).
- "e.g." and "i.e." are `<em>`, as printed in italic; "domains", "converse domains", "field",
  "fields" in the summary are italic on the page and `<em>`.

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- **↑ of *35·04** (α↑β): an upright arrow with a full head, between two classes; write
  `\uparrow` (as list-of-definitions.ptx already does). Distinct from ↿ and ↾, which have a single
  barb.
- **~ε** (not a member): `\sim \in`.
