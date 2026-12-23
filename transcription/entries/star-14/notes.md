# Notes: *14. Descriptions (star-14)

PDF 225–238 (printed pages 173–186). Transcribed into `source/entries/star-14.ptx`.
`./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose read from the page images, checked against the OCR; all mathematics read
  from zooms (four or five bands a page at 210–270 dpi, single lines at 400–600 dpi where a
  dot group or speck needed settling). Zooms are in `zoom/`.
- Pass 3: whole-book validation clean.
- The layout follows the transcribed *11 and *13: the summary is a titled `paragraphs`; each
  proposition is a titled `paragraphs` with the printed star number as title and the id
  `star-14-prop-14-NNN`; a one-line proposition is an `<m>` in a `<p>`, as in *13; a
  proposition of two or more lines, every proof ("Dem.") and every centred formula in the
  prose is an `<md>` with one `mrow` per printed line; proof labels (1), (2) are `\tag{n}`;
  citations inside proofs ([*13·195] and so on) stay text inside the mathematics, as in *13.

## References

- To own entry: all are xrefs (*14·113, *14·14·142·144, *14·111, *14·03, *14·123·124,
  *14·122, *14·241, *14·242, *14·11, *14·3, *14·31, *14·34, *14·21, *14·1).
- "p. 174" (PDF 228, after *14·112) is an xref with the printed words to
  `star-14-scope-convention`, the paragraph after *14·03 on page 174 that states the
  convention.
- "Chapter III" of the Introduction (PDF 225, 234): xref to `intro-ch3`.
- *13·16 (PDF 230): xref to `star-13-prop-13-16`. *10·5 (PDF 234, twice), *10·23
  (PDF 236): xrefs into star-10. *12·1 (PDF 237): xref to `star-12-prop-12-1`.
  *1—*11 (PDF 236): xrefs to the chapters `star-1` and `star-11`.
- Printed words with XREF comments (targets still placeholders): *55 and *56 (PDF 229),
  *3·26 (PDF 234, twice).
- For other entries (not mine to edit): `star-13.ptx` line ~329 has "*14<!-- XREF -->",
  which can now be an xref to `star-14`; `list-of-definitions.ptx` has XREF comments for
  14·01–14·04, whose targets are now `star-14-prop-14-01` … `-04`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 228, *14·111, Dem., line headed [*11·55]: "(∃b, c) : φx . ≡x . x = c : ψx . ≡x .
  x = b : f(b, c)": b and c are the reverse of the preceding lines and of the proposition.
- PDF 237, *14·31, Dem., lines (2) and (3): "p v [(℩x)(φx)] χ(℩x)(φx)" with no dot after
  the scope bracket (line (1) and the proposition have one).
- PDF 233 vs PDF 227: *14·204 is printed "⊢ :. E!(℩x)(φx) . ≡ : (∃b) . (℩x)(φx) = b" in
  its place, but "⊢ : E!(℩x)(φx) . ≡ . (∃b) . (℩x)(φx) = b" in the summary. Both kept.

## Faint or broken marks read at their sensible reading (comment in the source)

- PDF 229, *14·123, third line: "φ(z; w)", read as "φ(z, w)".
- PDF 229, *14·124 Dem. (1): a speck over the φ of φ(x, y).
- PDF 230, *14·124 Dem. (6): a speck beside the dot before ≡_{z,w}.
- PDF 230, *14·131 Dem.: a speck after the closing ":." of the [*14·13] line.
- PDF 231, *14·142 Dem., second line: a speck beside the dot after ≡_x.
- PDF 231, *14·15: the dot after the last ≡ has a raised speck to its upper left (it can
  look like a slanting colon); read as one dot, matching the dot before ≡. This is the one
  mark a reviewer may want to look at, since a colon would change the grouping, though the
  structure ". ≡ ." is what the formula requires.
- PDF 234, *14·24 Dem., first line: a small dot touches ⊢ before ":."; read as ":.".
- PDF 237, *14·3 Dem.: a speck beside the dot in "(2) . (3)".
- PDF 237: a stroke through the t of "the" in "without the explicit introduction" (print
  damage; the word is "the").

## Judgments for the reviewer

- PDF 235, *14·27 Dem. (1): "φx . ≡ . x = b" and "ψx . ≡ . x = b" are printed with no
  subscript under ≡ (checked at 600 dpi); kept so.
- *14·25, *14·26, *14·27 print "φx ⊃x ψx" and "φx ≡x ψx" without dots round the sign; kept.
- PDF 225 summary, "This may be either … or …", and PDF 226 "will mean … i.e. …", PDF 234
  "i.e.": the marginal words are written inside the display as `\text{or}`,
  `\text{will mean}`, `\textit{i.e.}` in an aligned `md`, since the page sets them in the
  left margin of the display lines.
- PDF 236–237: the paragraph "The purpose of the following propositions …" runs on past
  its display "[(℩x)(φx)] . f{χ(℩x)(φx)}." onto page 185 ("This is proved in the following
  proposition."), which begins flush left without indent; kept as one paragraph.
- Single-line propositions are `<m>` in a `<p>` (the house style of *11 and *13), not `<md>`.
  If the reviewers want the standing display rule applied to proposition lines too, it
  should be done for all the star chapters together.
- The proposition restated in the summary (*14·01–·04 and others) are plain paragraphs with
  no id; the ids go to the propositions in their place after the rule, as in *13.

## Conventions to add

- `E!` is written `E!` per conventions.md; the List of Definitions writes
  `\mathrm{E}\,!\,`. The book may want one form.
- The old not-equal (= with a vertical stroke), PDF 225, is `\neq`, as *13 did.

## Unreadable

Nothing.
