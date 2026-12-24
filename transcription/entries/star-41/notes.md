# Notes: *41. The Product and Sum of a Class of Relations (star-41)

PDF pages 367–371, printed pages 315–319.

## What was done

- Pass 1: read the five page images with the OCR text; manifest in `manifest.md`. The OCR
  is useless for the formulas (PDF 367, 369 and 371 come partly as "set sideways" garbage),
  so every formula was read from zooms (300 dpi; 600 dpi for the dotted signs of *41·17).
- Pass 2: `source/entries/star-41.ptx`, in the house style of star-40: the summary as a
  titled `paragraphs` (`star-41-summary`), each numbered proposition a titled `paragraphs`
  with the printed star number and id `star-41-prop-41-NNN`, the demonstrations as aligned
  `md` with the justification brackets in `\text{...}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (PDF 367: 18; 368: 23; 369: 13;
  370: 6; 371: 2).

## References

- Inside the entry, xrefs: *41·3 (twice in the summary), *41·43·44·45 (three xrefs, one
  per number, as star-40 did for *40·8·81), *41 itself.
- To other entries, xrefs: *40 (`star-40`), *40·3 (`star-40-prop-40-3`), "Part II,
  Section D" (`part-2-section-d`).
- Printed text with an `XREF` comment: *85·22 (star-85), *92·31 (star-92), *96·111
  (star-96); *162·32 and *166·461 are in Volume II, not in this book.
- References inside the demonstrations' brackets and the "[Proof as in *41·…]" brackets are
  plain text inside the mathematics, as in star-40.

## Judgments for the reviewer

- PDF 368, *41·341, ·342 and PDF 369, *41·351: the limiting sign stands with nothing before
  it (ṡ‘↾α“λ, ṡ‘⫡α“λ, ṡ‘↿M“κ). Written `\dot{s}\text{‘} {\upharpoonright} \alpha\text{“}\lambda`
  and the like, the sign braced so it is set as an ordinary symbol.
- PDF 368, *41·34 and ·342: α↿“λ (the ↿ followed by a double inverted comma) written
  `\alpha \upharpoonleft \text{“}\lambda`.
- PDF 369, *41·351: the s of ṡ‘↿M“κ shows a dot (read as dotted); the s of (s‘κ) on the
  right has none. *41·35: ṡ‘ on the left, s‘κ undotted on the right. Kept as printed;
  both readings agree with the sense (sum of a class of relations vs. of a class of classes).
- PDF 370, *41·5 and ·51: ṗ‘s‘λ|„“μ and ṡ‘s‘λ|„“μ, the inner s undotted, as printed.
- Dotted against undotted signs, each read on a zoom: dotted ∪̇ in *41·17, ·171 and *41·6
  (twice); dotted ∩̇ in *41·18, ·181, ·27; undotted ∩/∪ between classes λ, μ (·17, ·171,
  ·18, ·181, ·25) and in *41·45 (D‘ṡ‘λ ∪ ꓷ‘ṡ‘λ); undotted ⊂ in *41·16, ·161 (λ ⊂ μ) and
  *41·4, ·41, ·42; Λ undotted in "λ = Λ" (·2, ·21), Λ̇ and V̇ dotted elsewhere; ∃̇! dotted
  twice in *41·26, ∃! undotted in ·23, ·24, ·25.
- PDF 369, *41·42 Dem.: the line [*33·132] "⊃ : x ε C‘R ::" stands further right than the
  others on the page; kept with an `\hphantom` under the preceding line's prefix. Likewise
  the [*34·1] line of *41·5 (PDF 370).
- PDF 369, *41·35 Dem., first line: a speck before ≡ reads as the ordinary ". ≡ ." group.
- The "namely" display of the summary (PDF 367) is one display of three formulas separated
  by commas, as printed on one line.

## Renumbered divisions

None.

## Conventions to add

- Dotted p and s of *41 (ṗ‘λ, ṡ‘λ): `\dot{p}`, `\dot{s}`, as the List of Definitions
  already writes them.
- A limiting sign with no left operand (ṡ‘↾α“λ): brace the sign, `{\upharpoonright} \alpha`.

## Unreadable / wrong in the original

Nothing unreadable; no misprint found.
