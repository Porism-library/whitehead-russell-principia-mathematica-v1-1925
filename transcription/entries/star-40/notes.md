# Notes: *40. Products and Sums of Classes of Classes (PDF 356-366, printed 304-314)

## What was done

- Pass 1: read the eleven page images with the OCR text beside them; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/star-40.ptx`. Prose from the OCR, checked against zooms at
  about 265-280 dpi; every formula read from those zooms, with 430-600 dpi zooms for the
  dotted ∃ of *40·69 (PDF 365), the broken suffix in *40·8 (PDF 366), the word "hereditary"
  (PDF 366) and *40·53 (PDF 363). House style of `star-37.ptx` and `star-38.ptx`: the
  Summary is one titled `paragraphs` (`star-40-summary`), with the propositions it restates
  as plain paragraphs; each numbered definition or proposition after the rule on PDF 357 is
  a titled `paragraphs` (`star-40-prop-40-NNN`); each demonstration is an italic *Dem.*
  followed by one aligned `md`, with `\tag{1}` and so on.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 65 numbered items (*40·01 to *40·81, all the pages print), 130 displays, counted
page by page against the scan: 9, 15, 10, 10, 14, 12, 11, 13, 13, 7, 6 (PDF 356 to 366).
11 page comments. No footnotes, no figures, no macros added.

## References

- Within the entry, as `xref`s with the printed text: *40·4, *40·5 (Summary, PDF 357);
  *40·57 (PDF 362); *40·5, *40·69 (PDF 363); *40·63·64 and *40·65 (PDF 364, written as two
  xrefs "*40·63" + "·64"); *40·5, *40·67 (PDF 365); *40·8·81 (PDF 366, two xrefs "*40·8" +
  "·81").
- "(Part II, Section E)" (PDF 366): `xref` with the printed words to the entry
  `part-2-section-e`.
- Into other entries of this book, printed text with an `XREF` comment: *22·6 (PDF 359,
  star-22), *84·44 (PDF 363, star-84), *94·402 (PDF 363, star-94), *37·264 (PDF 365, star-37).
- Into Volume II, printed text with an `XREF` comment: *215·25 (PDF 360), *216·51 (PDF 361),
  *204·63 (PDF 364), *206·2 and *211·56 (PDF 365).
- "(explained above)" in the first sentence (PDF 356) points to the introduction of
  Section E (entry part-1-section-e); there is no printed page number, so it is a comment.
- The bracketed references inside formulas are math text, as in the other entries.

## Looks wrong in the original

Nothing found. One difference that is not an error to correct: *40·4 is printed
"⊢ :. E!! R“β ..." in the Summary (PDF 356) and "⊢ : E!! R“β ..." where it is proved
(PDF 362). Both checked on zooms and kept as printed, with a comment.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 366, *40·8 Dem. line 1: the x of the suffix "x, y" of ⊃ prints broken (only its right
  stroke); read as x (the next line has ⊃ with suffix α, x, y).
- PDF 366, "hereditary": a speck over the second e; read as a speck, not an accent
  (the OCR read "heréditary").
- PDF 357, *40·13 Dem. last line: a speck under the dot before ⊃ ⊢; ignored.
- PDF 360, *40·22 Dem.: "p‘κ ⊂ Λ." with a speck after the dot; read as one dot.
- PDF 365, *40·69 Dem. line (4): the P after ∃̇! prints heavier than the others; read as the
  same P (comment in the file).

## Judgments for the reviewer

- PDF 365, *40·69: the ∃ before "! P" is dotted (∃̇!, for a relation) in the statement and
  in lines (1), (3), (4) — checked at 430 dpi; the other ∃! of that proof (before α,
  p‘P“α, C‘P ∩ ...) are undotted. Written `\dot\exists !` after the conventions file.
- PDF 365, *40·7, and PDF 366, *40·71 and the prose before it: the double inverted comma is
  printed under ♀ in "s‘α♀„“β", "s‘♀„y“κ", "(s‘κ)♀„y", under × in "s‘α×„“β" and under | in
  "s‘α|„“β"; not under the ♀ of "♀y“α", "♀y“s‘κ", "x♀y". Written
  `\underset{\text{„}}{...}` as in *38.
- PDF 357/363/364/365: arrows over R and P read on each zoom: → in *40·5, ·51, ·54 (R→ on
  the left, R←‘x on the right), ·6 (first), ·61 (first), ·62 (first), ·63, ·65 (first), ·66,
  ·67 (second), ·681; ← in *40·52, ·53, ·55 (R← on the left, R→‘y on the right), ·6, ·61,
  ·62, ·64, ·65 (second), ·67 (first), ·68, ·682, ·69. Breves: R̆“β in *40·52, ·61; P̆ in
  *40·68; R̆ in *40·8, ·81 and the prose before *40·8.
- PDF 362, *40·42: "Q = Ɑ" (reversed D) written `\convdom`; "R = C" italic C, "P = D"
  upright D, after the conventions file.
- Alignment of demonstrations: each `md` has one alignment column, set where the page
  aligns most lines (the ⊃ or ≡ after the first line's hypothesis). Where a line on the page
  begins further right, under a later sign (*40·19 line (2), *40·2, ·21, ·22, ·221, ·23, ·24,
  ·61, ·69 line (3), ·8, ·81 line (1)), an `\hphantom` of the words above copies the
  placement. In *40·42 the lines from [*4·4 . *10·42] begin further left on the page than
  the = of the lines above them; here all = are aligned (comment in the file).
- The labels of demonstrations and the bracketed references are `\text{[...]}`; a full stop
  between two references inside brackets is written " . " (as in *37): "[*4·3·84 . *11·33]".
- *40·62 and *40·67 print their bracketed reference on a second line; kept as a second
  `mrow`. The two Df lines of the Summary (PDF 356) are one two-line display.
- The sentences "The following proposition is used in the proof of ..." printed before
  *40·27, *40·45, *40·451 and *40·682 are put inside that proposition's `paragraphs`,
  before its display, so that they stay before it; the remarks printed after a proposition
  close its `paragraphs`.
- "x ∼ε α" written `x \sim\in \alpha`, as in *37; the complement "−α" as `- \alpha`.
- λ (classes of classes in *40·16 to ·181, classes of relations in *40·56, ·57) written
  `\lambda`.

## Conventions to add

None new; the double inverted comma under a sign other than ♀ (× and |, PDF 366) follows the
rule proposed in the *38 notes: `\underset{\text{„}}{...}`.

## Renumbered divisions

None.
