# Notes: *10. Theory of Propositions Containing One Apparent Variable (star-10)

PDF 190–202, printed pages 138–150. File: `source/entries/star-10.ptx`.

## What was done

- Pass 1: looked at all thirteen page images next to the OCR text. Manifest in `manifest.md`. The OCR is of no
  use for the formulas, and on several pages (PDF 197, 198, 200 among them) it put whole blocks in "[set sideways on the page]". The order
  and wording come from the page images.
- Pass 2: wrote the entry. Prose comes from the OCR, checked against the page images and zooms. Every formula and
  every proof line was read from 270–300 dpi zooms (in `zoom/`); doubtful marks were checked at 600 dpi. There is a
  page comment at the start of each printed page, 138–150. One of them (page 143, PDF 195) falls inside the
  display of a proof that runs across the page break, as an XML comment between two `mrow`s.
- Pass 3: `./scan validate` is clean, and every reference has its target. I counted the displays on each page and
  compared them with the file (PDF 190: 5, 191: 14, 192: 8, 193: 8, and so on page by page). No HTML/PDF build, as
  the job says.
- No macros were added to `main.ptx`. No figures.

## Markup choices for the reviewer

1. **Propositions** follow appendix-a (*8), the transcribed entry closest to this one, since it also has proofs.
   Each proposition is a `p` with an `xml:id` holding an `md` whose row begins `\text{*10·NN.}\quad`. "Df" and
   the bracketed source hints ("[*9·2]", "[*10·1 . Imp]") stay at the end of the row. The propositions stated in
   words (*10·11, ·121, ·122, ·13, ·221) are prose paragraphs that begin "*10·11." as text. No theorem-like block
   is used, because PreTeXt would number it, and conventions.md says not to. The `xml:id`s follow star-1's
   pattern, `star-10-prop-10-NNN`. (star-1 uses `paragraphs` with a title for its run-in propositions, but its
   propositions have no proofs.) **The book still has two patterns, star-1's and appendix-a's. One should be
   fixed for all the star entries.**
2. **Propositions printed twice.** *10·23 (PDF 194), *10·252 and *10·253 (PDF 195) are printed a second time, with
   the proof by the alternative method. The second copies have the ids `…-alt`. "the proofs of *10·252·253 are as
   follows" links to the `-alt` copies. Every other reference links to the first copy.
3. **The Summary** (PDF 190–192) is a `paragraphs` titled "Summary of *10", so it gets no PreTeXt number. The
   Summary restates 17 propositions; those restatements are displays with no `xml:id`. The short rule on PDF 192
   that ends the Summary is recorded in a comment.
4. **Proof layout.** "Dem." is `<em>Dem.</em>`. Where the page lines up a column of "⊃⊢" (or of ≡) after the
   hints, each row is `\amp hint \amp\amp formula`, so the hints sit flush left and the formulas start at one
   place. A continuation row that the page indents to fall under a sign in the line above uses `\hphantom{…}` for
   the indent. The phantom text is only an approximation of that width, and in a few rows it is shortened by hand
   (for example `\text{*1}`). This is typography only. Proofs where the page lines up no column (for example the
   proof of *10·13, the first proof of *10·23, *10·24, *10·3) are flush left with `\amp` at the start of each row.
   The three-column proof of *10·253 (PDF 195) uses a third `\amp\amp` column for its second "⊃" column.
5. **Substitution brackets** ("[*10·2 ~p/p]" after *10·21, *10·37, 10·542) are written
   `\left[\text{*10·2} \,\frac{{\sim}p}{p}\right]`. The two-row substitution in the first line of the proof of
   *10·414 (PDF 200) is `\text{*10·413} \, \frac{\psi,\, \phi,\, \theta,\, \chi}{\phi,\, \psi,\, \chi,\, \theta}`.
6. **References.** A reference in prose to a proposition of *10 is an `xref text="custom"`. A compound reference
   ("*10·1·11·12·121·122", "*10·11·21", "*10·413·414", "*10·252·253") is one link per number, with the link texts
   "*10·1", "11", "12", …, joined by the printed "·". Whole entries are linked: *9 → `star-9`; "*1—*5" and
   "*2—*5" are two links joined by an `mdash`. A proposition in another entry is printed text with an XREF
   comment: *1·01, *1·3 (star-1), *2·11, *2·2, *3·01, *3·33, *4·2, *4·63, many *9 propositions, and *84·43
   (star-84). This applies even to star-1, which is transcribed, as the job's rule 4 asks. *117·12·121 and
   "Part V" are in Volume II and have only an XREF comment. "Chapter II of the Introduction" (PDF 192) carries an
   XREF comment pointing to intro-ch2. References inside displays (the hints) are not links. The quoted mention
   <q>*10·11·21,</q> (PDF 195) is plain text inside `q`.
7. **Quoted line** (PDF 196): "If all men are mortal, …" is printed on its own line. It is a paragraph of its own,
   in `q`.
8. **Hyphenation.** Line-end hyphens removed: consequences, constituent, proposition, legitimate. "vicious-circle"
   (PDF 192, broken at "vicious-") keeps its hyphen, since that is the word's usual form; the entry does not print
   it anywhere else. "existence-theorems" (PDF 191) is hyphenated mid-line and keeps its hyphen.
9. **Glyphs.** χ (PDF 190, 194, 196–202) is Greek chi, clearly descending, beside italic x. θ is `\theta`. The
   function letters *f*, *F*, *G*, *g* (PDF 194, 199) are italic Latin. *a*, *b* (PDF 192, 194) are Latin a, b
   (closed bowl with a hook). No ν/v question comes up: the disjunction is always the heavy roman v.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 197, proof of *10·301, line 1: "ψx = χx", with the two-bar sign of equality where ≡ is expected (600 dpi).
  A comment marks it in the file.
- PDF 201: the label is "10·542." without the asterisk (600 dpi). Written `\text{10·542.}`.
- PDF 200, proof of *10·5: line 3 has "⊃⊢ :." where line 1 has "⊃⊢ :", and the last line ends "⊃⊢ :. Prop"
  (600 dpi).

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 197, *10·31 Dem. (1): a speck beside the dot in "φx . χx" is read as one dot.
- PDF 199: "χ (x,. ŷ, ẑ, …)" in the fourth form has a speck after the comma, read as a comma.
- PDF 201, *10·541 Dem. line 1: the dot after "⊃_y" has a tail like a comma, read as a dot.
- PDF 196, *10·26: a yellowish speck between "ψz" and ":" is not a mark. PDF 198, *10·35 Dem.: a speck under
  "p . φx" is ignored. PDF 202: a speck under "[*5·61]" is ignored.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Propositions with proofs (star entries): a `p` with `xml:id="star-N-prop-N-NNN"` holding an `md` whose row
  begins `\text{*N·NNN.}\quad`, as in appendix-a. A proposition printed twice: the second copy's id gets `-alt`.
- Proof rows with a column lined up after the hints: `\amp hint \amp\amp \supset \vdash …`; continuation rows
  indented with `\hphantom`.
- Substitution brackets: `\left[\text{*10·2} \,\frac{{\sim}p}{p}\right]`.
- A unnumbered italic heading "Summary of *N." is a `paragraphs` titled "Summary of *N", with
  `xml:id="star-N-summary"`.
- χ is located on PDF 190 (Putting χx .=. x is a mortal) beside italic x, for the x/χ rule.
