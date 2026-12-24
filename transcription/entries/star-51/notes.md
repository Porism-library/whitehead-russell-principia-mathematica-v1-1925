# Notes: *51. Unit Classes (star-51)

Printed pages 340–346, PDF 392–398.

## What was done

- Pass 1: read every page image with the OCR from `./scan pagetext 392 398`; line positions from
  `./scan lines`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images. All mathematics was read from
  260–280 dpi zooms of every proposition and demonstration (in `zoom/`), and from 400–600 dpi zooms
  where a mark was in doubt. Structure and notation follow the house style of *50: a titled
  `paragraphs` for each star number, `xml:id` `star-51-prop-51-NNN`, the Dem. as `<em>Dem.</em>`
  followed by an aligned `md`, hand tags (1), (2), (3), and citations in brackets written as
  `\text{[*NN·NN]}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan, with the enunciation and the Dem. counted
  separately. PDF 392: 7; 393: 18; 394: 11 (including the centred "Socrates is a man .≡. …"
  line); 395: 15; 396: 15; 397: 8; 398: 12. The file has the same counts.

## Looks wrong in the original (kept as printed)

Nothing.

## Faint marks (sensible reading kept, comment in the file)

- PDF 395, text after *51·232: "… whose only members are x and 'y." A small stray mark (broken
  type or a speck) stands before the y. Transcribed as "x and y".
- PDF 395, *51·235 enunciation: "z ε α· φz". The dot after α has a faint speck above it, seen at
  600 dpi. Read as a single dot, which matches the same expression in the Dem.
- PDF 396, *51·4 Dem. line 3: the citation "[*51·11.*20·33]" has a damaged last figure. Read as
  *51·11.

## Judgments for the reviewer

- PDF 397, *51·42 Dem.: the bound variable in "a = x . v . a = y : ≡_a : …" is italic Latin *a*
  (closed bowl, hooked top, tail), not α. Checked at 464 dpi against the α of the enunciations.
- PDF 398, *51·52: the breve is on the second ι of "α = ι‘ῐ‘α", and the numerator of the
  substitution fraction is ῐ‘α (its ι is badly formed but carries the breve). In *51·511 the breve
  is on the first ι, "ῐ‘ι‘x".
- The substitution citations "[*51·51 ι‘x/α . *20·2]" and "[*51·51 ῐ‘α/x . *14·21·18]" (PDF 398)
  are written `\left[\text{*51·51} \dfrac{…}{…} \mathpunct{.} \text{*20·2}\right]`, as *50·41 does.
- The centred line on PDF 394, "Socrates is a man .≡. the class of terms identical with Socrates is
  included / in the class of men.", is set as a two-row display of `\text` with the dot groups in
  mathematics. The line break follows the page.
- Several enunciations that carry their citation on a second printed line (*51·141, *51·233,
  *51·237, *51·43) are two-row displays.
- Following *50, a closing line of a Dem. such as "⊢ . (1) . (2) . ⊃ ⊢ . Prop" ends with `\amp`,
  and the head lines "⊢ . *20·31 . *51·15 . ⊃" do the same.
- The footnote's "vol. I." is a small-capital roman numeral. Written "vol. i." in lower case, as
  other entries write "Vol. xix.". The article title is `articletitle` (the page prints it in
  quotation marks) and the journal is `pubtitle`.
- E! (upright E) is written `E!\,`, following conventions.md ("Write: `E!`"). *50 writes it `E !`.

## References

- "(*51·2)" (PDF 394), "*51·36 is frequently used" (PDF 396) and "lemmas for *51·43" (PDF 397) are
  `xref`s to `star-51-prop-51-2`, `-36` and `-43`.
- "(*83·71)" (PDF 393) is a proposition in star-83, so it is written as printed with an XREF comment.
- Citations inside demonstrations (in the mathematics) stay as printed text, as in the other entries.

## Renumbered divisions

None.

## Conventions to add

- The converse of ι is `\breve{\iota}` (already used in the introduction). The breve sits over the ι
  only, never over the inverted comma.
- `x \sim\in \alpha` for "x ∼ε α". Most entries write it this way; a few write `x \sim \in`.

## Unreadable

Nothing.
