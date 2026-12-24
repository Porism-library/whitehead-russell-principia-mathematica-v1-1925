# Notes: *55. Ordinal Couples (star-55)

PDF pages 418-428 (printed 366-376). The entry begins with the heading at the top of PDF 418
and ends with *55·64 at the foot of PDF 428; *56 begins on PDF 429.

## What was done

- Pass 1: read every page image beside `./scan pagetext 418 428`; manifest in `manifest.md`.
  The OCR of the formulas is unusable (and PDF 419, 422, 424-428 are partly read as "set
  sideways" noise), so every formula and much of the prose of PDF 419 was read from zooms.
- Pass 2: prose from the OCR checked against the page; every formula read from zooms at
  263-286 dpi, with 400-600 dpi for doubtful marks. Followed `transcription/conventions.md` and the
  house style of `star-52.ptx` to `star-54.ptx`: the Summary as a titled `paragraphs`; each
  numbered proposition a `paragraphs` titled with its printed star number
  (`star-55-prop-55-NNN`); the Summary's restated propositions as plain paragraphs with the
  number in the text; proof references as `\text{[*NN·NN]}`; line labels as `\tag{n}`;
  demonstrations aligned on the main sign with `\amp`.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays per page (statement and demonstration each one display): PDF 418: 4; 419: 6;
  420: 18; 421: 14; 422: 15 (with the end of *55·224's demonstration, which continues the display
  begun on 421); 423: 16; 424: 13; 425: 6; 426: 8 (with the start of *55·53's demonstration);
  427: 11 (with the end of it); 428: 11. The file has the same.

## Cross-references

- Whole entries: *38, *43 (twice) are `xref`s to `star-38`, `star-43`.
- Inside this entry: *55·122, *55·3—·51, *55·51, *55·42, *55·583, *55·61, *55·13 in the prose are
  `xref`s with custom text.
- Inside other entries (printed text plus `<!-- XREF: ... -->`, as the job's rule 4 asks, though
  these targets already exist): *40·7 (PDF 418), *54·22, *51·31, *51·4, *54·4 (PDF 419), *51·2,
  *51·31, *51·23 (PDF 423), *51·232, *51·234, *51·235 (PDF 424), *51·41, *51·43 (PDF 425), *54·4
  (PDF 426). *113·142 (PDF 422) is in Volume II.
- References inside demonstrations and in the brackets are plain text, as in the other entries.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 423, *55·34 Dem.: ends "≡ : zRw . ≡_{z,w} . z (x↓y) w :. ⊃ ⊢ . Prop" without a final step
  to R = x↓y (compare *55·16, which adds [*21·43]). Kept.
- PDF 425, last line: "The above proposition is the analogue of *51·43" has no full stop. Kept,
  with a comment.

## Faint marks (sensible reading, comment or note only)

- PDF 426, *55·5, second line of the enunciation: the x of "R = x↓y" is a damaged letter; read as
  x (comment in the file).
- PDF 423, *55·31 Dem., line (1): a speck before "≡"; ignored.
- PDF 425, *55·43 Dem., line [*13·172]: a brown speck before "⊃"; ignored.

## Judgments for the reviewer

- The ordinal couple sign (a heavy down arrow) is `\downarrow`, as the List of Definitions
  and Appendix C already write it.
- The relational sum is printed in this entry as a cup with the dot *inside* the bowl (600 dpi,
  PDF 424, *55·35); it is the dotted ∪̇ of conventions.md, written `\mathbin{\dot\cup}`, as
  *54 does. The class sum ι‘x ∪ ι‘y is undotted throughout.
- Relative difference "∸" (PDF 424, *55·35, ·36; PDF 426, *55·5) written `\mathbin{\dot{-}}`
  (conventions.md lists `\dot{-}`).
- The double inverted comma printed under ↓ (PDF 418: α ↓ y, α ↓ “β with „ below) written
  `\alpha \underset{\text{„}}{\downarrow} y`, following star-38.
- *55·161 and *55·17 (PDF 420, 421): ι with a breve over it, `\breve{\iota}` (the converse of ι,
  as in *51). *55·17's arrows over D and the reversed D are left arrows:
  `\overleftarrow{\mathrm{D}}`, `\overleftarrow{\convdom}`.
- *55·24, ·241 (PDF 422): the dotted s, `\dot{s}`.
- *55·292 (PDF 423): "α̂ŷ (α = ι‘x ∪ ι‘y)" written `\hat{\alpha} \hat{y}`.
- The substitution brackets of *55·573 and *55·583 (PDF 427) written
  `\left[\text{*55·572} \dfrac{\breve{S}}{S}\right]`, as *54 writes its substitutions.
- The breves over R in *55·54 Dem. (PDF 427) and over S in *55·573-·583, *55·6, ·61, ·621 and the
  prose of PDF 428 were each checked on a zoom; *55·583 prints "E ! S‘y" without a breve (the
  substitution of S̆ for S in *55·582), and *55·62 prints S‘z, S‘w without one.
- Each ⊂ of a relation carries the dot inside (`\mathrel{\dot\subset}`); each ∩, Λ and ∃ between
  relations carries its dot. In *55·232, ·233 (PDF 419, 422) the ∃!, ∩ and Λ are between classes
  and undotted.
- Line breaks of long displays follow the page; continuation lines are indented with `\qquad`.
  Typographic only.

## Renumbered divisions

None.

## Conventions to add

- The relational sum ∪̇ may be printed with its dot inside the cup (as ⊂̇ is); it is still
  `\mathbin{\dot\cup}`.
- Relative difference ∸ as `\mathbin{\dot{-}}`.
- Ordinal couple x ↓ y as `x \downarrow y`; the double inverted comma under the sign as
  `\underset{\text{„}}{\downarrow}`.

## Unreadable

Nothing.
