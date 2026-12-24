# Notes: *85. Miscellaneous Propositions (star-85)

PDF pages 577–587, printed pages 525–535. File: `source/entries/star-85.ptx`.

## What was done

- **Pass 1.** Read every page image beside the OCR (`./scan pagetext`) and wrote `manifest.md`.
  The OCR's "[set sideways on the page: …]" lines on PDF 579, 585 and 586 are not sideways
  text. They are the OCR's scraps of lines it read out of order (*85·13, *85·6, *85·71, *85·72),
  and those lines were transcribed from the image in their right places.
- **Pass 2.**
  - Prose is from the OCR, checked against the image.
  - Every formula is read from 270–300 dpi zooms, and one spot (*85·72) at 600 dpi.
  - The layout follows `star-84.ptx`, the house style of *80–*84:
    - the summary is a titled `paragraphs`;
    - each proposition is a `paragraphs` titled with its printed star number, id `star-85-prop-85-NNN`;
    - demonstrations are `<em>Dem.</em>` and an `md` with one `mrow` per printed line;
    - labels (1), (2), … are hand tags;
    - references in square brackets inside proofs are `\text{…}`;
    - references in prose are xrefs.
- **Pass 3.** `./scan validate` is clean and every reference has its target.

Displays were counted page by page against the scan; the file has every one:
- PDF 577: 2
- PDF 578: 10
- PDF 579: 13 (3 restatements, *85·1 to ·13)
- PDF 580: 7
- PDF 581: 13
- PDF 582: 9
- PDF 583: 10
- PDF 584: 9
- PDF 585: 10, with the Note's display
- PDF 586: 10, with the Note's second display
- PDF 587: 2

## References

- **Inside *85:** xrefs.
- **Into entries already in the book:** xrefs to existing ids. These are star-42-prop-42-1 and
  star-42-prop-42-11 (the "notes to *42·1·11", PDF 577) and star-84-prop-84-412 (PDF 586).
- **Into later volumes:** printed text plus an `XREF` comment. These are *258 (PDF 578),
  *173·14 (579), *97·31 (579), *114·301 (583), *111·3 (586) and *111·313 (587).
- **Compound numbers:** printed forms like "*85·53·54", "*85·61·63" and "*85·31·32·33·34" are one
  xref per number, the printed text split as "*85·53" + "·54".

## Judgments for the reviewer

1. **↧ of *85·5 (PDF 578, 579, 584, 585).** P↧y, P↧“α, ε↧“κ and so on are written
   `\downfrombar`, as in the List of Definitions (85·5). That is a downward arrow with a bar
   across the top. The plain arrow in ↓y“P→‘y, x↓y and ↓β“β is the couple arrow of *55,
   `\downarrow`. Each was told apart on the zooms by the bar.
2. **κ↿P̆_Δ in *85·22 (PDF 580).** The sign between κ and P̆_Δ has its barb at the top pointing
   left, so it is ↿ (`\upharpoonleft`). "M↾" standing alone as a relation is written `M{\upharpoonright}`.
3. **Dotted signs.** All were read on zooms:
   - ⊂̇ in *85·22 (4), *85·244, *85·3, *85·31 (3)(4) and *85·81;
   - ∩̇, Λ̇ and ∃̇ in *85·31, ·32, ·4, ·41 and ·42.

   Undotted ∩, Λ and ∃ are where the page prints them undotted (*85·32's hypothesis, *85·41 line 2).
4. **s and ṡ.** Each was read on a zoom. Plain s is in, for example, *85·243 (1)(2), *85·32's
   hypothesis and *85·81's hypothesis.
5. **Faint marks, kept at their sensible reading with a comment:**
   - *85·1 (1), PDF 579: a speck beside the dot before ⊃_α.
   - *85·25, PDF 581: the Δ of the last P_Δ is broken.
   - *85·55, line [*3·42.*11·11], PDF 584: a faint speck above the dot before ⊃_{x,y}.
   - *85·601 (9), PDF 585: a speck after "*71·54".
   - *85·81, line [*41·11.*13·195], PDF 587: the D of ṡ‘D‘R is damaged.
6. **The Note to *85·63 runs onto page 534.** The page comment for PDF 586 sits inside that paragraph.
7. **Footnote "Vol. LIX."** "LIX" is in small capitals; it is typed as plain capitals, with a comment.

## What looks wrong in the original (kept as printed)

- *85·72 (PDF 586): the hypothesis reads "(S“β)↿S ε 1→1 : β ε λ . ⊃_β …".
  - β appears before the clause that binds it, and the proof uses S̆“S“λ = λ (*74·171), which
    suggests "(S“λ)↿S" may have been meant.
  - The page clearly prints β (600-dpi zoom), so it is kept as printed, with a comment.

## Renumbered divisions

None.

## Conventions to add

- The relational sum ṡ (*41·02) is written `\dot{s}`. This entry and the List of Definitions both use it.
- The sign of *85·5 (↧) is `P \downfrombar y`, the macro already in main.ptx. The couple arrow of *55
  stays `\downarrow`.
