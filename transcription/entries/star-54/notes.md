# Notes: *54. Cardinal Couples (star-54)

PDF pages 411-417 (printed 359-365). The entry begins with the heading at the top of PDF 411
and ends with the remark after *54·6 on PDF 417; the rest of PDF 417 is blank, and *55 begins
on PDF 418.

## What was done

- Pass 1: read every page image beside `./scan pagetext 411 417`; manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and checked against the page; every formula read from
  zooms (270-280 dpi for each block, 600-900 dpi for doubtful marks). Followed
  `transcription/conventions.md` and the house style of `star-52.ptx` / `star-53.ptx`: summary
  as a titled `paragraphs`, each numbered proposition a `paragraphs` titled with its printed
  star number (`star-54-prop-54-NNN`), the Summary's restated propositions as plain
  paragraphs, proof references as `\text{[*NN·NN]}`, line labels as `\tag{n}`.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays: PDF 411 has 7, 412 has 14, 413 has 7, 414 has 9, 415 has 14, 416 has 6, 417 has 2;
  the file has the same.

## Cross-references

- "(*55 and *56)" (PDF 411) and "*51" (PDF 412): `xref` to `star-55`, `star-56`, `star-51`,
  with the printed words as custom text.
- "(*54·1·101·102)" (PDF 411): three `xref`s, to `star-54-prop-54-1`, `-101`, `-102`, link text
  "*54·1", "·101", "·102".
- *163·42 (PDF 414), *104·43 (PDF 416), *113·148 (PDF 417): in Volume II, not in this book;
  printed text with `<!-- XREF: ... -->`.
- References inside demonstrations are plain text, as in the other entries.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 413, *54·4 Dem.: "⊢ . (1) . (4) . *34·8 . ⊃" — the page clearly prints *34·8 (900 dpi);
  *3·48, cited two lines above, may have been meant. Kept.
- PDF 413, *54·41 Dem.: "[11·11·35]" printed without the star. Kept.
- PDF 413, *54·41 Dem., line (3): ":. β ⊂ α : β = Λ ..." has no ⊃ after "β ⊂ α" (compare the
  enunciation). Kept.
- PDF 414, *54·441 Dem.: ends without ". ⊃ ⊢ . Prop". Kept.
- PDF 415, *54·443: "z; w ∈ ι‘x ∪ ι‘y" — a semicolon is clearly printed (600 dpi) where every
  other place has a comma. Kept, with a comment.

## Faint marks (sensible reading, comment in the file)

- PDF 413, *54·411: a faint speck above and right of the second ∪ in "0 ∪ 1 ∪ 2"; read as plain
  ∪ (a sum of classes; ∪̇ would be a sum of relations).
- PDF 413, *54·4 Dem.: the point after "(2)" in "⊢ . (2) . (3) . *3·48" sits low like a comma;
  read as a point.

## Judgments for the reviewer

- The relation sign printed as "=" with a vertical stroke is `\neq` (book practice in *52/*53).
- `ι‘x ↑ ι‘y` in the Summary (PDF 411) written `\uparrow`, as *53 does.
- "*52·46·1" (PDF 412, *54·25 Dem., first line) read as printed: the zoom shows *52·46·1.
- Alignment within demonstrations follows the page approximately (aligned on the main ≡ or ⊃
  sign); continuation lines are indented with `\qquad`. Typographic only.
- The substitution bracket in *54·3 Dem. (PDF 413) written
  `\left[\text{*51·22}\, \dfrac{\iota\text{‘}y, \alpha}{\alpha, \beta}\right]`; the substitutions in
  *54·5 Dem. (PDF 415), `*54·26 (z,z / x,y)` and `(3) (w / z)`, as `\dfrac`.

## Renumbered divisions

None.

## Conventions to add

None needed beyond those already in use in *52 and *53 (`\neq`, `\sim\in`, `\uparrow` for the
ordinal couple sign).

## Unreadable

Nothing.
