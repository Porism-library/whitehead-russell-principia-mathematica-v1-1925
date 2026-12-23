# Notes: intro-ch2, Chapter II, The Theory of Logical Types

Entry: printed pages 37–65, PDF 89–117. File: `source/entries/intro-ch2.ptx`. No changes to `main.ptx`, no figures.

## What was done

- Pass 1: read the OCR of PDF 89–117 and every page image. Manifest: `manifest.md`.
- Pass 2: transcribed page by page. Prose comes from the OCR, checked line by line against the page image.
  The OCR mangles nearly every formula (φ read as ¢, $ or o, the circumflex dropped) and reads
  several pages (95, 96, 100, 110–112, 115, 116) as text "set sideways". The images of those pages are upright and
  clean, so every word on them was read from the image. Every formula was read from a zoom. There is a page comment at each
  printed page, `<!-- page N (PDF M) -->`.
- Pass 3: `./scan validate` is clean, and every reference has its target. Counts in the file match the pages:
  23 `md` displays and 17 footnotes (the per-page tallies are in the manifest).

## Renumbered divisions

PreTeXt cannot keep the printed Roman section numbers, so it numbers the sections in its own style.

| printed | PreTeXt | xml:id |
|---|---|---|
| II. I. The Vicious-Circle Principle | section 1 of the chapter | intro-ch2-sec-1 |
| II. II. The Nature of Propositional Functions | section 2 | intro-ch2-sec-2 |
| II. III. Definition and Systematic Ambiguity of Truth and Falsehood | section 3 | intro-ch2-sec-3 |
| II. IV. Why a Given Function requires Arguments of a Certain Type | section 4 | intro-ch2-sec-4 |
| II. V. The Hierarchy of Functions and Propositions | section 5 | intro-ch2-sec-5 |
| II. VI. The Axiom of Reducibility | section 6 | intro-ch2-sec-6 |
| II. VII. Reasons for Accepting the Axiom of Reducibility | section 7 | intro-ch2-sec-7 |
| II. VIII. The Contradictions | section 8 | intro-ch2-sec-8 |

The chapter cites none of these by number. The one internal reference to a section is "the last section of
the present Chapter" (footnote, PDF 89), which is an `xref` to `intro-ch2-sec-8` with the printed words as its text.

## References

- "Chapter III" (PDF 90, 96, 100 footnote, 102, 110, 115 twice): `xref` to `intro-ch3`.
- Page references: "Cf. pp. 40, 41" (footnote, PDF 100) is two `xref`s, to `intro-ch2-p-40` (the paragraph on
  p. 40 that defines "significant with the argument x") and to `intro-ch2-p-41` (the paragraph at the top of p. 41 on
  the meaninglessness of φ(φẑ)). "the note on p. 40" (footnote, PDF 101) is an `xref` to `intro-ch2-fn-values`.
  **Check:** I judged these to be the passages meant.
- References to star numbers outside this volume: ∗256 (PDF 112, PDF 115) and ∗123 (PDF 113) are written as printed
  with `<!-- XREF -->`. I take ∗123 to be in Volume II and ∗256 in Volume III.
  The star is U+2217 "∗", as in `intro-opening.ptx`. (`appendix-a.ptx` uses an ASCII "*" in `*9`, so the
  book is not consistent here; see "Conventions to add".)
- "the next Chapter" (PDF 114), "the beginning of the present Chapter" (PDF 115), "our fifth paradox" (PDF 116):
  descriptive phrases rather than labels, left as plain text.

## Looks wrong in the original (kept as printed)

- PDF 107 (p. 55), line 6: "If follows that" for "It follows that". Confirmed on a zoom; it is the printer's error,
  not the OCR's.

## Judgments for the reviewer

1. **φẑ against φx̂.** The page varies the letter under the circumflex, and each one is transcribed as printed. On PDF 93 (p. 41)
   the first six lines of the first paragraph have φẑ (and φ(φẑ) again later in that paragraph), while the rest of
   the page has φx̂. Sections IV–V mostly have φẑ. A comment on PDF 93 records the change of letter.
2. **f!(φ̂!ẑ)** (PDF 104, twice). There is a circumflex over the φ as well as over the z, distinguishing the
   function f!(φ̂!ẑ) from its value f!(φ!ẑ). Seen clearly on a zoom.
3. **Speck over y** in "(y) : (∃z) . χ(x, y, z)" (PDF 103, p. 51). A dot above the y at 600 dpi. Read as a speck
   (ẏ means nothing here) and kept as (y), with a comment.
4. **Speck before a quotation mark**: PDF 93, "*not* “the value for …": a mark just before the opening quote. Taken as a speck, with a comment.
5. **Footnote marks inside quotations** (PDF 93 "φx always*," and PDF 111 "predicates* is equivalent …"). PreTeXt
   allows no `fn` inside `q`, so each footnote is placed just after the closing quotation mark, with a comment saying
   where the page puts the mark. On PDF 93 this also puts the comma inside the quotation, before the mark.
6. **Quotation marks inside displays.** Seven displays are quoted sentences that mix formula and words
   (PDF 94, 97 ×2, 98 ×3, 99 ×2, 103). An `md` cannot hold `<q>`, so the marks are written as `\text{“}` … `\text{”}` and
   the words as `\text{…}`. This is the one place the file types quotation marks as characters.
7. **Aligned displays.** The three-line display on PDF 103 aligns its lines at the dot after the quantifier, as the
   page does. The one on PDF 104 aligns them at the left.
8. **Section titles** are stored without their final full stop. The intro paragraph before section I is an
   `introduction`.
9. **Small-capital roman numerals** in the footnotes ("Vol. xi.", "Vol. lxi.", "Vol. iv. Part i.", "sections vii.
   and ix.", "Vol. viii.") are written as capitals (XI, LXI, IV, I, VII, IX, VIII).
10. **Italic or roman.** "prima facie" (PDF 98, 108) is roman on the page and kept roman. "*e.g.*" and "*i.e.*" are italic, as
   printed. "ibid." in the footnote on PDF 113 is italic (`em`).
11. **a or α.** α on PDF 110 and 115 (class α) is clearly Greek on a zoom. Every other a is italic Latin.
    The w of paradox (2) (PDF 112) is italic Latin w, not ω. The type letter on PDF 117 is τ.
12. **Line-end hyphens.** Hyphens are kept where the entry also hyphenates the word mid-line (well-defined, non-predicative, first-order,
    second-order, vicious-circle, existence-theorems, matrix-function). They are removed in ordinary words split at a line end
    (propositions, recommended, extensionally, nameable, overlooked, and so on).
13. "3rd, …." (PDF 113): written "3rd, `<ellipsis/>`." The page prints four dots.

## Conventions to add

- The star sign in star-number references: U+2217 "∗" (as `intro-opening.ptx` has it) or ASCII "*" (as
  `appendix-a.ptx` has it). The book should choose one.
- Quoted sentences set as displays: `\text{“}…\text{”}` inside the `md` (judgment 6).
- φ!x is written `\phi\,!\,x`, following the appendices. conventions.md does not yet name this spacing.
- A circumflex over the function letter (φ̂) is written `\hat{\phi}`.
