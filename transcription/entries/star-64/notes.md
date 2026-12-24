# Notes: *64. Relative Types of Relations (star-64)

Printed pages 410-414, PDF 462-466. File: `source/entries/star-64.ptx`.

## What was done

- Pass 1: looked at all five page images and the OCR text; manifest in `manifest.md`. The OCR
  put most of PDF 462 in a "[set sideways ...]" block, and it read none of the mathematics,
  so the order and every formula come from the images.
- Pass 2: prose from the OCR, checked against 270-300 dpi zooms; every formula read from
  those zooms, with 400-600 dpi zooms for doubtful signs and dot groups (zooms in `zoom/`).
  Style follows *63 (the previous entry): Summary as a titled `paragraphs`, each numbered
  item after the rule as a titled `paragraphs` with the printed star number as title and id
  `star-64-prop-64-NNN`; demonstrations as `md` with one `mrow` per printed line, one `\amp`
  alignment column, hand tags `\tag{n}`; justification brackets as `\text{[...]}`.
- Page comments `<!-- page 410 (PDF 462) -->` ... `<!-- page 414 (PDF 466) -->`; every page
  break of this entry falls between numbered items.
- Pass 3: `./scan validate` clean, every reference has its target.
- No macros added to main.ptx; no figures.

## Display count (checked page by page against the images)

PDF 462: 8 (summary restatements). PDF 463: 21. PDF 464: 12. PDF 465: 13. PDF 466: 19.
The "etc." lines after *64·014, ·022, ·031, ·041 are short paragraphs inside those items.

## Looks wrong in the original (kept as printed, confirmed at 600 dpi)

- PDF 463, *64·12 Dem, fifth line: "⊢ : α =|= t_0‘α . ⊃ . α↑β =|= (t_0‘α↑t_0‘β) ." — there is
  no t‘ before the bracket, and the sign is ≠, where the next line ("⊃ . α↑β ε t‘(...)",
  [... Transp]) suggests "α↑β ∼ε t‘(t_0‘α↑t_0‘β)".

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 465, *64·3 Dem, line justified by [*64·16]: the suffix of the first t_0 is broken → t_0.
- PDF 465, *64·32: worn print; the second t_{00} has a damaged suffix → t_{00}; the point after
  "α ε t‘β" sits low like a comma → ".".

## Judgments for the reviewer

- PDF 463, *64·1 Dem, first line: the justification reads "*21·2" (zoomed); kept.
- ≠ printed =|= written `\neq` throughout (as *63).
- The dotted inclusion ⊂ with a dot inside is `\mathrel{\dot\subset}`; ∩̇ `\dot\cap`; −̇ `\dot{-}`;
  ∃̇ `\dot\exists`; the dotted s of *64·23 ("ṡ‘t‘R", the sum of a class of relations) `\dot{s}`.
- The Cartesian relation sign ↑ is `\uparrow` and x↓y `\downarrow`, as in *35 and *55. In
  *64·22 the ↑ is printed heavier than elsewhere; read as the same sign.
- PDF 466, *64·53: "(ι‘x) ↓ δ" with the unit-class iota (short, no ascender), as printed.
- Type signs with both index and suffix follow the List of Definitions: t_0{}^1, {}^1t_0;
  the summary's t_m{}^n‘α, {}^m t_n‘α, t_s{}^i‘α, t_{s'}{}^{i'}‘α likewise.
- *64·54: the reference bracket is printed on a second line under the formula; kept as a
  second `mrow`. *64·32 and *64·33 statements are printed on two lines; kept as two `mrow`s.
- *64·34's statement is one long printed line, kept as one `mrow`; a reviewer building the
  PDF should check that it is not clipped.
- Indentation of continuation lines is approximated with `\qquad` inside one alignment column.
- "[Proof as in *64·33]" is an `xref`. "(*110·18)" on PDF 466 points into Volume II, outside
  this book: printed text with an `<!-- XREF -->` comment. Justification brackets inside
  formulas stay text, as in *63.

## Renumbered divisions

None.

## Conventions to add

None new; followed *61/*63's choices (`\mathrm{Rl}`, `\mathrm{Hp}`, `\text{Prop}`,
`\text{Transp}`). Suggest: `\dot{s}` for the dotted s of *41 (ṡ‘κ), and `\uparrow`,
`\downarrow` for the signs of *35·04 and *55·01, if not already recorded elsewhere.
