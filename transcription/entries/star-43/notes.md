# Notes: *43. The Relations of a Relative Product to its Factors

Printed pages 324-326, PDF 376-378. From the heading on PDF 376 to the foot of PDF 378
(PDF 379 is the half-title of Part II).

## What was done

- Pass 1: read the three pages and the OCR; manifest in `manifest.md`.
- Pass 2: `source/entries/star-43.ptx`. Prose from the OCR, checked word by word against
  zooms; every formula read from 260-280 dpi zooms (one 600-dpi zoom, below). The structure
  follows *41 and *42: the Summary is a titled `paragraphs` (`star-43-summary`); each numbered
  definition or proposition after the rule is a `paragraphs` titled with the printed star
  number, `xml:id` `star-43-prop-43-NNN` (44 of them, *43·01 to *43·51); the four
  propositions restated in the Summary are plain paragraphs with the number as text.
  Demonstration labels (1), (2) are `\tag`s. Page comments for 324, 325, 326.
- Displays: PDF 376, 12 (4 in the Summary, *43·01, 7 propositions); PDF 377, 22 statements
  and 3 demonstrations; PDF 378, 8 statements and 3 demonstrations, plus the second line of
  *43·5 inside its display. The file has the same.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added; no figures.

## References

- `*38` (Summary) is an `xref` to `star-38`; "Part II, Section E" an `xref` to
  `part-2-section-e`.
- "*150" (PDF 376) is in Volume II: printed text with an XREF comment.
- "*74·773" (PDF 378) is inside `star-74`, not yet transcribed: printed text with an XREF
  comment.
- Bracketed citations inside the formulas ("[*43·12 . *33·43]", "[Proof as in *43·2]")
  stay as text in the mathematics, as *42 does.

## Judgments for the reviewer

- PDF 378, *43·51 Dem., first line: between "⊃" and "D‘P" the page prints a low comma-like
  mark (zoom at 600 dpi); read as the dot ".", as in the matching line of *43·49. Comment in
  the file.
- PDF 377, *43·2 Dem.: the citation is printed "[*13·195.*34·21]" without space around the
  dot; written "[*13·195 . *34·21]" as elsewhere in the book (typography only).
- PDF 377/378: the barbed signs read by their barb: Q↾α (barb right, `\upharpoonright`) in
  *43·31, ·311, ·312, ·48, ·49, ·5, ·51; β↿R (barb left, `\upharpoonleft`) in *43·481, ·491,
  ·5, ·51.
- The sum sign is dotted (ṡ, `\dot{s}`) in *43·42, ·421, ·43 and undotted (s) in *43·49,
  ·491, ·51, as printed.
- *43·4 prints R without a breve; *43·401 and *43·411 with one.
- The *38 relations "R|" and "|R" are written with the plain bar `|`, like the relative
  product, as *38 does; the double bar is `\Vert` (conventions.md).
- Alignment of the demonstrations follows the page roughly (`\amp` at the column where the
  continuation lines begin).

## Looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None needed; the entry used only choices already in `transcription/conventions.md` and the
house style of *41/*42 (`paragraphs` titled with the star number).
