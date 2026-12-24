# Notes: *34. The Relative Product of Two Relations (printed pp. 256–264, PDF 308–316)

## What was done
- Read `job.yml`, `conventions.md`, the skill's SKILL.md, `scans.md` and `pitfalls.md`, and the
  finished and reviewed *33, used as the model for structure (summary as a titled `paragraphs`;
  each numbered item a `paragraphs` titled with its printed star number, id
  `star-34-prop-34-NNN`; propositions restated in the summary are plain paragraphs with the
  star number as text; citations in square brackets are text inside the mathematics; Dem labels
  are hand `\tag{}`s).
- Pass 1: `manifest.md`.
- Pass 2: prose from `./scan pagetext 308 316`, checked against the page images; all the
  mathematics read from 246–300-dpi zooms (`zoom/p308a`–`p316a`), with 500–600-dpi zooms where
  a reading needed settling (`p308c`, `p309b`, `p309d`, `p312c`, `p314d`, `p315d`). The OCR's
  mathematics is unusable and was not used. Its "[set sideways on the page: …]" blocks on PDF
  308–311 and 314 are its own confusion: the pages are upright.
- Pass 3: `./scan validate`: clean; every reference has its target.

## Extent
From the heading on PDF 308 to *34·85 on PDF 316. The rest of PDF 316 is blank (with
show-through from PDF 315, not transcribed); *35 begins on PDF 317.

## Display count (page by page)
PDF 308: 14 (10 in the summary, 4 after the rule); PDF 309: 13; PDF 310: 13 (including 4 in
the paragraph "In proving the equality…"); PDF 311: 12; PDF 312: 13; PDF 313: 15; PDF 314: 10;
PDF 315: 9; PDF 316: 5. Total 104; the file has 104 `md`. The Dems of *34·23 (PDF 309–310)
and *34·6 (PDF 313–314) run across a page turn. Each is one `md`, counted on the page where it
starts, with the page comment between its `mrow`s.

## Looks wrong in the original (kept as printed, each confirmed on a high zoom)
- PDF 309, *34·12: `{∃!(R←‘x ∩ S→‘x)}`. The Dem of *34·11 gives `S→‘z`. Comment in the file.
- PDF 312, *34·36 Dem, line (2): `z ε Ɑ‘(P|Q) . ⊃ : z ε Ɑ‘P`. The proposition has `Ɑ‘Q`.
  Comment in the file.
- PDF 315: "The following propositions are lemmas for *34·85, which is used in *72·64," ends
  with a comma, not a full stop. Comment in the file.

## Faint marks (sensible reading kept, comment in the file)
- PDF 308, *34·03 (after the rule): a speck over the D of "Df".
- PDF 312, *34·4: a speck above the point after the first ⊃ ("⊃˙.").
- PDF 316, *34·84 Dem, second line: a speck after the final colon.

## Judgments for the reviewer
- **Dotted signs** (PDF 308 onward): the relational ∪̇ and ⊂̇ have the dot *inside* the cup and
  horseshoe, and ∩̇ has it over the cap (checked at 540 dpi on *34·25). All are written with
  the conventions' macros (`\mathbin{\dot\cup}`, `\mathrel{\dot\subset}`, `\mathbin{\dot\cap}`).
  Signs between classes (`Ɑ‘P ∩ D‘Q`, `C‘P ∩ C‘Q`, `D‘R ⊂ D‘P`, `= Λ`, `∃!Ɑ‘R`) are undotted
  on the page and in the file. Signs between relations (`P|Q = Λ̇`, `∃̇!(P|Q)`) are dotted.
- **Alignment** (typography only): each Dem is aligned at the sign the page aligns (≡, ⊃ or
  =). A line with no such sign (a heading line ending in ⊃, or a closing `⊢ . (1) … ⊃ ⊢ . Prop`)
  has its `\amp` at its end, so it stands in the citation column. Where a continuation line
  stands under a later sign of the line above, a `\phantom` places it (*34·4, ·73, ·8, ·83, ·84).
- **"Similarly"** in the Dem of *34·36 (PDF 312) is `\text{Similarly}` inside the display.
- **Citation on its own line** under *34·85 (PDF 316): a second `mrow`, as *33 does for *33·241.
- **Paragraph on PDF 310** ("In proving the equality…"): four displays. The "or" printed at the
  left margin before the second display is prose between two `md`s. The "or" inside the third
  and fourth displays is `\quad\text{or}\quad`.
- **Substitution** in *34·841 Dem: `\text{*34·84} \frac{y, x}{x, y}`, as earlier entries do.
- **References**: *34·23·24, *34·21, *34·73 and *34·85 are `xref`s inside the entry.
  *11·11, *11·3, *21·43 (PDF 310) are printed text with `<!-- XREF -->` comments (items inside
  other entries). *95·31, *71 and *72·64 are printed text with XREF comments, because star-95,
  star-71 and star-72 are still placeholders (the treatment the *33 reviewer asked for). *160·51
  is in Volume II, so it is printed text with a comment.
- **R² in prose**: `R^2`; superscripts 2 and 3 are plain digits, as printed.
- No α/a, ν/v or similar Latin/Greek ambiguities occur in the entry. The variables are
  P, Q, R, S, x, y, z, w, b, c.

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- Dotted relational signs: the dot is printed inside ∪ and ⊂ and above ∩. The existing macros
  `\mathbin{\dot\cup}`, `\mathrel{\dot\subset}` and `\mathbin{\dot\cap}` already cover this; it
  is worth stating in conventions.md that the dot's position does not change the macro.
