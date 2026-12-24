# Notes: *63. Relative Types of Classes (star-63)

Printed pages 400-409, PDF 452-461. File: `source/entries/star-63.ptx`.

## What was done

- Pass 1: looked at all ten page images and the OCR text; manifest in `manifest.md`.
  The OCR put pages 452, 454, 456, 458, 460 partly in "[set sideways ...]" blocks, so the
  order and all the mathematics were read from the images.
- Pass 2: prose from the OCR checked against the images; every formula read from 270-300 dpi
  zooms, with 600 dpi zooms for doubtful signs (zooms in `zoom/`). Style follows *62 (the
  previous entry): Summary as a titled `paragraphs`, each numbered item after the rule as a
  titled `paragraphs` with the printed star number as title and id `star-63-prop-63-NNN`;
  demonstrations as `md` with one `mrow` per printed line, aligned with one `\amp` column,
  hand tags `\tag{n}`; justification brackets as `\text{[...]}`.
- Page comments `<!-- page 400 (PDF 452) -->` ... `<!-- page 409 (PDF 461) -->`. Page 408
  begins in the middle of the *63·52 demonstration; its comment sits between the `mrow`s.
- Pass 3: `./scan validate` clean, every reference has its target.
- No macros added to main.ptx; no figures.

## Display count

Every proposition line, definition line and demonstration is a display; the summary's
in-text displays ((x) . x ε τ, ⊢ . t‘x = t_0‘ι‘x, the "Thus" line, the *20·8 line) are
displays. Checked page by page against the images.

## Looks wrong in the original (kept as printed, each confirmed at 600 dpi)

- PDF 457, *63·31 Dem, the unlabelled line after "⊢ . (2) . (3) . *10·221·13 . ⊃":
  "⊢ :. x ε s‘κ . v . x ε s‘−κ : x ε s‘κ . v . x ε −s‘κ :." — the two halves are joined by a
  bare ":" with no ≡.
- PDF 460, *63·54 Dem, third line: "t‘t_0‘α ≡ t‘t_1‘κ" — three-bar ≡ where = is expected.
- PDF 461, *63·63 Dem, second line: "t‘α ≡ t_0‘ι‘ι‘x" — three-bar ≡ where = is expected.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 453: "propositi n" with the o broken away → "proposition".
- PDF 454: "members cr members", the o broken on its right → "or".
- PDF 457, *63·34 Dem: last α of "α ∪ − α" has its tail worn, looks like σ → α.
- PDF 456, *63·181 Dem, first line: the point after ⊢ is set low like a comma → ".".
- PDF 460, *63·55: the last "=" is heavily inked but has two bars → "=".

## Judgments for the reviewer

- PDF 452: "t_0‘x" (in "into line with t_0‘x") and "t_2‘x, t_3‘x" are printed with x, not α/κ;
  kept as printed.
- PDF 452 "⊢ : y =|= x . ⊃ . y ε t‘x" and PDF 455 (*63·11 Dem) "y =|= x": the not-equal sign
  written `\neq` (scans.md).
- PDF 452: "Thus" sits at the left margin of a display line; it is written as prose before the
  display, and the "and" between the two assertions as `\text{and}` inside it.
- PDF 452 last line: "⊢ : φa v ∼φa . ⊃ . x̂(φx v ∼φx) = t‘a," — Latin a (zoomed; the next page
  says "the type of a").
- Summary on PDF 453: *63·04, ·041, ·05, ·051 are four displays in one paragraph.
- Indentation of continuation lines within demonstrations is approximated with `\qquad`
  inside the single alignment column; purely typographic.
- Prose references to propositions of this entry (*63·11, *63·54·55·56·57, *63·54, *63·56 in
  "[Proof as in ...]") are `xref`s; prose references to other entries' propositions (*20·8,
  *13·3, *9·14·15, *10·221) are printed text with `<!-- XREF -->` comments. Justification
  brackets inside formulas stay text, as in *62.
- "(2)" and "(3)" in the Note after *63·31 refer to demonstration lines; left as text.

## Renumbered divisions

None.

## Conventions to add

None new; followed *62's choices (`\sim\in` for ∼ε, `\mathrm{Hp}`, `\text{Prop}`).
Suggest: `\mathrm{Cl}` for Cl (as used here).
