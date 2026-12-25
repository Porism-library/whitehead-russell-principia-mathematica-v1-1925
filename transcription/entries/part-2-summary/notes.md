# Notes: Summary of Part II (part-2-summary)

PDF 381–382, printed pages 329–330.

## What was done
- Pass 1: read both page images with the OCR text; manifest written. The entry is six paragraphs
  of prose with inline symbols only: no displays, footnotes, figures or numbered items.
- Pass 2: prose from the OCR, checked line by line against the page images; every inline symbol
  read on zooms (p381a, p381b, p382a, p382b). Page comments at page 329 (PDF 381) and page 330
  (PDF 382, inside the paragraph on Section C, where the page turns).
- Pass 3: `./scan validate` clean; every reference has its target.

## OCR errors corrected (the page is right)
- PDF 381: "wnit" → *unit*; "ze." / "2.e." / "@.e." → *i.e.*; "is  is not identical with 2" →
  "is *x* is not identical with *x*"; "‘x", "¢‘a" → *t*‘*x*; "#" → *x*.
- PDF 382: "Schréder" → Schröder; "8", "£" → β; "«" → κ; "zea" → *x* ε α; "e-selector" →
  ε-selector; "considered.in" (a speck) → "considered in"; "relations," → "relations." (the page
  prints a full stop); "also In" → "also in".

## Judgments for the reviewer
- PDF 381: the small capitals "THE" opening the first paragraph are written "The".
- PDF 381: "Introduction, Chapter III" is an `xref` to `intro-ch3`; "pp. 76 to 79" is an `xref`
  to `intro-ch3-classes` (the "Classes" paragraphs of that chapter, which hold pp. 76–79; no
  smaller element covers the whole range).
- References to Part I and Part II are `xref`s to the parts `part-1`, `part-2`; to Sections A–E
  of this Part, `xref`s to `part-2-section-a` … `part-2-section-e` ("Sections C, D, E" as three
  links on the letters).
- Parts III and IV (Volume II) and Part V (Volume III, "probably" in the comment) are outside the
  book: printed text with an `XREF` comment.
- PDF 382: "Schröder-" / "Bernstein" is split at a line end; kept as "Schröder-Bernstein", a
  hyphenated compound of two names.
- PDF 382: "ε-selector": the ε is the membership epsilon, written `\in` per the conventions, so
  the output shows "∈-selector". A reviewer may prefer `\epsilon` here as a name; I followed
  the convention.
- PDF 382: "for example" follows an em dash (`<mdash/>`).

## Renumbered divisions
None.

## Conventions to add
None.

## Looks wrong in the original
Nothing.
