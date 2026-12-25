# Notes: Section E, Inductive Relations (part-2-section-e)

Printed pages 543-548, PDF 595-600. The entry fills its pages exactly: the section heading is
at the top of PDF 595, and the entry ends with the Frege footnote at the foot of PDF 600; *90
begins on PDF 601.

## What was done

- Pass 1: read the six pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/part-2-section-e.ptx`. Prose from the OCR checked against the
  page images; every display and inline formula read from zooms (300 dpi, 600 dpi for the
  small signs on PDF 600). The structure follows part-1-section-e and part-2-section-a: one
  `paragraphs` "Summary of Section E" holding the whole text. Page comments for 543-548.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: 2 + 6 + 13 + 5 + 6 + 1 = 33 `md` (PDF 595 to 600), matching the count on the pages.
  None is numbered; the entry states no star-numbered propositions.
- No macros added; no figures.

## References

- `xref` to the entries *38, *90, *91, *92, *93, *94, *95, *96, *97 (`star-NN`).
- Outside the book, as printed with an XREF comment: *205 and "Part V (on series)" (PDF 598);
  "Part III, Section C", "Part V, Section E", "Part III, Sections A and B" (PDF 600): Volume II.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed)

- PDF 598: no comma after "Ɑ‘(P²)" before "the third is".
- PDF 600: "If we regard R̆_*“B→‘R as arranged in a rectangle": a breve over R (checked at
  600 dpi), where the formulas round it have the left arrow R←_*. Kept as the breve.
- PDF 598: "(If α has a single first term, this term is min_P‘α.)" has no arrow over min,
  unlike the other occurrences on the page. Mathematically sensible (the descriptive function);
  kept, with a comment.

## Judgments for the reviewer

- PDF 596, display "aR_*z . ≡ : ... z ε μ": no stop at the end (a faint speck only); none
  written, since the sentence runs on ("we put").
- PDF 595: the display "a, b, c, d, ... z" is printed between double quotation marks; inside
  math they are written as Unicode “ ” in `\text`, since `<q>` cannot stand in `md`.
- PDF 598, 599: "i.e.", "and" printed in the left margin of a two-line display are set as
  `\textit{i.e.}` / `\text{and}` before the alignment point (as part-1-section-e does);
  "Hence we have" (PDF 598), printed in the margin on the line of its display, is prose before
  the display.
- PDF 600: the sign in "β ↿ R", "γ ↿ R", "R←_*‘x ↿ R" is a stroke with the barb at the top on
  the left, read as the limited-domain sign of *35·01 (`\upharpoonleft`), as star-96 has it;
  "R_po ⊂̇ J" has the dotted inclusion (`\mathrel{\dot\subset}`).
- PDF 597: "Potid‘R = Pot‘R ∪ ι‘(I↾C‘R)" has a plain (class) cup; "R_* = R_po ∪̇ I↾C‘R" a
  dotted one. Both checked on zooms.
- PDF 595: ν (Greek nu) in "ν to ν + 1" and "ν̂μ̂ (μ = ν + 1)": rounded foot, and set with μ.
- The arrow over min_P is written `\overrightarrow{\mathrm{min}}_P`, as in the later entries.
- Footnote (PDF 600): "Begriffsschrift" (the s after ff is a slightly narrower s, not a long s);
  small-capital "III." and "I." written as ordinary capitals; the page range "55—87" printed
  with a long dash is `<ndash/>`.
- Specks after "x" ("x·among", PDF 595) and "will" ("will·be", PDF 599) are not signs; noted
  in comments.

## Conventions to add

- None new. (Used: `P \ast Q` for the sign of *95, `\sm`, `\in_\Delta`,
  `\overleftrightarrow{R}_*`, `1 \rightarrow 1`, as the later entries do.)
