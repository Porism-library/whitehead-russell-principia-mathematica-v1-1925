# Notes: *1. Primitive Ideas and Propositions (star-1)

PDF 143-149, printed pages 91-97. File: `source/entries/star-1.ptx`.

## What was done

- Pass 1: read the seven page images with the OCR text beside them; manifest in `manifest.md`.
  The OCR put the whole of PDF 143 and most of PDF 144 in a "[set sideways on the page]" block, out
  of order. The page images were used for order and wording there.
- Pass 2: prose from the OCR, checked line by line against the page images; every formula read from
  zooms (in `zoom/`). Page comments at the start of each printed page (91-97).
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF build (that is the
  worker's job).
- No macros added to `main.ptx`. No figures.

## Counts

- Displays: 8 (PDF 144: 1, 145: 2, 148: 5), matching the page.
- Numbered propositions: 11 (*1·01, *1·1, *1·11, *1·2 to *1·6, *1·7, *1·71, *1·72).
- Footnotes: 7. One hand-labelled display line, (1).

## Judgments for the reviewer

1. **Printed numbers (PDF 146-149).** Each numbered proposition is a `paragraphs` whose `title` is the printed
   number (`*1·01`, ...). PreTeXt numbers no `paragraphs`, so only the page's numbers show, as conventions.md asks.
   Each has an `xml:id` `star-1-prop-1-NN`, and references to them are `xref text="custom"`. The star is an ASCII
   `*` and the raised point is U+00B7 `·`, as in conventions.md. **Other star entries should use the same
   pattern; see "Conventions to add".**
2. **Propositions written in symbols (*1·01, *1·2-*1·6).** The page runs the formula on after the number, on
   the number's line ("*1·2. ⊢ : p v p . ⊃ . p  Pp."), not as a centred display. So each is inline `m` in the
   `paragraphs` after its run-in number, not `md`. "Df." and "Pp." are `\text{}` inside the formula with a
   `\qquad` before them.
3. **Chapter title.** The page prints "*1. PRIMITIVE IDEAS AND PROPOSITIONS". The title stays "Primitive Ideas and
   Propositions", as the book's layout set it, and the `*1` is kept in the `Original` comment. PreTeXt adds its own
   chapter number. If the reviewers want the star number shown in every chapter title, that is a book-wide decision.
4. **Unnumbered headings as sections.** "Primitive Ideas." and "Primitive Propositions." (small capitals, no
   number) became `section`s, with the two opening paragraphs as the chapter's `introduction`. PreTeXt will
   number these sections (n.1, n.2), but the page has no numbers there.
5. **Quotation marks around displays (PDF 144, 145, 148).** Four displays are printed inside quotation marks
   ("“⊢ . p.”", "“⊢ : p v p . ⊃ . p,”", "“p v q.”" and "“⊢ :. p ⊃ q . ⊃ : q ⊃ r . ⊃ . p ⊃ r.”"). A `q` cannot
   hold an `md`, so the marks and the closing punctuation are `\text{“}`, `\text{.”}` inside the display.
6. **Two footnote marks moved (PDF 144, 146).** "q is true†.”" (PDF 144) and "is defined to mean*.”" (PDF 146)
   carry the mark inside the quotation. PreTeXt allows no `fn` inside `q`, so each `fn` follows the closing
   quotation mark. A comment records both moves.
7. **Display label (1), PDF 148.** It is written as `\tag*{(1),}` with the comma the page prints after it. It is
   not the start of a run and nothing cites it.
8. **References.**
   - *2·04, *2·05, *2·06 (PDF 148) are in star-2: printed text plus `<!-- XREF -->`.
   - Whole entries are `xref text="custom"`: *9 to `star-9`; "*2—*5" and "*1—*5" (PDF 144) as two xrefs
     joined by an `mdash`.
   - "Section B" (PDF 146) is an `xref` to `star-9`, where the Section B heading is kept, with an XREF comment.
   - "the Introduction" (PDF 149) is an `xref` to the part `introduction`.
   - "cf. p. 15" (PDF 147) points into intro-ch1 (PDF 67), on the notation φx̂: printed text plus an XREF comment.
   - "*1·7·71·72" (PDF 149) is three xrefs, with link texts "*1·7", "·71" and "·72".
   - "*1·01" and "*1" in the explanation of the numbering (PDF 143) are mentions, not references, and stay plain
     text in `q`.
9. **a / α (PDF 147).** "any one argument *a*", "arguments *a*", φa, ψa: on the zoom each is an italic a with a
   closed bowl and a hook, so Latin `a`.
10. **Hyphenation.** Line-end hyphens were removed: constituent, considered, designated, determined (across
    PDF 144/145), sometimes, meaning, somewhat, proposition (PDF 147, 149), significant. "to-day" (PDF 148) is
    hyphenated mid-line and stays hyphenated.

## Unreadable

Nothing.

## Looks wrong in the original

Nothing. No misprints found.

## Renumbered divisions

None. The two sections have no printed label; PreTeXt adds numbers to them (judgment 4).

## Conventions to add

- **Numbered propositions:** a `paragraphs` titled with the printed number (`*1·01`, ASCII `*` and U+00B7 `·`),
  `xml:id` `star-N-prop-N-NN` (for example `star-1-prop-1-01`). A proposition whose formula follows its number on
  the same line is inline `m` inside it, with `\qquad\text{Pp.}` / `\text{Df.}` at the end. Other entries can then
  give an `xref` to a target in *1: `star-1-prop-1-2` for *1·2 (Taut), and so on.
- **Quotation marks around a display:** `\text{“}` ... `\text{.”}` inside the `md`.
- **A footnote mark inside a quotation:** the `fn` goes right after the closing `</q>`, with a comment.
