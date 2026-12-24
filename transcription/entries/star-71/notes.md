# Notes: *71. One-Many, Many-One, and One-One Relations (star-71)

Printed pages 426-440, PDF 478-492. File: `source/entries/star-71.ptx`.

## What was done

- Pass 1: looked at all fifteen page images with the OCR text; manifest in `manifest.md`. The
  OCR read almost none of the mathematics and set PDF 479 and 486 partly as "[set sideways ...]"
  blocks, so every formula, and the order of lines on those pages, comes from the images.
- Pass 2: prose of the Summary from the OCR, checked against 270-300 dpi zooms; every formula
  read from 267-300 dpi zooms (in `zoom/`), with 600 dpi zooms where a mark was in doubt
  (p484cup, p484cup2, p486sep, p492d). Style follows *37 and *70: Summary as a titled
  `paragraphs`; each numbered item after the rule a titled `paragraphs` with the printed star
  number as title and id `star-71-prop-71-NNN`; statements and demonstrations as `md`, one
  `mrow` per printed line, hand tags `\tag{n}`; justification brackets inside formulas as
  `\text{[...]}` (not xrefs, as in *63-*70).
- Alignment of demonstrations: where all lines of a Dem share one alignment point (≡, ⊃ or =)
  and the unaligned lines are short, one `\amp` column at that point (as *70 did). Where the
  page aligns lines at two different points, or an unaligned line is long (which would push a
  single column off the page), every line is left-aligned (`\amp` at the start) and the
  continuation lines are indented with `\hphantom{...}` of the text above, or with `\qquad`.
  This is typographic only; a reviewer building the PDF should check that nothing is clipped.
- Page comments `<!-- page 426 (PDF 478) -->` ... `<!-- page 440 (PDF 492) -->`. The break from
  427 to 428 and from 426 to 427 fall inside Summary paragraphs; from 432 to 433 inside the Dem
  of *71·244 and from 438 to 439 inside the Dem of *71·571 (comments between `mrow`s).
- Figure: PDF 479, cropped with `./scan crop 479 115 232 200 256 1`; the crop was checked (the
  faint show-through of the next page's text is the scan's). Not redrawn.
- Prose references: *70·5, *70·42, *70·6, *70·61, *37·6 -> xrefs into star-70 / star-37
  (targets exist); *71·17, *71·54·55, *71·25, *71·251, *71·55, *71·613 -> xrefs inside the
  entry. *80·91 (star-80, not yet transcribed) is printed text with an XREF comment naming
  `star-80-prop-80-91`. *216·4, *216·411, *251·11, *206·6, *272·131 are in Volume II: printed
  text with XREF comments.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added to main.ptx.

## Display count

One `md` for each numbered statement, each Dem, and each display of the Summary. Per page:
PDF 478: 2; 479: 1; 480: 2 summary displays + 8 restated propositions; 481: 1 summary display
+ 3 restated propositions + 19 numbered items; 482: 14 statements + 4 Dems; 483: 10 + 3;
484: 19 + 3 (the Dem of *71·244 continues on 485); 485: 12 statements + 2 Dems (*71·25 and the
Alternative Dem); 486: 13 + 2; 487: 15 + 3; 488: 10 + 4; 489: 9 + 5; 490: 8 + 5 (the Dem of
*71·571 continues on 491); 491: 4 + 3; 492: 6 + 2.

## Looks wrong in the original (kept as printed)

- PDF 486, *71·35 Dem line 1: "≡ . y ε ꓷ‘R ∪ ꓷ‘R ." (zoomed); kept, with a comment. Under the
  hypothesis R = S it is what the step gives, so possibly intended.

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 480, Summary: "it will be a 1 → 1· if ..." — a raised point after "1 → 1"; left out as a
  stray mark (comment).
- PDF 485, Alternative Dem of *71·25, last line: a speck under the point before "⊃ ⊢"; read as a
  single point. Same Dem, first line: a speck over the ε of "R ε 1"; ignored.
