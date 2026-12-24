# Notes: *81. Selections from Many-One Relations

Printed pages 496–500, PDF 548–552. File `source/entries/star-81.ptx`.

## What was done

- Pass 1: read the five pages and their OCR; wrote `manifest.md`. The entry starts with its
  heading at the top of PDF 548 and ends half way down PDF 552 (the rest of 552 is blank;
  *82 starts on PDF 553).
- Pass 2: transcribed the prose from the OCR, checked against zooms. All mathematics was read
  from zooms at about 280 dpi (the OCR of the formulas is useless). Kept the layout of *80:
  a titled `paragraphs` for the Summary (`star-81-summary`), then one titled `paragraphs` per
  proposition (`star-81-prop-81-NNN`, title = printed number, PreTeXt numbers none),
  demonstrations as `<em>Dem.</em>` followed by an aligned `md` with hand tags `\tag{n}`.
  The four propositions restated in the Summary are plain `p` + `md` with the printed number
  as text, as in *80.
- Page comments `<!-- page N (PDF M) -->` at each page start; the page turn 551/552 falls
  inside the demonstration of *81·26, so its comment is between two `mrow`s.
- Pass 3: `./scan validate` is clean, and every reference has a target.

Displays per page (counted against the scan): PDF 548: 8; 549: 10; 550: 5; 551: 9 (the
last one, the Dem. of *81·26, continues onto 552); 552: 4 more. The file matches.

## References

- "the introduction to this section" (PDF 548): `xref` to `part-2-section-d` (Section D's
  introductory entry, not yet transcribed), with the printed words as the link text.
- "*84" (PDF 548): `xref` to `star-84`.
- "*71·181" (PDF 548): printed text + `<!-- XREF: *71·181, in star-71 -->`.
- The star numbers cited inside the demonstrations, in brackets and after "⊢ .", are kept as
  text inside the mathematics, as in *80 and the other entries.

## Judgments for the reviewer

- **The ↿ sign standing alone, *81·221 (PDF 551)**: "P_Δ‘κ = ↿(P↾κ)“D“P_Δ‘κ", and the same in
  the Dem.: the ↿ of α↿R used as the functional sign of *38 with its left operand left
  empty (by *38·131, cited there). Written `{\upharpoonleft} (P \upharpoonright \kappa)\text{“}…`.
- **⩀ in *81·14 and *81·2 (PDF 548, 549)**: a ∩ with a dot above, read as the relation
  product `\mathbin{\dot\cap}`; "D‘R ↑ κ" is α↑β of *35, `\uparrow`.
- **R ⋐ P** (⊂ with a dot inside, PDF 548 *81·1 Dem., PDF 550 *81·212 Dem.): `\mathrel{\dot\subset}`.
- **ι‘R‘y in *81·15 and *81·23 (PDF 549, 551)**: the zoom shows no breve over R here (R‘y, not
  Ř‘y), while *81·11–·13 have Ř‘x with a clear breve. Kept as printed; it agrees with *53·31.
- **P“κ with and without an arrow**: the prose and *81·3 have the arrow (P→“κ); the last term
  "μ ⊂ P“κ" in *81·22, ·211, ·212 and *81·3 Dem. (2) has none. Each read on the zoom and kept.
- **ε in the prose, PDF 548**: "the case of ε" is membership, written `<m>\in</m>` per the conventions.
- Line breaks and indents inside demonstrations follow the page; the alignment points (`\amp`)
  are typographic choices, put before the first ⊃ of the main clause or after the bracketed
  reference.

## Faint marks (kept at the sensible reading)

- PDF 549, *81·2 Dem. line (2): a faint ")" to the right of "= S", a speck; not transcribed
  (comment in the file).
- PDF 551, *81·24 Dem. first line: a small stroke under the ↓ of "(R‘y)↓y", a speck; not
  transcribed (comment in the file).

## Looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- The ↿ of α↿R used alone as a functional sign (*38-style, "↿(P↾κ)“…", PDF 551): `{\upharpoonleft}`.
- ⩀ (dotted ∩ between relations): `\mathbin{\dot\cap}` (as in *80). The book's list names
  `\dot\cap`; the `\mathbin` wrapper follows *80.
