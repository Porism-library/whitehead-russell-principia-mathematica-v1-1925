# Notes: *13. Identity (star-13)

PDF 220–224, printed pages 168–172. File: `source/entries/star-13.ptx`.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`,
  and the reviewed entries *11 and *12, whose markup this entry follows: each proposition a
  `paragraphs` titled with its printed star number (`*13·101`) and an `xml:id`
  `star-13-prop-13-NNN`; the formula in a `p`; `Dem.` followed by an `md` with one `mrow` per
  printed line, proof-line labels as `\tag{n}`; the summary a `paragraphs` titled
  "Summary of *13", with its restated propositions as plain `p`s beginning "*13·101." (as
  *11's summary does).
- Prose from the OCR, checked against the page images; every formula read from 270–300 dpi zooms.
- `./scan validate`: clean, every reference has its target.

## Display count

Proofs (one `md` each): PDF 221: 3 (*13·101, ·11, ·12); PDF 222: 4 (*13·17, ·183, ·191, ·192);
PDF 223: 4 (*13·193, ·195, ·21, ·22); PDF 224: 1 (*13·3). The file has the same 12.
One-line propositions and definitions (and the six restated in the summary, PDF 220) are an
`<m>` inside the `paragraphs`, following the book's established practice in *1, *11, *12,
rather than an `md`. A reviewer may want this aligned with the "own line → display" rule
book-wide; I kept the book's practice for consistency.

## References

- Own entry: `xref text="custom"` to the proposition ids (*13·101, ·15·16·17, ·191, ·195).
- *12·1 (PDF 221 prose) → `xref` to `star-12-prop-12-1` (transcribed).
- *14 (PDF 222), *54, *55, *56 (PDF 223) → `xref` to the whole entries.
- As printed with `<!-- XREF -->`: *10·3 (PDF 222, twice), *37·65 (PDF 223), *101·14 (PDF 223;
  Volume II, not in this book), *20·81 and *10·221 (PDF 224, *10·221 twice).
- Star numbers inside formulas (citations in proofs) are `\text{}` and not linked, as in *11.
- "(4) and (5)", "(2) and (6)" in the prose before *13·3 (PDF 224) are proof-line labels, left as text.

## Faint or broken marks (kept at their sensible reading, with comments)

- PDF 222, *13·191 Dem. line 1: the ⊢ after ⊃ has a broken stroke beside it ("⊃ ⊢̧"); read ⊢.
- PDF 222, *13·192 Dem. line 1: a speck above the dot after "x = b"; read as one dot.
- PDF 222, *13·17 Dem. line 1: the first subscript φ of ⊃_φ is heavier (worn); read φ.
- PDF 223, *13·193 statement: an ink smudge over "≡ ."; read as ≡ followed by a dot.
- PDF 224, *13·3 Dem., line "⊢ . (4) . (5)": a speck beside the ⊢; read ⊢.

## Judgments for the reviewer

- ≠ is printed as = with a vertical stroke (PDF 221, 222, 223, 224); written `\neq`, as the
  List of Definitions does for 13·02.
- Brackets printed without spaces are kept so: "[*4·84·85.*10·27]" (PDF 221),
  "[*5·501.*13·15]" (PDF 222), "[*13·16.Fact]" (PDF 223).
- The substitution bracket in *13·193 (PDF 223), "[(3) y,x over x,y]", is `\left[(3)\,\frac{y,x}{x,y}\right]`.
- The horizontal placement of continuation lines in proofs is approximated with `\qquad`;
  the alignment point is the ⊃ (or ≡) that begins each step.
- The italic a in the prose and in *13·3 (PDF 223–224) is Latin a (hooked top), not α.
- Hyphenated line ends joined: "fre-quently" (PDF 223), "signi-ficant" (PDF 224).

## Renumbered divisions

None.

## Conventions to add

- Proof-line labels "(1)", "(2)" … on a printed line of a demonstration: `\tag{n}` on the `mrow`
  (as *11 already does).

## Looks wrong in the original

Nothing found.
