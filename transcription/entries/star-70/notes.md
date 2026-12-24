# Notes: *70. Relations whose Classes of Referents and of Relata Belong to Given Classes (star-70)

Printed pages 420-425, PDF 472-477. File: `source/entries/star-70.ptx`.

## What was done

- Pass 1: looked at all six page images with the OCR text; manifest in `manifest.md`. The OCR
  read almost none of the mathematics and set much of PDF 473-476 as "[set sideways ...]"
  blocks, so every formula and the order of lines come from the images.
- Pass 2: prose of the summary from the OCR, checked word by word against a 267 dpi zoom;
  every formula read from 270-300 dpi zooms, with 600 dpi zooms for doubtful marks (zooms in
  `zoom/`). Style follows *64 and *65: Summary as a titled `paragraphs`; each numbered item
  after the rule a titled `paragraphs` with the printed star number as title and id
  `star-70-prop-70-NNN`; demonstrations as `md` with one `mrow` per printed line, one `\amp`
  alignment column where the page aligns, hand tags `\tag{n}`; justification brackets inside
  formulas as `\text{[...]}`. "[Proof as in ...]" printed on its own line is a paragraph with an
  `xref`; "[As in ...]" and reference brackets printed on the formula's own line stay in the
  display (as *65 did); a reference bracket printed on the line below the formula (*70·11, ·14,
  ·15, ·56) is a second `mrow` (as *64 did).
- Page comments `<!-- page 420 (PDF 472) -->` ... `<!-- page 425 (PDF 477) -->`. The break from
  page 423 to 424 falls inside the demonstration of *70·51, after line (2); the comment is
  inside that `md`, between `mrow`s.
- Prose references: *37·702·703 → two xrefs to star-37-prop-37-702 / -703; (*70·01) → xref;
  *71 → xref to the chapter `star-71`.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added to main.ptx; no figures.

## Display count (checked page by page against the images)

PDF 472: 12 (1 summary display, 8 summary restatements, *70·01, ·1, ·11). PDF 473: 12.
PDF 474: 8. PDF 475: 21, the last being the start of *70·51's Dem, which continues on PDF 476
in the same `md`. PDF 476: 9 further displays. PDF 477: 6.

## Looks wrong in the original (kept as printed, confirmed at 600 dpi)

- PDF 474, *70·21 Dem, line (2): ends "Λ ε β . ⊃ . (β − ι‘Λ) ∪ β = β". The first half of the
  line, "(α − ι‘Λ) ∪ ι‘Λ = α", leads one to expect "(β − ι‘Λ) ∪ ι‘Λ = β". Kept, with a comment.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 472, summary, "with similar propositions for Cls → β and α → β": a small dot over the
  start of the second arrow. Read as a speck (there is no dotted arrow in *70). The same speck is
  over the arrow of "Cls → β" in *70·431 (PDF 475).
- PDF 476, *70·54 Dem, line "⊢ . (1) . (2) . ⊃ ⊢ :. Hp . ⊃": a raised speck after "Hp"; read as Hp.
- PDF 476, *70·57: the dotted cup of "R ∪̇ S" is blotted; read as ∪̇, as in *70·54-·56.
- PDF 476, *70·51 Dem last line: a speck under the point after ⊃; read as a single point.
- PDF 476, *70·51 Dem line (3): a speck under the ε of "S‘y ε α ∪ ι‘Λ"; ignored.

## Judgments for the reviewer

- PDF 476, *70·53 Dem, first line: the reference is printed "*70·5·51" (zoomed at 600 dpi); kept.
- PDF 473, *70·17 Dem line (3): "≡ : ∃! R⃖‘x . ⊃ . R⃖‘x ε β", with a plain ⊃ (no subscript x),
  unlike the statement's ⊃_x; kept as printed.
- The universal class V is printed upright here, and is written `\mathrm{V}` (as in *53).
- The class sign of *70·01 is written `\alpha \rightarrow \beta`, as in the List of Definitions
  and *53's reference to it.
- The dotted ∪̇ and ∩̇ between relations are written `\mathbin{\dot\cup}`, `\mathbin{\dot\cap}`
  (the conventions' `\dot\cup`, `\dot\cap` with binary spacing, as appendix-b writes them).
- The triple inverted comma of R‘‘‘α (*70·6) and S̆‘‘‘β (*70·61) is `\text{‘‘‘}`, as in
  appendix-b.
- R_ε (*70·6) is `R_\in`, per the conventions' note on R_ε.
- "R↾γ" (*70·62) has the barb at the right, after R: `\upharpoonright`; "δ↿R" (*70·63) has it
  at the left, before R: `\upharpoonleft`.
- Indentation of continuation lines is approximated with `\qquad` / `\quad` inside one alignment
  column. Long single lines (*70·21 statement and Dem, *70·51 Dem lines (3) and the line after
  (4), *70·56) are kept as printed lines; a reviewer building the PDF should check they are not
  clipped.
- Justification brackets inside formulas (`\text{[*70·12]}`, `\text{[As in *70·11]}`) stay text,
  as in *63-*65, and are not xrefs.

## Renumbered divisions

None.

## Conventions to add

- Upright V (universal class) as `\mathrm{V}`.
- The sign of *70·01 as `\alpha \rightarrow \beta` (also `\mathrm{Cls} \rightarrow \beta`).
- The triple inverted comma `\text{‘‘‘}`.
- Dotted ∪̇, ∩̇ between relations with binary spacing: `\mathbin{\dot\cup}`, `\mathbin{\dot\cap}`.
