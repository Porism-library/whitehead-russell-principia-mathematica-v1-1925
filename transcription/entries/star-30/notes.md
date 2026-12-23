# Notes: *30. Descriptive Functions (PDF 284–289, printed 232–237)

## What was done

- Read the job, `transcription/conventions.md`, the skill's SKILL.md, scans.md and
  pitfalls.md, and the finished entries *14, *24 and *25 for the book's house style
  (titled `paragraphs` per star number, `xml:id` star-30-prop-30-NNN, restated summary
  propositions as plain paragraphs, `Dem.` as an `md` with `\amp` alignment and `\tag`).
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from `./scan pagetext`, checked against the page images; every formula
  read from 250–300-dpi zooms (one 600-dpi zoom on PDF 289). Zooms kept in `zoom/`.
- Display count per page checked against the file: PDF 284: 2, 285: 7, 286: 7, 287: 16,
  288: 14, 289: 7 — all match.
- Pass 3: `./scan validate` — clean; every reference has its target.

## Cross-references

- Prose references to *14 propositions are `xref`s to the existing ids in `star-14.ptx`
  (*14·01, ·02, ·18, ·21, ·28, ·31, ·34, ·113, ·112, ·122, ·202), and to the chapter `star-14`
  for "*14". References inside proofs and bracketed citations stay text in the mathematics,
  as in the other entries.
- References to *30 numbers in the Summary point to the propositions after the rule (the
  restated copies in the Summary have no ids).
- Ranges: "*14·31—·34" and "*30·12—·16" are two `xref`s joined by `<mdash/>`;
  "*14·113·112" two `xref`s side by side.

## Judgments for the reviewer

1. **PDF 289, *30·501, first line of Dem.**: after "xP(Q‘z)" the page shows a solid lower
   dot with a faint mark above and to the right (zoom `p289c.png`). Read as a single dot,
   ". ⊃_x .", matching the next line ("xPc . ⊃_x") and *14·122; a comment in the source
   says so. If the reviewer reads a colon there, change `\mathpunct{.}` before `\supset_x`
   to `:`.
2. "Df" without a full stop after *30·01 and *30·02, and "Df." with one after the three
   unnumbered definitional displays (PDF 284, 285 ×2): kept as printed.
3. Line-end hyphens joined: "themselves" (284), "understood", "interpreted" (285),
   "whatever", "therefore" (286), "typographical" (287). None of these is printed with a
   hyphen mid-line in the entry.
4. "sin", "log" (PDF 284) as `\sin`, `\log`; the quoted "sin" alone as `<m>\sin</m>`;
   "sin ‘y" as `\sin \text{‘}y`.
5. In "the term *x* which" etc. the variables in quoted prose are math (`<m>`); "Waverley"
   is roman on the page and is not marked as a title.
6. Bracketed citations that run to a second line (*30·12, ·14, ·141, ·142, ·21, ·33) are a
   second `mrow` with `\qquad`; *30·17's continuation line is indented `\qquad\qquad`.
7. Proof alignment: the `\amp` is placed at the column the page aligns (before the
   leading ⊃ for *30·341, ·37, ·41; after "⊢ . *30·2 . ⊃" for *30·5; before "≡ :." for *30·501).
8. "R‘x" (PDF 285, "transferred to R‘x ... scope of R‘x ... the R‘x"): the page prints
   *x* there, not *y*; kept.

## What looks wrong in the original

Nothing confirmed as a misprint.

## Renumbered divisions

None.

## Conventions to add

- "sin", "log" and similar function names in the prose are `\sin`, `\log`.
- The italic "Dem." stays `<em>Dem.</em>` before the proof's `md` (already the practice of
  *14 and *24, not yet written in conventions.md).
