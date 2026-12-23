# Notes: Preface (printed pp. v–viii, PDF 11–14)

## What was done
- Pass 1: read the four page images with the OCR text beside them; manifest in
  `manifest.md`. The entry is prose only: no mathematics, displays, footnotes or figures.
- Pass 2: transcribed into `source/entries/preface.ptx`, prose from the OCR checked line by
  line against the page images, with zooms of the doubtful places (`zoom/`). Page comments
  for v, vi, vii, viii.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count: 0 on every page, 0 in the file.

## OCR errors corrected (the page prints the word given)
- PDF 11: drop-cap "A Past mathematical" → "The mathematical" (initial T + small capitals HE).
- PDF 12: "optional," → "optional." (zoom `optional.png`).
- PDF 13: "onthe" → "on the"; spaces before ":" and ";" are the OCR's, removed.
- PDF 14: "Schréder" → "Schröder"; "B. BR." → "B. R." (zoom `sig.png`).

## Faint marks
- PDF 14: a faint speck before "November" in the dateline (zoom `sig.png`); a mark of the
  scan, not transcribed; recorded in a comment.

## Judgments for the reviewer
- PDF 12: "Part I, Section A" → two xrefs, to `part-1` and `part-1-section-a`.
- PDF 13: "the Introduction" (×3) → xref to `introduction` (the part); could instead point
  to `intro-opening`. "∗12" → xref to `star-12`.
- PDF 14: the signature (initials flush right; place and date at left on two lines) is
  three plain paragraphs; the line break between "Cambridge," and the date is not kept.
- PDF 13: the apostrophe of "months'" is typed as U+0027, as the validator asks.
- Italics: *The Principles of Mathematics* (pubtitle, PDF 11 ×2), *i.e.* (PDF 11), *finite*
  (PDF 12), *possible* (PDF 13), *November* (PDF 14).

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- A signature closing a preface (initials, place, date): plain paragraphs, small capitals
  of the place in ordinary case.
