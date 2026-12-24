# Notes: *82. Selections from Relative Products

Printed pages 501–507, PDF 553–559. File `source/entries/star-82.ptx`.

## What was done

- Pass 1: read the seven pages and their OCR; wrote `manifest.md`. The entry starts with its
  heading on PDF 553 (the top of that page is blank) and ends with the Dem. of *82·53 on PDF 559;
  the rest of 559 is blank apart from show-through of the next leaf. *83 starts on PDF 560.
- Pass 2: prose from the OCR, checked against zooms; all mathematics read from zooms at about
  275 dpi, and a few places at 430–600 dpi (the OCR of the formulas is useless, and on PDF 554 it
  is partly "sideways"). Layout follows *80 and *81: a titled `paragraphs` for the Summary
  (`star-82-summary`), one titled `paragraphs` per proposition (`star-82-prop-82-NNN`, title =
  printed number, PreTeXt numbers none), `<em>Dem.</em>` followed by an aligned `md` with hand
  tags `\tag{n}`. The two propositions restated in the Summary (*82·272, *82·32) are plain
  `p` + `md`, their printed number an `xref` to the proposition.
- Page comments `<!-- page N (PDF M) -->` at each page start; the turns 502/503 (inside the
  Dem. of *82·231) and 504/505 (inside the Dem. of *82·32) fall between two `mrow`s.
- Pass 3: `./scan validate`: clean; every reference has its target.

Displays per page (counted against the scan): PDF 553: 6; 554: 8 (the last continues onto 555);
555: 9; 556: 12 (the last continues onto 557); 557: 7; 558: 9; 559: 2. The file matches.

## References

- "*85" (PDF 553): `xref` to `star-85`.
- "*62·26" (PDF 553): printed text + `<!-- XREF: *62·26, in star-62 -->`.
- "*114·5" (PDF 557): Volume II, not in this book: printed text + XREF comment.
- "(*82·4·41·411·42)" and "*82·43" (PDF 557): `xref`s to the propositions of this entry, the
  compound number split into four adjacent xrefs so it prints as on the page.
- The star numbers cited inside the demonstrations and in the brackets after the propositions
  are kept as text inside the mathematics, as in *80 and *81.

## Judgments for the reviewer

- **The functional signs of *38**: "| Q“P_Δ‘Q“λ", "|(Q↾λ)“…" and "T |“P_Δ‘λ" (PDF 553, 555,
  556, 557, 558) written `| Q\text{“}…` and `T |\text{“}…`, as *38/*43 wrote `| S\text{“}\lambda`.
- **D‘(Q̆)_ε and D‘Q_ε**: the subscript ε is the membership sign of R_ε (*37·02), written
  `(\breve{Q})_{\in}` / `Q_{\in}` per the conventions. *82·241 and *82·272 print D‘(Q̆)_ε (with
  breve and brackets); *82·291, ·33, ·52, ·53 print D‘Q_ε (no breve) – each read on a zoom
  (PDF 556 at 430 dpi for *82·291) and kept.
- **↿ vs ↾**: "λ↿Q̆" (*82·23, ·231, ·43) and "κ↿Q" (*82·28 ff.) have the barb on the left
  (`\upharpoonleft`); "Q↾λ", "P↾κ" on the right (`\upharpoonright`).
- **T‖Q̆** in *82·43 (PDF 558): two strokes, `\Vert`.
- **Substitution notation** in *82·43 Dem. (PDF 558): "*82·27 λ,κ/κ,λ", "(1) λ↿Q̆/Q",
  "(3) T|P/P" written with `\frac`, as earlier entries do.
- **Arrows**: P→“κ and R→“κ in *82·53 have the arrow; the last term "μ ⊂ P“κ" has none (as in
  *81). ε|Q→ = Q and ε_Δ‘Q→“λ in the Summary (PDF 553) have the arrow over Q only.
- **D vs Ɑ**: read on each zoom; e.g. *82·43 Dem. line (2) "λ ⊂ D‘(λ↿Q̆)" upright D, *82·52
  Dem. "λ = μ ∩ Ɑ‘Q" reversed.
- Line breaks and indents inside demonstrations follow the page; the alignment points (`\amp`)
  and `\qquad` runs are typographic choices.

## Faint marks (kept at the sensible reading)

- PDF 557, *82·4 Dem. third line: "⊢ . . *80·33" – the second dot is small and low, a speck;
  transcribed as one dot (comment in the file).
- PDF 554, *82·23 Dem.: a smudge between "*80" and "·291"; read *80·291.

## Looks wrong in the original

- PDF 558, *82·43 Dem. line (1): "⊢ . *82·27 λ,κ/κ,λ . ⊃ ⊢ : Q ε 1 → 1 . λ ⊂ D‘Q . κ = Q̆“λ . ⊃ …"
  – the substitution in *82·27 would give "Q↾κ ε 1 → 1"; the page prints "Q ε 1 → 1" (zoomed at
  430 dpi). Kept as printed, comment in the file.

## Unreadable

Nothing.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- The functional signs "| Q“…" and "T |“…" (*38's R| and |S applied with “): a plain `|`
  before or after the letter, `| Q\text{“}\kappa`, `T |\text{“}\kappa` (follows *38, *43).
