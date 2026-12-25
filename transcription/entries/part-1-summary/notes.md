# Notes: Summary of Part I (part-1-summary)

PDF pages 139-141 (printed 87-89). The entry runs from the heading "SUMMARY OF PART I"
to the end of PDF 141. The heading of Section A (PDF 142) is not included.

## What was done
- Pass 1: read the three page images beside the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images. Every
  formula and a few doubtful words were read from zooms (`zoom/formal.png`,
  `zoom/three2.png`, `zoom/three.png`, `zoom/p141a.png`). Page comments mark pages 87,
  88 and 89.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts
9 paragraphs, 0 displays (the pages have none), 0 footnotes, 0 figures. Inline math:
13 `m` elements.

## OCR errors corrected (the page is right)
- "7.e." / "t.e." / "1.e." → *i.e.* (PDF 139).
- "(x). a Da" → (x) . φx ⊃ ψx, "$2 to w#" → φx̂ to ψx̂, "sp 3g" → p ⊃ q (PDF 139).
- "Chapter IT" → Chapter II (PDF 139).
- "factors," → "factors." (PDF 140, end of the Section E paragraph).
- "analogons" → "analogous" (PDF 141: the u is worn but it is a u).
- "(8) all other classes" → (3); "a and 8" → α and β (PDF 141).

## Judgments for the reviewer
- PDF 139, line 4 of paragraph 4: the formula is printed `“(x) . φx ⊃ ψx”` with a single
  dot, written `(x) \mathpunct{.} \phi x \supset \psi x`.
- PDF 141: the letters in "α is contained in β", "α and β", "class γ" are Greek
  (round open loops, classes), checked on `zoom/p141a.png`.
- PDF 140: "calculus-aspect" is broken at a line end ("calculus-" / "aspect"). The
  entry has the word nowhere else, so the hyphen is kept, as in a compound noun. A
  reviewer may prefer "calculus aspect".
- PDF 141: "two-fold" is printed with a hyphen in mid-line; "three-" / "fold" at a line
  end follows it, as "three-fold".
- PDF 141: there is a small speck after "classes" in "But classes have". It is not a
  printed mark, and there is a comment in the file.
- PDF 139: the small capitals of the opening "IN this Part" are written "In".
- References to Sections B and C go to the heading paragraphs that open star-9 and star-20
  (`star-9-section-b-heading`, `star-20-section-c-heading`), since those Sections have no
  entry of their own. Sections A, D and E go to their chapters. Each one uses
  `text="custom"` with the printed words.
- "Chapter II of the Introduction" (PDF 139) and "Introduction, Chapter III" (PDF 140)
  are `xref`s to `intro-ch2` and `intro-ch3`, with the printed words as link text.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
None. The entry used only the existing rules: `\mathpunct{.}`, `\supset`, `\phi`, `\psi`,
`\hat{x}`, `\alpha`.
