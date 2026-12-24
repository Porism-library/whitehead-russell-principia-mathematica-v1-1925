# Notes: star-5 (*5. Miscellaneous Propositions)

PDF pages 175-178, printed pages 123-126. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the OCR of PDF 175-178 and each page image; manifest in `manifest.md`.
  The heading is at the top of PDF 175; the entry ends partway down PDF 178, and *9 begins
  on PDF 179.
- Pass 2: `source/entries/star-5.ptx`, following star-4's pattern: a titled `paragraphs`
  "Summary of *5" (PDF 175, up to the short rule), then each proposition a `p` with
  `xml:id="star-5-prop-5-NNN"` holding a display that begins with the printed number. Each
  proof is a `p` with italic "Dem." and a multi-line `md` (hint column
  `\amp ... \amp\amp`, then the assertion column), with proof-line labels `\tag{n}`. Every
  formula, dot group and hint was read on 280-300 dpi zooms, and the doubtful marks below
  at 600 dpi. Prose came from the OCR and was checked against the page.
- Pass 3: `./scan validate` is clean and every reference has its target.
- No macros or figures were added. There is one footnote.

## Counts

- 38 propositions in the body (*5·1 to *5·75), each with an `xml:id`. 3 restatements in the
  Summary have no `xml:id`. 6 proofs (*5·15, ·16, ·17, ·71, ·74, ·75).
- Displays per page (a proof counts as one): PDF 175: 8; 176: 13; 177: 22; 178: 4. The file
  has the same number. The two quoted formulas in the prose on PDF 175 and the two on PDF
  177 are set inline in the original, so they are inline here too.

## Judgments a reviewer should check

1. **Prose references** to propositions of this number link inside the entry: *5·21,
   *5·11·12·13·14, *5·22·23·24, *5·24, *5·54·55 (PDF 175), *5·25 (PDF 177). "*5·11·12·13·14"
   and the like are written as several links, as star-4 does. Hints in square brackets
   inside displays are plain text, as in star-2 to star-4.
2. **Footnote** (PDF 175): attached after "<m>r</m>", before the full stop, where the mark is
   printed. "pp. 270—271": the page breaks the line after a long dash, which is written as
   `<ndash/>` (a page range). "Vorlesungen über Algebra der Logik" is a `pubtitle`.
3. **Raised speck in *5·17, proof line (2)** (PDF 176, 600 dpi): "p ⊃· ~q" has a small speck
   just after the horseshoe. It is smaller and higher than the book's dots and is left out,
   with a comment. star-4 kept a similar but clearer dot after *4·65; a reviewer may want
   the two cases treated alike.
4. **Faint dots** in *5·3 ("p . r", the last dot is low) and *5·55 (". q", the last dot is low
   and faint) (PDF 177, 600 dpi): both are read as ordinary dots, the second with a comment.
5. **Speck above the first dot** of the last line of *5·71's proof (PDF 177): not a sign, so
   it is left out, with a comment.
6. **Substitution hints with two columns** (*5·18, *5·63; *5·16 line (3), *5·62): the lower
   row is spaced so that each entry sits under its partner, as printed, using `\qquad`/`\quad`
   inside the `\frac`.
7. **The proof of *5·71** comes after the paragraph about "Hp". It is still a `Dem.`
   paragraph following that text, as printed.
8. **Continuation line without a hint** (*5·74 proof, line 2, PDF 178): empty hint column,
   indented with `\qquad`.
9. **Spacing**: hints after a statement are set after `\qquad`. The column alignment of the
   hints on PDF 175-177 is typography and is not kept.

## What looks wrong in the original (kept as printed)

Nothing that changes the sense. The marks in items 3 and 5 look like specks in the print.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None beyond those star-2 to star-4 propose (`{\sim}` for negation, substitution brackets
as `\left[\text{Name}\,\frac{new}{old}\right]`, the proof layout). Possibly: `\text{Hp}`
for "Hp" (introduced on PDF 177 and used throughout the book from here on).
