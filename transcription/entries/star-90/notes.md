# Notes: *90. On the Ancestral Relation (star-90)

Printed pages 549–557, PDF 601–609. Written in `source/entries/star-90.ptx`. Nothing else in the
book was changed (no macros added to `main.ptx`).

## What was done

- Pass 1: read all nine page images; the manifest is `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every formula read from zooms
  (270–300 dpi, 500–600 dpi for dot groups, breves and the substitution on PDF 605). House style
  follows *88 (`star-88.ptx`): each proposition a titled `paragraphs` with its printed star number
  and id `star-90-prop-90-NNN`; Summary restatements as plain paragraphs with an xref to the item;
  demonstration labels as `\tag{n}`; bracketed references inside demonstrations as text.
  References in prose to items of this chapter are xrefs; to other chapters (*50·64·65, *211) the
  printed text with an `XREF` comment.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count: each printed formula line is an `mrow` of a display; the one displayed condition
  inside prose (after *90·23, PDF 606) and the one in the explanation after *90·31 (PDF 607) are
  `md`s too.

## Looks wrong in the original (kept as printed)

- PDF 605 (p. 553), *90·17 Dem., third line: the substitution is printed
  `*90·163·1 (←R‘x / μ)`: arrow over R, no star, where `←R_*‘x` is meant. Confirmed at 600 dpi.
- PDF 607 (p. 555), *90·32: the proposition line itself carries a label "(2)" at the right
  margin (its demonstration has its own (1) and (2)). Kept as `\tag{2}`.
- PDF 606 (p. 554), the displayed definition of a section after *90·23 prints `R“α ⊂ α` with no
  breve, although *90·23 has `R̆“α ⊂ α`. Confirmed at 500 dpi; perhaps intended (sections as
  defined later), so not called an error.

## Faint or misplaced marks (sensible reading, commented in the source)

- PDF 601, Summary *90·14: the star of the third `R_*` is broken; read as `R_*` (whole at *90·14, PDF 603).
- PDF 601, Summary *90·32: the last bar in `R_* | R` is faint; whole on PDF 607.
- PDF 607: a small mark after the label (2) of *90·31's Dem. at the right margin; a speck.
- PDF 607, *90·32 Dem. first line: a speck between `I` and the half-arrow.
- PDF 608, *90·341: in the second term the star of `R̆_*` is printed raised, not as a subscript;
  written as a subscript.

## Judgments for the reviewer

- PDF 602, *90·111: the dot group after `x ∈ C‘R` is four dots (`::`), seen at 600 dpi, though
  `:.` would be expected from the bracketing. Kept as printed.
- PDF 602, *90·102 Dem., second line: `⊃ . y ∈ μ` has no subscript μ (unlike the proposition).
  As printed.
- PDF 603, *90·132 Dem.: `R“μ` has no breve in the line `y(R̆)_* x . ≡ : ...`; as printed.
- PDF 604/605: the arrow of `←R_*‘x` stands over the R only; written `\overleftarrow{R}_*`.
- Union of relations is printed with a dot inside (∪̇) in *90·31, ·311, ·32 (and Summary);
  written `\mathbin{\dot\cup}`. Unions of classes (*90·27, ·33, ·331, ·34, ·341, ·41) are plain.
- Substitution notation (a fraction after the cited number, PDF 602, 603, 605, 607, 608) is
  written `\text{*90·111} \frac{\hat{z}(\phi z)}{\mu}`; the double substitution in *90·4 as
  `\frac{R_*,\; xR_*z}{R,\; \phi z}`.
- Alignment of continuation lines in demonstrations is approximated with `\qquad`, as in *88.
- The horizontal rule after the Summary (PDF 601) is recorded in a comment only.

## Renumbered divisions

None.

## Conventions to add

- Ancestral relation: `R_*` (subscript `*`), `\breve{R}_*`, `(R_*)_*`, `R_*^2`; arrow over the
  letter only, `\overleftarrow{R}_*\text{‘}x`.
- Relation union with a dot: `\mathbin{\dot\cup}` (the conventions list `\dot\cup`; `\mathbin`
  added for spacing).
- Substitution in a demonstration: `\frac{new}{old}` directly after the cited star number,
  several substitutions separated by `,\;` in numerator and denominator.
