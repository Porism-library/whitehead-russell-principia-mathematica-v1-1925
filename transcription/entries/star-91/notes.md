# Notes: *91. On Powers of a Relation (star-91)

Printed pages 558–572, PDF 610–624. Written in `source/entries/star-91.ptx`. Nothing else in the
book was changed (no macros added to `main.ptx`).

## What was done

- Pass 1: read all fifteen page images with the OCR beside them; the manifest is `manifest.md`.
  The OCR's printed page number for PDF 617 ("569") is wrong; the page prints 565.
- Pass 2: prose from the OCR checked against zooms; every formula read from zooms at 256–286 dpi,
  with 400–600 dpi for unions (dotted or plain), breves, dot groups and doubtful marks. House style
  follows *90 (`star-90.ptx`): each definition/proposition a titled `paragraphs` with its printed
  star number and id `star-91-prop-91-NNN`; Summary restatements as plain paragraphs with an xref
  to the item; demonstration labels as `\tag{n}`; bracketed citations inside demonstrations as text;
  substitutions as `\frac{new}{old}` after the cited number, inside `\left[ ... \right]` where the
  page prints brackets. References in prose to items of this chapter are xrefs; to other entries
  (*90·1) and to Volume II (*204, *205·68) the printed text with an `XREF` comment.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count: every formula set on its own line is an `md` (198 displays, 382 lines), including
  the displayed lists and definitions in the Summary (PDF 610), the two displayed formulae after
  *91·283 (PDF 615), the five displays in the explanation after *91·241 (PDF 614) and the three
  formulae after *91·504 (PDF 619). Checked page by page against the images.

## Looks wrong in the original (kept as printed)

- PDF 617 (p. 565), *91·34 Dem., first line: begins "*50·62 . *91·27 . ⊃ ⊢ :" with no "⊢ ." before
  it, unlike every other line. Confirmed at 600 dpi.

## Faint or broken marks (sensible reading, commented in the source)

- PDF 614, display after "we have" (explanation of *91·241): a speck between S and the bar of S|R.
- PDF 619, *91·512 Dem. second line: a speck over the first ⊂̇ (confirmed at 490 dpi it is the
  ordinary dotted inclusion).
- PDF 619, *91·513 Dem.: the label "(2)" in "⊢ . (2) . (3) ..." has a damaged closing bracket.
- PDF 622, *91·6 Dem. (2): the point after the second "Pot‘R" is printed low, like a comma; read as
  a point.
- PDF 610: specks to the left of the displays "R_ts = (|R)_* Df." and "R_po = ṡ‘Pot‘R Df."; not
  signs.

## Judgments for the reviewer

- Unions: read one by one at 500–600 dpi. Dotted (relations, `\mathbin{\dot\cup}`): *91·54 (and
  in the Summary and the display on PDF 619), ·21, ·211, ·55 Dem. second line, ·57, ·602 Dem.,
  ·72 Dem. second line, ·75. Plain (classes): *91·22, ·221, ·23, ·231, ·264, ·42, ·421, ·543–·546,
  ·55 Dem. first line, ·72 (statement and first line of Dem.).
- The arrow of `R⃗_ts‘`, `R⃗_st‘`, `R⃖_*‘`, `R⃗_po‘` stands over the letter only; written
  `\overrightarrow{R}_{\mathrm{ts}}` and so on, as *90 does for `\overleftarrow{R}_*`.
- PDF 614: after *91·241 the page repeats the labels "(1)," and "(2)." at the right of two
  displayed formulae; written as `\tag*{(1),}` and `\tag*{(2).}` to keep the punctuation.
- PDF 619: the references "(*91·52)", "(*91·54)", "(*91·55)" beside the three displayed formulae are
  written as text in the display (no xref possible inside mathematics); "and" before the third is
  in the display too.
- PDF 614, *91·231: `R⃗_ts‘I = ι‘I ∪ Pot‘R` with italic capital I; as printed (it follows from
  *91·22 with Q = I, so not an error).
- PDF 620, *91·521 Dem. (1) and (3): `I ↾ C‘R` without a breve (seen at 400 dpi); as printed.
- PDF 623, *91·71 and ·711: `R“μ` without a breve throughout; as printed.
- PDF 610: *91·02 is stated in the Summary without its number; only a comment records it.
- "*91·52·54" in the Summary (PDF 611) is two xrefs, "*91·52" and "·54".
- Continuation lines of demonstrations are aligned with `\qquad`, as in *88 and *90.
- The horizontal rule ending the Summary (PDF 612) is recorded in a comment only.
- Diversity `J` and the null class `Λ` (PDF 611, 622) are written `J`, `\Lambda`; `∼` as `\sim`;
  the printed "=|=" as `\neq`.

## Renumbered divisions

None.

## Conventions to add

- Powers of a relation: `R_{\mathrm{ts}}`, `R_{\mathrm{st}}`, `R_{\mathrm{po}}`, `\mathrm{Pot}\text{‘}R`,
  `\mathrm{Potid}\text{‘}R` (as the List of Definitions writes them); with an arrow over the letter
  only, `\overrightarrow{R}_{\mathrm{ts}}\text{‘}Q`.
- A substitution in a citation bracket: `\left[\text{*91·25} \frac{I}{P}\right]`; two substitutions
  side by side as `\frac{Q,\; S \in \mathrm{Pot}\text{‘}R}{R,\; \phi S}`.
- A label repeated at the right of a displayed formula in prose, with punctuation after it:
  `\tag*{(1),}`.
