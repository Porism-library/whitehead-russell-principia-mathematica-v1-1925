# Notes: part-2-section-d (Section D: Selections)

PDF pages 530–534 (printed 478–482). Source: `source/entries/part-2-section-d.ptx`.

## What was done

- Pass 1: read the five page images with the OCR text; manifest written.
- Pass 2: prose from the OCR checked line by line against the page images; every display and
  every inline formula read from zooms (`zoom/d530a` … `d534b`), the relation signs at 400–600 dpi.
  The whole entry is the italic-headed "Summary of Section D", a titled `paragraphs`
  (`part-2-section-d-summary`), as in part-2-section-a. Page comments for 478–482.
- Pass 3: `./scan validate`: clean; every reference has its target.
- Display count per page checked against the scan: 1, 5, 8, 4, 1 (19 `md`).
- No macros added to `main.ptx`; no figures.

## References

- Entries: *80, *81, *82, *83, *84, *85, *88 are `xref`s to `star-80` … `star-88`.
- Propositions: *88·36 → `star-88-prop-88-36`, *81·1 → `star-81-prop-81-1`, *84·14 → `star-84-prop-84-14` (all exist; validation confirms).
- *172 (PDF 532): `<!-- XREF: *172, Volume II, not in this book -->`.
- Footnote on PDF 534, "Cf. notes to *42·1·11": kept as printed text with
  `<!-- XREF: star-42, *42·1 and *42·11 ... -->`. Reading "*42·1·11" as the pair *42·1 and *42·11 is
  my interpretation (PM's habit of abbreviating a pair of numbers); reviewer to check.

## Judgments for the reviewer

- PDF 531 and 532: the sign in `R ⊂̇ ε`, `R ⊂̇ P`, `R ⊂̇ F` is the dotted inclusion (dot inside the ⊂, zoom d531b), written `\mathrel{\dot\subset}`; membership ε in `R ⊂̇ ε` and `Rl‘ε` is written `\in` as conventions.md says for every ε.
- PDF 531: the two displays for ε_Δ‘κ are printed with "and" in the left margin before the second; set as two displays with "and" between them in the paragraph.
- PDF 531: the four selective relations use a dotted ∪ (`\mathbin{\dot\cup}`), read at 400 dpi (d531d); the ∪ of `ι‘x ∪ ι‘y` on PDF 530 is undotted.
- PDF 533: `(P | Q)_Δ‘λ = | Q“P_Δ‘Q“λ`: the right side begins with a bare relative-product bar, as printed; written `{|}\, Q\text{“}...`.
- PDF 533: "Cl ex‘α" in Zermelo's axiom written `\mathrm{Cl}\,\mathrm{ex}\text{‘}\alpha`.
- PDF 533 footnote: "pp. 514—516" printed with a long dash; set as `<ndash/>` (a page range). "Vol. LIX." is in small capitals; written "LIX".
- Line-end hyphens: "repre-/sentatives" (PDF 531) joined; "well-/ordered" (PDF 533, 534) kept as "well-ordered", read as a hyphenated compound. The entry has no mid-line instance to settle it, and I did not check other entries; reviewer to confirm.
- Quotation marks are `<q>`; the full stop inside the closing quote is kept where printed ("P-selections from κ.", "selective relations of κ.", "Cls² excl.", "axiom.").

## Looks wrong in the original (kept as printed)

- PDF 532: "is therefore a selective class of P→“κ" — the text elsewhere says "selected class"; zoom d532c confirms the page prints "selective". Kept.

## Conventions to add

- `\in_\Delta` for the class of selections from κ (ε with a small triangle subscript), wrapped in braces (`{\in_\Delta}`) when it follows an operator or relation, so TeX spaces it as an ordinary symbol. (Already the practice in star-80 to star-88.)

## Renumbered divisions

None.
