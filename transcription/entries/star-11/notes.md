# Notes: *11. Theory of Two Apparent Variables (star-11)

PDF 203-212, printed pages 151-160. File: `source/entries/star-11.ptx`.

## What was done

- Pass 1: read the ten page images with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images; every formula read from zooms
  (`zoom/p203-*` to `zoom/p212-*`, about 300 dpi; 600 dpi for the *11·05 line on PDF 203). The OCR of the
  formulas was useless, so every formula was read from the zooms. Page comments at the start of each printed page (151-160).
- Pass 3: `./scan validate` is clean and every reference has its target. No HTML or PDF build (that is the
  worker's job). No macros added, no figures.

## Counts

- Numbered items: 59 (`paragraphs` titled with the printed number): *11·01-·07 and *11·1 to *11·71.
- Displays (`md`) per page: 203: 0, 204: 0, 205: 4, 206: 6, 207: 6, 208: 9, 209: 7, 210: 5, 211: 7, 212: 2
  (46 in all). They are the proofs ("Dem."), statements printed on two lines, and two displays in prose (PDF 211).
  A one-line statement after its number is inline `m`, as in star-1.

## Judgments for the reviewer

1. **Structure.** The chapter has no divisions. The italic "Summary of *11." (PDF 203) is a `paragraphs`
   (`star-11-summary`) that runs to the short centred rule on PDF 204. The rule itself is not reproduced (comment).
   The propositions restated in the summary (*11·01-·06, ·1, ·11, ·2, ·3, ·32, ·35, ·45, ·54, ·55, ·6, ·62) are plain
   `p`s with the printed number run in as text, with no `xml:id`, because the same numbers come again as the real
   items after the rule. All references to these numbers go to the real items.
2. **Proofs.** "Dem." is `<em>Dem.</em>` in a `p` inside the proposition's `paragraphs`, followed by an `md` with one
   `mrow` per printed line, not a `proof` (which would add "Proof"). Lines are aligned with `\amp` at the sign
   (⊃ or ≡) that the page lines up under, and the bracketed references on the left are `\text{[*10·1]}` and so on. Step labels are `\tag{1}` etc.
   In LaTeX's `align` the left column is right-aligned, so a bracketed reference sits next to the aligned
   sign instead of at the left margin, and a closing "⊢ . (1) . (2) . ⊃ ⊢ . Prop" line ends at the alignment column.
   Clarity over typography. Continuation lines indented far right on the page get `\qquad\qquad` after `\amp`.
3. **Bracketed references after a statement** ("[*10·27]", "[*11·22 . Transp]", "[*11·4 χ/θ . Id]") are inside the
   formula after `\qquad`. Where the page sets the reference alone on the next line only for want of room
   (*11·32, ·33, ·42), it is put on the same line, with a comment. Where the statement itself breaks
   (*11·34, ·341, ·371, ·38, ·39, ·401, ·41), the reference ends the second `mrow`. For *11·421 and *11·521 the large
   bracketed substitution is its own `mrow`.
4. **References inside mathematics** (in proofs and bracketed justifications) cannot be `xref`s, so they are
   plain `\text{*N·NN}`. In prose, references to *11 items are `xref`s; to *10 items (star-10 not yet
   transcribed), *4·24, and *234·12 (Volume II, not in this book) they are printed text plus `<!-- XREF -->`.
   Whole numbers *9 and *10 are `xref`s to `star-9`, `star-10`. Runs like "*11·2·21·23·24" are one `xref` per number,
   with link texts "*11·2", "·21", ... as in star-1.
5. **Substitution notation** (a formula over a variable after a reference, *11·2: "*11·12 ∼{(x,y).φ(x,y)} over p";
   *11·59: "(2) x over y") is `\frac{...}{...}`.
6. **"Similarly"** at the left of a proof line (*11·2, *11·71) is `\text{Similarly}` inside the display.
7. **Hyphenation.** Line-end hyphens removed: unassigned, interchanged (both PDF 203; "interchanged" also unbroken in
   *11·07), proposition (PDF 208), respectively, conclusion (PDF 205). No word in the entry is hyphenated mid-line.

## Faint or broken marks (kept at their sensible reading, comment in the file)

- PDF 203, summary *11·05: a hairline crosses the y of the first "ψ(x, y)", and a short stroke follows the colon
  after it. Read as print damage: the same definition on PDF 204 has a plain y and colon.
- PDF 207, end of the proof of *11·27: the dot before "Prop" is set low, like a comma; read as the dot.
- PDF 207: "the propositions used.." shows a second, fainter dot; read as a speck, one full stop.
- PDF 210, *11·56: the ":." after ⊢ is worn (an extra upper dot); read as ":.".
- PDF 211, proof of *11·6, last line: the ":." after "(∃y)" has its lower dot like a comma; read as ":.".
- PDF 211, proof of *11·7, third line: specks next to a dot and over a y; ignored.
- PDF 212, line (7) of the proof of *11·71: the ":." after "Hp . ⊃" is worn, with an extra dot; read as ":.".

## Looks wrong in the original (kept as printed)

- PDF 209, proof of *11·52, last line: "⊢ : (2) . Transp . *11·22 . ⊃ ⊢ . Prop". The page prints a colon after
  the first ⊢, where every other final line has a dot. It is kept as printed, with a comment. It is not an error of
  substance.

## Unreadable

Nothing.

## a / α and other look-alikes

No a or α in this entry. Every "v" between propositions is the disjunction sign (`\vee`), as conventions.md says. χ and x
were told apart by shape on each zoom (χ descends below the line).

## Renumbered divisions

None.

## Conventions to add

- **Proofs (Dem.):** `<p><em>Dem.</em><md>...</md></p>` inside the proposition's `paragraphs`, one `mrow` per printed
  line, `\amp` before the sign the page aligns, `\text{[*10·1]}` for the bracketed reference, `\tag{n}` for step
  labels, `\text{Hp}`, `\text{Prop}`, `\text{Transp}` and so on for the abbreviations.
- **Star numbers inside mathematics:** `\text{*10·1}` (ASCII `*`, U+00B7 `·`), not an `xref`.
- **Summary of *N:** a `paragraphs` titled "Summary of *N". Propositions restated in it are plain `p`s with the
  number run in and no `xml:id`.
- **Substitution:** `\frac{new}{old}` after the reference it applies to.
