# Notes: Appendix A (*8), PDF 687–701, printed 635–649

## What was done

- Pass 1: read all fifteen pages next to the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/appendix-a.ptx`.  Prose comes from the OCR, checked against the
  page images.  Every formula was read from 270–300 dpi zooms of the page images; doubtful
  marks were checked at 600 dpi.  The OCR gives almost nothing usable for the mathematics, and
  it dropped the statement lines of several propositions entirely (*8·323, *8·33, *8·331,
  *8·333, *8·35 and others), so these were read from the image.
- Pass 3: `./scan validate` is clean, and every reference has its target.  The number of
  displays on each page was counted and compared with the file (checked one by one for
  PDF 687–691; the remaining pages were written display by display from zooms).
- No HTML or PDF build was made, as the job says.

## Markup choices (for the reviewer)

- **Printed numbers.** Following conventions.md, PreTeXt numbers none of the propositions.
  Each proposition is a `p` with `xml:id="appendix-a-8-NNN"` holding a display whose first
  item is `\text{*8·NN.}`.  Df and Pp are `\text{Df}` / `\text{Pp}` at the end.  *8·12, *8·13
  and *8·5 are set as prose in the original and are prose paragraphs here, starting "*8·12.".
  The reviewers' standing rule asks for theorem-like blocks.  I did not use them, because a
  `theorem` would get a PreTeXt number, which the Principia convention forbids.  **Please
  confirm this choice for the book.**
- **Dem.** is an italic word (`<em>Dem.</em>`), not a `proof` element, which would print
  "Proof".
- **Proof lines** are an `md` with one `mrow` per line.  Where the page lines a column up
  (the ⊃⊢ column, or the ".=." column of a block of definitions), the rows use `&`.  Where it
  does not, each row starts with `&` so that the lines sit flush left.  A hint at the left
  ("Transp .", "[(*8·012·013)]", "[*8·1·24]") stays at the head of its row.  Line labels
  (1), (2), … are `\tag{n}`.  They restart in each proof and are never linked.
- **Continuation lines** of a long formula are indented with `\hphantom{...}` to roughly
  where the page indents them.  This is typography only.
- **References.** A reference in prose to a proposition of *8 is an `xref text="custom"` to
  its paragraph.  A compound reference ("*8·1·11", "*8·1·13", "*8·1·24", "*8·1·28", meaning
  *8·1 and *8·11, and so on) is printed text followed by an XREF comment naming both ids,
  since one link cannot point at two targets.  References inside displays (the hints in
  square brackets) cannot be links and stay as printed.  "*9" in the footnote links to
  `star-9`.  "*1—*5" (PDF 692, 700) is two links, to `star-1` and `star-5`, joined by an
  em dash.  Syll, Transp and Comp are names of propositions in other entries.  They stay as
  printed words, with XREF comments pointing to the Alphabetical List.
- **Footnote** on the heading (PDF 687) is attached to "All propositions,".
- **Proofs labelled in prose.** On PDF 692 "(1)" stands at the right margin of a line of
  prose ("If ψu . ψv . ψu' . ψv', M(x, y, y') is always true. (1)").  It is kept as text at the
  end of the sentence.  Where a label stands after a formula on its own line, the formula is a
  display with `\tag`.  On PDF 697, the words to the left of the formulas of *8·343 ("It is
  true if", "Also", …) are prose, with the formulas as displays.
- **Run-in formulas.** Some short formulas that the page sets after a word with a wide gap
  ("Put  x = a . x' = b . …" on PDF 690, "Put f(x, …) .=. …" on PDF 690, 694, 695, 696) are
  inline `m`.  The page runs them into the sentence, so they are not separate lines.  Those
  that stand centred on a line of their own are displays.  Borderline cases a reviewer may
  want to check: PDF 690 (*8·25 "Put x = a …"), PDF 696 ("The prefix is …").

## Misprints kept as printed (each confirmed on a zoom)

- PDF 688: "legitimacy ot this interchange": the letter is a whole t, not a broken f.
- PDF 698: "Smilarly" (600 dpi).
- PDF 694: *8·325, line (2): "M (x, x)" where the other lines have M(x, x') (600 dpi).
- PDF 697: *8·35: "s .=. (x) . ψx" where the lines below use χ for s (600 dpi).
- PDF 694 and PDF 697: the prose speaks of "p, q, r" / "q and r" where the formula has s.
  As printed.

## Faint or broken marks (kept at the sensible reading, with a comment in the file)

- PDF 690, *8·25: a speck over the x of the second "φx" is ignored.
- PDF 699, *8·365: the full stop after "a = z" is printed raised; written as a full stop.
- PDF 699, *8·364: the mark after "~θy . ~θy'" is read as a colon (two dots, slanted).
- PDF 700, *8·4: a speck under the ⊢ of the last line is ignored.
- PDF 701, *8·44: a speck over the last ψ in line (2) is ignored.
- PDF 696, *8·342: the "(6)" in "(5) . (6) . ⊃⊢" looks heavier than the other labels.  It is
  typography and is not marked.

## Glyphs

- χ and x: *8·324 onwards (PDF 694) prints "χx" many times, Greek χ (descending, curved
  strokes) beside italic x.  That is the comparison the survey could not find (it noted χ was
  not located).  **Conventions to add:** χ is located on PDF 694 (*8·324) for the x/χ rule.
- θ (PDF 694 onward) is Greek theta, written `\theta`.
- No ν/v, a/α or ι problems arise in this entry.

## Conventions to add

- Printed proposition numbers inside displays: `\text{*8·01.}` (ASCII asterisk and U+00B7,
  as in the prose and in alphabetical-list), followed by `\quad`.  Df/Pp as `\text{Df}`,
  `\text{Pp}`.
- Negation `{\sim}` before its operand (as alphabetical-list does).
- The stroke (Sheffer) as a bare `|`, tight, as printed.
- "Dem." as `<em>Dem.</em>` in its own paragraph or at the head of the paragraph holding the
  proof display.  Proof-line labels as `\tag{n}`.
- "∃-prefixes", "∃-variables", "∃-arguments" in prose: `<m>\exists</m>-prefixes`.
- Proposition ids `<entry>-8-NNN` (here `appendix-a-8-01`, `appendix-a-8-1`, …).

## Renumbered divisions

None.

## Unreadable

Nothing.
