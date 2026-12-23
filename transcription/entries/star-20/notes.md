# Notes: *20. General Theory of Classes (star-20)

PDF 239–251 (printed pages 187–199). Transcribed into `source/entries/star-20.ptx`.
`./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: read every page image with the OCR beside it; manifest in `manifest.md`. The OCR
  of pages 242–250 is badly scrambled (much of it is reported "sideways"), so all
  mathematics and every proof was read from zooms; the OCR served only for prose.
- Pass 2: prose checked against the page images; formulas read from zooms at 270–330 dpi,
  single places at 400–600 dpi (zooms in `zoom/`). Built in the house style of *13/*14:
  summary as a titled `paragraphs`; each proposition after the rule a titled `paragraphs`
  with the printed number as title and id `star-20-prop-20-NNN`; each proof
  `<em>Dem.</em>` and an `md` with one `mrow` per printed line, citation labels in the
  left column (`\text{[*10·281]} \amp …`), proof labels `\tag{n}`; citations inside
  proofs stay text in the mathematics.
- Pass 3: whole-book validation clean.

## Differences from *13/*14's house style (for the reviewer)

- **Single-line propositions are `md`, not `<m>` in a `<p>`.** The standing rule says a
  formula set on its own line is a display; *13 and *14 used `<m>` for one-line
  propositions. I followed the standing rule; if the book wants one style for all star
  chapters, one of the two should be changed.
- The summary's restatements follow *14: a `<p>` with the printed number, then the `md`.

## References

- Own entry: all xrefs to `star-20-prop-20-*` (including runs like *20·53·54, *20·2·21·22,
  *20·5—·59, *20·1—·43, *20·701·702·703, *20·8·81, written as adjacent xrefs).
- *14 (PDF 239, 240): xref to `star-14`. *14·01 (PDF 246, 248), *14·13 (PDF 245, "the note
  to *14·13"): xrefs to `star-14-prop-14-01`, `star-14-prop-14-13`.
- *13·01, *13·12, *13·15·16·17, *13·191, *13·195, *13·3: xrefs into star-13.
- *12·1, *12·11: xrefs into star-12. *11·07: `star-11-prop-11-07`.
- *10 (chapter), *10·01, *10·1, ·11, ·12, ·121, ·122, ·13, ·14: xrefs into star-10.
- Printed words with XREF comments: *21 (PDF 242; star-21 still a placeholder), *9 and
  *9·131 (PDF 248; star-9 placeholder), *63 and *63·11 (PDF 250; not in this volume).
- For other entries (not mine to edit): any XREF comment pointing at *20·NN can now be an
  xref to `star-20-prop-20-NN`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 243, *20·111 Dem., line (1): "f{ẑ(φ ! x)} . ≡ . g{ẑ(φ ! x)}" — x where the
  proposition has ẑ(φ ! z) (464 dpi).
- PDF 250, *20·703 Dem., line (2): right side "g ! {φ ! ẑ, ψ ! ẑ}" rather than
  "g ! {ẑ(φ ! z), ẑ(ψ ! z)}".

## Faint or broken marks read at their sensible reading (comment in the source)

- PDF 246, *20·42: a small dot over the membership ε (600 dpi); no dotted ε exists in the
  book; read as ε.
- PDF 247, *20·53 Dem., last line: the ⊃ before ⊢ has a stray bar in its bowl (looks
  like ∍); read as ⊃.
- PDF 249, *20·632 Dem.: the point of *10·122 is faint (600 dpi); read *10·122.
- PDF 250, *20·703 Dem., line before (3): no comma visible between χ and θ under ≡;
  written ≡_{χ, θ} as in line (1).
- PDF 250, *20·703 Dem., line before (2): the closing colon's upper dot is faint; read ":".

## Judgments for the reviewer

- PDF 240: in "small Greek letters (other than ε, ι, π, φ, ψ, χ, θ)" the first letter is
  the Greek letter epsilon itself, named as a letter, so it is `\epsilon`, not the
  membership `\in` (comment in source).
- PDF 239: the Section C heading is a plain `p` ("Section C. Classes and Relations") with
  id `star-20-section-c-heading`, since PreTeXt has no element for a part's section
  heading inside a chapter.
- PDF 248: "We need further ⊢ . (∃α) . ẑ(ψz) = α." — the page sets the formula to the
  right on the same line as the words; written as a display, parallel to "In practice we
  also need" just above.
- PDF 248–249: *20·62, ·631, ·632, ·633 are propositions stated in words; kept as titled
  `paragraphs` like the others (not `theorem`), for uniformity with the star chapters.
- PDF 251: the quoted formula "“φa ∨ ∼φa . ψa ∨ ∼ψa”" is centred on its own line, so it is
  an `md`; the quotation marks can only be written inside it, as `\text{“}`…`\text{”}`.
- PDF 251: "the two “a’s.”" written `<q><m>a</m>'s.</q>`.
- The old not-equal (= with vertical stroke), PDF 251, is `\neq`, as *13 and *14 did.

## Conventions to add

- Epsilon named as a letter (not membership): `\epsilon`.
- Quotation marks around a displayed formula: `\text{“}…\text{”}` inside the `md`.
- Old not-equal: `\neq` (already used by *13, *14; not yet in conventions.md).

## Unreadable

Nothing.