- PDF 486, *71·332: the point between "ꓷ‘R" and "R⃗‘y ⊂ α" is worn and set low (600 dpi zoom);
  read as a point.
- PDF 489, *71·5: a speck before the ι of "x = ῐ‘R⃗‘y"; ignored.
- PDF 490, *71·57 Dem last line "⊢ .(1)": speck; read as one point. *71·571 Dem label "(·1)":
  read as (1).
- PDF 491, *71·571 Dem, first line on the page: a speck after "⊃"; ignored.
- PDF 492, *71·7 Dem line [*10·281]: a speck over the x of "xPy"; read as x.

## Judgments for the reviewer

- Dotted signs between relations confirmed at 600 dpi on PDF 484: R ∪̇ S (*71·24-·245, and in
  the Dem of ·244) and R ∩̇ S (*71·23-·235); written `\mathbin{\dot\cup}`, `\mathbin{\dot\cap}`
  as in *70. The dotted inclusion S ⊂̇ R (*71·22, ·221, ·222, ·244, ·245) is
  `\mathrel{\dot\subset}`.
- Limitation signs, read by the side of the barb: α↿R, β↿R, (D‘S)↿R `\upharpoonleft` (barb at
  top left, sign before R); R↾β, R↾γ, D↾λ, ꓷ↾λ, C↾λ, F↾λ, I↾D‘R `\upharpoonright` (barb at
  top right, sign after the relation).
- "y ~ε ꓷ‘R" (*71·36 Dem, PDF 487) written `y \mathrel{\sim\in}`.
- The iota with a breve, ῐ (*71·5-·521, PDF 489), written `\breve{\iota}`; "x ῐ β" as
  `x \breve{\iota} \beta`. The description sign in *71·5 Dem "(℩x)(xRy)" as `\text{℩}`.
- *71·6 (PDF 491): "ṡ‘P̂" written `\dot{s}\text{‘}\hat{P}`; "(R‘y) ↓ y" with `\downarrow`.
- Cl, Cl ex, Rl upright: `\mathrm{Cl}`, `\mathrm{Cl\,ex}`, `\mathrm{Rl}`. R_ε as `R_{\in}`
  (as in *37); D‘(R̆)_ε (*71·481) as `\mathrm{D}\text{‘}(\breve{R})_{\in}`.
- Substitution in *71·244 Dem (5), "(4) y,x / x,y", written `(4) \frac{y, x}{x, y}`; the
  reference "[*71·33 xεα / ψx]" under *71·332 as `\left[\text{*71·33} \dfrac{x \in \alpha}{\psi x}\right]`.
- *71·611-·613 (PDF 492), arrows and breves confirmed at 600 dpi: ·611 Q‘‘‘T⃖“(D‘T ∩ α) =
  Q⃗“T̆“α; ·612 Q̆‘‘‘T⃗“(ꓷ‘T ∩ α) = Q⃖“T“α; ·613 Q̆‘‘‘T⃖“(D‘T ∩ α) = Q⃖“T̆“α.
- The Summary's propositions are plain paragraphs headed by the printed number, without ids (as
  in *37 and *70); prose references to them point to the numbered items after the rule.
- The figure has no caption in the original; `<caption/>` is empty and a `description` is given.
  Width 40% (crop about 200 pt of a text block of about 330 pt, approximately).
- E! and E!! written `E!` / `E!!` with a thin space before the following term, as in *37.

## Renumbered divisions

None.

## Conventions to add

- "~ε" (not a member) as `\mathrel{\sim\in}`.
- Iota with breve as `\breve{\iota}`; dotted s of *41 as `\dot{s}`.
- Cl, Cl ex, Rl upright: `\mathrm{Cl}`, `\mathrm{Cl\,ex}`, `\mathrm{Rl}`.
- Substitution signs "p (a/b)" as `\frac{a}{b}` after the reference.
- Demonstrations whose lines align at more than one point: left-align every line and indent
  continuations with `\hphantom`, rather than one `\amp` column that a long unaligned line
  pushes off the page.
