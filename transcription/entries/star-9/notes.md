# Notes: *9. Extension of the Theory of Deduction from Lower to Higher Types of Propositions (star-9)

PDF 179–189, printed pages 127–137. File: `source/entries/star-9.ptx`.

## What was done

- Pass 1: I looked at all eleven page images next to the OCR text and wrote the manifest (`manifest.md`). The OCR
  put the second half of PDF 184 in a "[set sideways on the page]" block, and it is useless for every formula.
- Pass 2: I wrote the entry. The prose comes from the OCR, checked against the page images; italics were checked on
  zooms. Every formula and proof line was read from 270–300 dpi zooms (in `zoom/`). Each printed page, 127–137,
  has a page comment where it begins.
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays per page, in the scan and in
  the file: PDF 179: 3, 180: 0, 181: 2, 182: 10, 183: 3, 184: 2, 185: 3, 186: 7, 187: 15, 188: 16, 189: 1.
  No HTML or PDF build, as the job asks.
- No macros were added to `main.ptx`. There are no figures.

## Markup choices for the reviewer

1. **Section B heading** (PDF 179): "SECTION B / THEORY OF APPARENT VARIABLES" has no entry of its own. As in
   star-20 (Section C), it is the chapter's first paragraph, `star-9-section-b-heading`, with the text
   "Section B. Theory of Apparent Variables".
2. **Propositions** follow star-10. Each is a `p` with `xml:id="star-9-prop-9-NNN"` holding an `md` whose row
   begins `\text{*9·NN.}\quad`. "Df", "Pp", and hints such as "[Id . *9·13·21]", "[Proof as above]", "[As above]"
   and "[Similar proof]" stay at the end of the row. The propositions stated in words (*9·12, ·13, ·131, ·14, ·15,
   ·6, ·61, ·62, ·63) are prose paragraphs that begin with the number as text.
3. **Run-in italic headings.** "Summary of *9." runs to the short rule on PDF 182, as in star-10. After it come
   "Definition of Negation.", "Definition of Disjunction.", "Primitive Propositions." and "Primitive Idea:
   Individual.". Each is a titled `paragraphs` that runs to the next heading. The last of them holds only its own
   sentence; from *9·131 (PDF 185) on, the paragraphs sit directly in the chapter. Where each `paragraphs` ends is
   my judgment: the page marks no end.
4. **Footnote** (PDF 179): the page prints the mark * twice, after "always" in "φx is always* true" and after
   "sometimes" in "φx is sometimes* true". There is one footnote, and it is about "always". PreTeXt allows no `fn`
   inside `q`, so the note hangs just after the closing quote of the first quotation. Both marks are recorded in
   comments.
5. **Quoted displays** (PDF 181, two; PDF 184, one): the page sets "“⊢ . p v ~p”" and the others as displays inside
   quotation marks. In math the marks are `\text{“}`…`\text{”}`, since `q` cannot be used in `md`.
6. **Proof layout.** Where the page lines up a column of "⊃⊢" after the hints, I used star-10's
   `\amp hint \amp\amp \supset \vdash …`. A bracketed hint row that has "⊢" without "⊃" gets `\hphantom{\supset}`
   so its ⊢ falls under the column. The proof of *9·2 (PDF 185) has no column and is flush left; its two bracketed
   rows are spaced with `\qquad`/`\quad`. A row the page runs on in one line ("⊢ . (3) . (*9·04) . ⊃ ⊢ . Prop", the
   proof of *9·4) has no column break. All of this is typography only.
7. **The "means" display** (PDF 185): four centred rows. "means" is `\text{ means }` and "i.e." is `\textit{i.e.}`.
8. **References.** References in prose to propositions of *9 are `xref text="custom"`. "*9·07·08" and "*9·14·15"
   are one link per number, joined by the printed "·". Whole entries are linked: *1, *2, *5, *10, *88, and
   "Chapter II of the Introduction" → `intro-ch2`. "*1—*5" and "*2—*5" are two links joined by an `mdash`.
   Propositions of other entries are printed text with an XREF comment: *1·1, *1·11, *1·2, "*1·2—·6",
   "*1·7·71·72" (star-1), *4·77 (star-4), *10·121 (star-10), and *120·03 (Volume II). Page references to other
   entries also have XREF comments: "pp. 15, 40" (PDF 179 → PDF 67 in intro-ch1, PDF 92 in intro-ch2), "p. 51"
   (PDF 184 → PDF 103 in intro-ch2), and "p. 140" (PDF 185 → PDF 192 in star-10, the note after *10·121). Hints
   inside displays are not links.
9. **Hyphenation.** Line-end hyphens were removed: example, elementary (twice), primitive, propositions (several),
   implication. "first-order" (broken at "first-", PDF 180) keeps its hyphen, because the entry prints it with a
   hyphen mid-line elsewhere. "step-by-step", "existence-theorems", "existence-axioms" and "assertion-sign" are
   hyphenated mid-line and keep their hyphens. "worth / while" (PDF 184) is two words.
10. **Glyphs.** a (PDF 185, 188, 189) is Latin a, with a closed bowl and hook, and b is Latin. No ν/v question
    arises: disjunction is always the heavy roman v. ∃ is printed as the turned E and written `\exists`.

## Looks wrong in the original (kept as printed, confirmed on a zoom)

- PDF 189, *9·62: the hypothesis prints "ψẑ" where the display below prints "ψx̂". There is a comment in the file.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 182: in "concerning any assigned proposition, that it obeys" the final t of "that" is broken. It is read as
  "that". (The OCR gave "tha‘".)

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- A Section heading that has no entry of its own (Part I, Section B on PDF 179) is the first paragraph of the
  following chapter, as star-20 already does for Section C.
- A display printed inside quotation marks: `\text{“}…\text{”}` within the `md`.
- A footnote mark printed inside a quotation: the `fn` goes right after the `q`, with a comment.
