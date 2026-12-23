# Notes: intro-opening (Introduction, printed pp. 1–3, PDF 53–55)

## What was done
- Pass 1: read the OCR text and the page images of PDF 53–55; manifest written.
- Pass 2: transcribed the whole entry, from the heading "INTRODUCTION" (PDF 53) to the end
  of (β) on PDF 55 (the next entry, Chapter I, begins on PDF 56). Prose from the OCR,
  checked line by line against the page images; doubtful places zoomed. Running heads,
  folios, the signature "R & W I" (PDF 53) and "1—2" (PDF 55) left out.
  Page comments for pages 1, 2, 3.
- Pass 3: `./scan validate` clean; every reference has its target.

## OCR errors corrected (page image shows the correct word)
- PDF 53: "«20" → ∗20; "2.e." → *i.e.*; "explanati6ns" → explanations (see below).
- PDF 54: "(8)" → (3) in "under the heading (3)"; "help'to" → help to; "attamment" → attainment.
- PDF 55: "(8)" → (β); "muchmore" → much more.
- Line-end hyphens joined: con-sidered, im-portant (PDF 54); pro-position, investiga-tions (PDF 55).

## Looks wrong in the original (kept as printed)
- PDF 53, line 2: "three different-purposes" — the hyphen is printed, mid-line (zoomed). Kept.

## Faint or broken marks (kept at sensible reading)
- PDF 53, line 5 from the foot of the text: the "o" of "explanations" is broken, with a
  speck above it (OCR read "6"). Transcribed "explanations", with a comment.

## Judgments for the reviewer
- PDF 55: the labels are (α) and (β): the first glyph is a round open loop whose right
  stroke ends in a flick, no top hook (convention a/α), and it pairs with β. Set as
  `<m>\alpha</m>`, `<m>\beta</m>`.
- PDF 54–55: the numbered reasons (1)–(5) and the limits (α), (β) are paragraphs with
  the printed label in the text, not lists (PreTeXt `ol` has no Greek markers; both kept
  alike). Item 3 has an id so that "under the heading (3)" (PDF 54) is an `xref`.
- PDF 53: star numbers in prose (∗14, ∗30, ∗20, ∗21) are written with U+2217 ∗ (the
  book prints a six-pointed asterisk) and are `xref`s to the whole entries `star-14`,
  `star-30`, `star-20`, `star-21`. "Part I" is an `xref` to `part-1`, "Chapter I" (of the
  Introduction) to `intro-ch1`. "the Introduction" and "succeeding Chapters of the
  Introduction" left as plain words.
- PDF 53: "primitive" (twice) and "i.e." are italic in the print: `<em>`.

## Renumbered divisions
None.

## Conventions to add
- Star numbers cited in prose ("∗14") are written with U+2217 (∗) followed by the number,
  and, when they name a whole number of the book, are an `xref` with `text="custom"` to
  that entry (`star-14`).

## Unreadable
Nothing.
