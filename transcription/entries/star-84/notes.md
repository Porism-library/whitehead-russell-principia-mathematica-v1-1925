# Notes: *84. Classes of Mutually Exclusive Classes

Printed pages 517–524, PDF 569–576. File `source/entries/star-84.ptx`.

## What was done

- Pass 1: I read the eight pages and their OCR and wrote `manifest.md`. The entry starts with its heading
  on PDF 569 and ends with *84·62 on PDF 576. The rest of 576 is blank apart from show-through, and *85
  starts on PDF 577.
- Pass 2: the prose comes from the OCR, checked against zooms at about 270 dpi. All the mathematics was
  read from zooms at 270 dpi, and I looked at the doubtful signs at 390–500 dpi: *84·33 and *84·341, and
  line (4) of the *84·35 Dem., all on PDF 573. The OCR of the formulas is useless. The layout follows
  *80–*83:
  - a titled `paragraphs` for the Summary (`star-84-summary`), running to the rule on PDF 570;
  - one titled `paragraphs` per definition or proposition (`star-84-prop-84-NNN`), with the printed star
    number as its title. PreTeXt numbers none of them;
  - a citation set on a second line under its proposition becomes a second `mrow`;
  - each proof is `<em>Dem.</em>` followed by an aligned `md` with hand tags `\tag{n}`;
  - the 16 propositions restated in the Summary are plain `p` + `md`, and their printed number is an
    `xref` to the proposition.
- Page comments `<!-- page N (PDF M) -->` mark the start of each page. Page 518 begins inside the
  Summary, and page 523 begins inside the *84·5 Dem. (the comment sits between two `mrow`s).
- The paragraph "The following propositions are concerned with selections …" (PDF 573) is a plain `p`
  at chapter level between *84·28 and *84·3. The paragraph "This proposition is important …" (PDF 571)
  is kept inside the *84·14 block, and the remarks after *84·41, *84·412, *84·5 and *84·521 are kept
  inside their propositions' blocks, as *83 does.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Displays per page, counted against the scan:

| PDF page | displays |
|---|---|
| 569 | 11 |
| 570 | 14 |
| 571 | 13 |
| 572 | 14 |
| 573 | 13 |
| 574 | 11 (the *84·5 Dem. runs onto 575) |
| 575 | 7 (counting the end of the *84·5 Dem.) |
| 576 | 11 |

Here a statement and the citation printed under it count as one display, and so does a whole Dem.

## References

- *81 (several times): an `xref` to `star-81`. *65·01 (Note to *84·21, PDF 572): an `xref` to
  `star-65-prop-65-01`.
- *163·17 (PDF 575) is in Volume II, so it is the printed text with an XREF comment.
- References to this entry's own propositions in the prose are `xref`s. Ranges such as "*84·1—·14" are
  two xrefs joined by `<mdash/>`.
- The star numbers cited inside the demonstrations and in the brackets are kept as text inside the
  mathematics, as in *80–*83.

## Judgments for the reviewer

- **The sign of diversity**: an = with a vertical stroke through it (*84·01, ·1, ·12, ·131, ·25 Dem.,
  ·62, and the prose on PDF 575). I wrote it `\neq`.
- **↿ vs ↾** (PDF 573):
  - "(κ ↿ ε̆)‘x" in *84·33 and "D‘R ↿ ε ↾ κ" in *84·341 have the barb on the left in the first sign
    (`\upharpoonleft`); checked at 500 dpi;
  - every "ε↾κ", "R↾κ", "R↾β", "D↾ε_Δ‘κ" has the barb on the right.
- **Breves**: the ε in "(κ↿ε̆)‘x" (*84·33) has a breve, and so do "R̆‘x" in *84·31–·33 and "R̆‘‘‘κ" with
  the substitution "R̆/R" in *84·54 (`\left[\text{*84·53}\, \frac{\breve{R}}{R}\right]`).
- **Dotted signs**: ⋐ in *84·35 (`\mathrel{\dot\subset}`); ∩̇ in *84·341 ("ε ∩̇ D‘R ↑ κ").
- **Arrows**: in *84·5–·522, "R→‘x", "R→“κ" and "R→↾β" carry the arrow. The R of "R↾β ε Cls → 1" and of
  "R↾κ" has none, as printed. In *84·03 and the *84·13 Dem., "←ε‘Λ" is `\overleftarrow{\in}`.
- **R‘‘‘κ** (*84·53, ·54, the Summary on PDF 570): written `R\text{‘‘‘}\kappa`, after *37.
- **"Cls² excl", "Cls ex² excl", "Cl excl‘γ"**: upright, written with `\mathrm` and thin spaces.
- **Alignment** (`\amp`, `\qquad`) inside the demonstrations follows the page roughly and is
  typographic.

## Faint marks (kept at the sensible reading)

- PDF 573: the body proposition prints "*84 3" with no visible point. I read it as *84·3 (comment in
  the file).
- PDF 573, *84·35 Dem. line (4): a speck over the second R ("R ε 1 → 1"). I read it as a plain R
  (comment in the file).

## Looks wrong in the original

Nothing. The numbering skips *84·27, *84·36 and *84·56–·58; this is as printed, and comments in the file
mark the gaps.

## Unreadable

Nothing.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- **Sign of diversity** (= with a vertical stroke): `\neq`.
- **Classes of mutually exclusive classes**: `\mathrm{Cls}^2\,\mathrm{excl}`,
  `\mathrm{Cls}\,\mathrm{ex}^2\,\mathrm{excl}`, `\mathrm{Cl}\,\mathrm{excl}\text{‘}\gamma`; and
  `1_{\mathrm{Cls}}` (*84·21).
- **Converse membership ε̆**: `\breve{\in}`.
