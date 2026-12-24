# Notes: *38. Relations and Classes Derived from a Double Descriptive Function (PDF 348-350, printed 296-298)

## What was done

- Pass 1: read the three page images with the OCR text beside them; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/star-38.ptx`. Prose is from the OCR, checked against
  zooms at about 270-300 dpi; every formula was read from zooms (500 dpi for the commas
  under the bars on PDF 349). House style of `star-36.ptx` and `star-37.ptx`: the Summary
  as one titled `paragraphs` (`star-38-summary`); each numbered definition or proposition
  after the rule on page 297 as a titled `paragraphs` (`star-38-prop-38-NNN`), the
  demonstration of *38·24 under an italic *Dem.* in an aligned `md` with `\tag{1}`,
  `\tag{2}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 16 numbered items (*38·01 to *38·31, all that the pages print), 26 displays
(6 + 12 + 8, counted page by page against the scan), 3 page comments. No footnotes, no
figures.

## References

- "*40" (PDF 349) is an `xref` to the entry `star-40`.
- "(Parts III and IV)" (PDF 349) refers to later volumes: kept as text.
- References in square brackets and inside the demonstration are math text, as in the
  other entries.

## Looks wrong in the original

Nothing found.

## Judgments for the reviewer

- PDF 349, the three definitions after "namely (if x♀y be any such function)": set as
  one three-line display, aligned after the sign, since they are indented lines of their
  own. The second line prints ditto marks (two raised commas) for "is the relation of
  x♀y to … for any"; they are written `\text{”}` with spacing that roughly copies the
  page (the alphabetical list wrote ditto marks as `<rq/>`, which math cannot hold).
- PDF 349, `λ|„S`, `λ|„‘S = |„S‘λ = λ|„S`, `λ|„“μ`, `s‘λ|„“μ`: the double comma is printed
  under the bar (checked at 500 dpi: under all three bars in the second display, under
  only the first bar in the first display); written `\lambda \underset{\text{„}}{|} S`.
- PDF 350, *38·3 and *38·31: the double comma is printed under ♀ in "α♀„“β", "γ = α♀„y",
  "♀„y“κ" and "♀„y‘α"; not under the ♀ of "♀y“α" and "♀y‘‘‘κ". Kept as printed.
- PDF 348, the list of signs: the fourth sign of the first paragraph ("R ∪ S") and of the
  list after "where ♀ stands for" prints its dot inside the cup; written `\dot\cup` after
  the conventions file. The signs ↿, ↾ and the field-limiting sign (barbs top and foot)
  are written `\upharpoonleft`, `\upharpoonright`, `\fieldlim`; standing alone in the list
  they are bare `<m>`.
- PDF 348, the two displays "α∩“κ = the classes …" and "α∩“κ = the various pairs …":
  set on their own indented lines, so they are displays with the words in `\text{}`.
- PDF 348, "α ∩" and "∩ β" (relations with one argument left open) are written
  `\alpha \cap`, `\cap \beta`; "α∩‘β" `\alpha \cap\text{‘}\beta`.
- PDF 350, *38·24 Dem.: line 3 "[*10·24] ⊃ . ∃!α♀„y" is aligned with the second ⊃ of
  line 2, as on the page.
- *38·3 and *38·31 print their bracketed references on a second line; kept as a second
  `mrow`.
- λ (classes of relations) is written `\lambda`, as in *37.

## Conventions to add

- The double inverted comma under a sign other than ♀ (the bar of relative product,
  `\lambda \underset{\text{„}}{|} S`, PDF 349) is written like 38·03:
  `\underset{\text{„}}{...}`.
- Ditto marks inside a display: `\text{”}`.

## Renumbered divisions

None.
