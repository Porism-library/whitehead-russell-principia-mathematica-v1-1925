# Notes: *83. Selections from Classes of Classes

Printed pages 508–516, PDF 560–568. File `source/entries/star-83.ptx`.

## What was done

- Pass 1: read the nine pages and their OCR, and wrote `manifest.md`. The entry starts with its
  heading on PDF 560 (the top of that page is blank) and ends with the paragraph after *83·904 on
  PDF 568. The rest of 568 is blank apart from show-through. *84 starts on PDF 569.
- Pass 2: prose from the OCR, checked against zooms at 270 dpi. All mathematics was read from
  zooms at 270 dpi, and doubtful places at 420–600 dpi (*83·71 on PDF 561, *83·24 on PDF 562,
  *83·71 Dem. on PDF 566, *83·74 Dem. on PDF 567). The OCR of the formulas is useless. The layout
  follows *80–*82:
  - a titled `paragraphs` for the Summary (`star-83-summary`);
  - one titled `paragraphs` per proposition (`star-83-prop-83-NNN`, its title the printed number);
    PreTeXt numbers none of them;
  - each proof is `<em>Dem.</em>` followed by an aligned `md` with hand tags `\tag{n}`;
  - the 13 propositions restated in the Summary are plain `p` + `md`, and their printed number is
    an `xref` to the proposition.
- Page comments `<!-- page N (PDF M) -->` at the start of each page. Page 509 begins inside the
  Summary, and page 511 inside the paragraph after the *83·42 Dem. Page 514 begins with the
  sentence "The following proposition is used … (*115·14)", which is kept at the end of the
  *83·64 block, as the parallel sentence about *114·41 is kept in the *83·56 block.
- Pass 3: `./scan validate`: clean. Every reference has its target.

Displays per page, counted against the scan:

| PDF page | displays |
|---|---|
| 560 | 8 |
| 561 | 14 |
| 562 | 17 |
| 563 | 11 |
| 564 | 8 |
| 565 | 7 |
| 566 | 9 |
| 567 | 10 |
| 568 | 7 |

The file has the same number on each page.

## References

- *62, *80: `xref` to `star-62`, `star-80`. *62·2, *62·3, *80·2: `xref` to
  `star-62-prop-62-2`, `star-62-prop-62-3`, `star-80-prop-80-2` (all resolve).
- *120·62 (PDF 561), *114·41 (PDF 564), *115·14 (PDF 566): these are in Volume II, so they are the
  printed text with an XREF comment.
- References to this entry's own propositions are `xref`s:
  - ranges such as "*83·4—·44" are two xrefs joined by `<mdash/>`;
  - joined numbers such as "*83·8·81", "*83·43·44", "*83·73·731" and "*83·9·904" are two
    adjacent xrefs, so they print as on the page.
- "cf. note to *83·15" (PDF 560) is an `xref` to the paragraph after *83·15
  (`star-83-note-83-15`).
- The star numbers cited inside the demonstrations and in the brackets are kept as text inside
  the mathematics, as in *80–*82.

## Judgments for the reviewer

- **ῐ (breve over iota)**: read on zooms wherever it occurs. Places to check:
  - *83·42 (PDF 562): every ι in its Dem. has the breve, except in ι“α and ι‘{…}.
  - *83·71 Dem. (PDF 566): "D‘ῐ" in the line cited [*35·61] has the breve, and "Ɑ‘ι" in the next
    line has none (zoomed at 600 dpi).
- **↿ vs ↾**: these have the barb on the left (`\upharpoonleft`):
  - "α↿ῐ" in *83·42, its Dem. line (5), and the paragraph on PDF 563;
  - "D‘α↿ῐ" in *83·71 (PDF 561 and 566), checked at 600 dpi.

  "ῐ↾κ", "ε↾κ", "M↾κ" and the rest have the barb on the right (`\upharpoonright`).
- **Dotted signs**: the dotted cup ∪̇ (R ∪̇ S, R ∪̇ ῐ↾λ, … ∪̇ x↓α) is read as distinct from the
  plain cup of classes (κ ∪ λ, D‘R ∪ D‘S, ρ ∪ σ, μ ∪ s‘λ), each on a zoom. The other dotted
  signs:
  - ∩̇ in *83·55 and *83·57;
  - ∸ (dotted minus) in *83·24, ·51, ·52, ·55, ·57;
  - ⋐ (dotted inclusion) in *83·27 and *83·8 Dem.;
  - Λ̇ in *83·15, ·16 and the note after *83·15, and in the *83·55 and *83·57 Dems.;
  - ṡ (dotted s) in *83·25, ·26, ·66 Dem.
- **Functional signs of *38**: "(∪̇ ῐ↾λ)“…", "(∪̇ ῐ↾λ)‘R" (*83·57 Dem., PDF 564) and
  "(∪ s‘λ)‘μ", "(∪ s‘λ)“…" (*83·74 Dem., PDF 567) are written `(\dot\cup\, \breve{\iota}
  \upharpoonright \lambda)\text{“}…` and `(\cup\, s\text{‘}\lambda)\text{‘}…`. This follows the
  way *82 writes `| Q\text{“}…`.
- **E!!** (*83·22, PDF 562): written `E!!\, R\text{“}\kappa`.
- **s‘κ ↑ κ, t₁‘κ ↑ t₀‘κ** (*83·8 Dem., PDF 567): written `\uparrow`.
- **Line breaks and indents** inside the demonstrations follow the page. The alignment points
  (`\amp`) and the runs of `\qquad` are typographic choices.

## Faint marks (kept at the sensible reading)

- PDF 564, *83·57 Dem. line 2: a dot over the 5 of "*35·64". It is a speck, read as *35·64
  (comment in the file).
- PDF 566, *83·641 Dem.: a dot over ε in "ρ ε D“…" (line (2)), and a dot over "=" in
  "ε_Δ‘λ = Λ" (the line cited [*83·11]). Both are specks, read as the plain signs (comment in the
  file).

## Looks wrong in the original

- PDF 567, *83·74 Dem. line (1): the page prints "(∪ s‘λ)‘ D“ε_Δ‘κ", a single inverted comma
  followed by a space. Lines (2)–(3) and the parallel *83·57 line (1) have the double inverted
  comma before a class. Checked at 600 dpi and kept as printed, with a comment in the file.
- The numbering goes from *83·52 to *83·54 with no *83·53 (PDF 563). This is as printed and is
  noted in a comment.

## Unreadable

Nothing.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- **Negated membership "∼ε"** (Λ ∼ε κ, α ∼ε κ, μ ∼ε D“…): written `\sim\in`.
- **The class of selections from classes, ε_Δ**: written `\in_\Delta`, with membership as the base
  letter, as in *82's `\in_\Delta\text{‘}…`.
- **The dotted sum of relations ṡ** (*41): written `\dot{s}`.
