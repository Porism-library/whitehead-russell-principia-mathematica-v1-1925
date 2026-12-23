# Notes: *25 (printed pp. 228–230, PDF 280–282)

## What was done

- Pass 1: read the three pages, wrote `manifest.md`. The entry runs from its heading at the
  top of PDF 280 to *25·63 on PDF 282; nothing else shares these pages (Section D begins on
  PDF 283).
- Pass 2: wrote `source/entries/star-25.ptx`, laid out like *24: the summary is a titled
  `paragraphs` (`star-25-summary`); each of the 73 definitions and propositions is a
  `paragraphs` titled with its printed star number (`star-25-prop-25-NNN`), holding one
  `md`. The summary's prose was checked against a zoom; every formula was read from 300-dpi
  zooms, and from 450–600-dpi zooms wherever a dot was in doubt.
- Display count: PDF 280 has 17 (3 Df + 14), PDF 281 has 36, PDF 282 has 20; the file has
  73 `md`, two of them with two `mrow`s (*25·48, *25·491, each printed on two lines).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- The five mentions of *24 in the summary are `xref`s to the entry `star-24`.
- The number has no proofs, so it cites no propositions.

## What looks wrong in the original (kept as printed)

- PDF 280, *25·14: the final V has no dot (`R = V`), where the relation's V̇ is meant.
  Checked at 600 dpi.
- PDF 280, *25·141: `V̇ ⊂̇ R . ≡ . V = R`: the second V has no dot. Checked at 600 dpi.
- PDF 281, *25·31: `−̇R ∪̇ S = V`: no dot. Checked at 600 dpi.
  Each of these is written undotted `V` with an "As printed" comment.
- PDF 282, *25·571: the label is printed "*25·571.." (two points after the number). The title
  is `*25·571`; the second point is recorded in the `Original` comment.

## Marks kept at their sensible reading

- PDF 282, *25·63: a detached speck above and right of the second κ (`R ε κ`). It is not part
  of the formula. There is a comment on it in the file.

## Judgments for the reviewer

- **Dotted V.** conventions.md writes the relation's V̇ as `\dot{V}`, and I used that.
  *24 writes the class V as `\mathrm{V}`, and *22 and the list of definitions write
  `\dot{\mathrm{V}}`, so the book is not consistent. The three undotted misprints are written
  as plain `V`, so that the only visible difference from `\dot{V}` is the dot. If the book
  settles on upright `\dot{\mathrm{V}}`, change all of them together (undotted ones to
  `\mathrm{V}`).
- **∃ signs.** In *25·03 and *25·5, `(∃x, y)` has an undotted ∃ while the `∃̇ ! R` before it is
  dotted. Both were checked on the zooms (PDF 280, 282), and both are kept.
- **−̇ as prefix and as binary sign.** As in *23, `\dot{-}` is used for the complement
  (−̇R) and `\mathbin{\dot{-}}` for the difference (R −̇ S).
- **Two-line displays** (*25·48 on PDF 281, *25·491 on PDF 282): the second line, set to the
  right in print, is indented with `\qquad`s in an aligned `md`.
- *25·431 and *25·44 (PDF 281) have the same left side, `(P ∪̇ R) ∩̇ (Q ∪̇ −̇R)`, and *25·432's
  left side is `(P −̇ R) ∪̇ (Q ∩̇ R)`. All three were checked at 450 dpi and match the page.
- *25·103 (PDF 280): the right side is `x̂ŷ φ(x, y) = Λ̇` with no `∼` inside the abstract.
  That is what the page prints, and it matches *24·103.

## Renumbered divisions

None.

## Conventions to add

- The relation's universal V̇: `\dot{V}` (conventions) or `\dot{\mathrm{V}}` (*22, list of
  definitions), and the class V: `\mathrm{V}` (*24). One upright form is needed for all of
  them. See the judgment above.
- Prefix complement `\dot{-} R`, binary difference `R \mathbin{\dot{-}} S`. This is *23's
  practice, but conventions.md does not record it.
- Non-membership `\sim\in` (*24's practice).
