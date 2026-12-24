# Notes: *50. Identity and Diversity as Relations (star-50)

Printed pages 333–339, PDF 385–391.

## What was done

- Pass 1: read every page image with `./scan pagetext 385 391`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; all mathematics read from 270–300 dpi
  zooms of every proposition and demonstration (zooms in `zoom/`), 600–900 dpi where a mark was in
  doubt. Structure and notation follow the house style of *41 and *43 (titled `paragraphs` per star
  number, `xml:id` `star-50-prop-50-NNN`, Dem. as `<em>Dem.</em>` + aligned `md`, hand tags (1), (2),
  citations of propositions inside brackets as `\text{[*NN·NN]}`).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count checked page by page against the scan (PDF 385: 13; 386: 16; 387: 11; 388: 10;
  389: 13; 390: 16; 391: 14, counting enunciation and Dem. separately).

## Looks wrong in the original (kept as printed)

- PDF 390, *50·56, Dem. line 3: "≡ . ∃̇ (α↑β) −̇ J ." The dotted existence sign has no "!" after it,
  unlike every other occurrence; confirmed at 900 dpi. Kept as printed, with a comment.

## Faint marks (sensible reading kept, comment in the file)

- PDF 387, *50·33 Dem. line 2: a small speck before the "v" in "xJy . v . xJz" could be taken for a
  second dot; at 600 dpi it is much smaller than the printed dots. Read as a single dot.

## Judgments for the reviewer

- PDF 390, *50·57 enunciation: the second "I" ("= I ∩̇ R↾α") has a heavy top serif that makes it look a
  little like "1", but it is slanted with serifs at both ends like the italic I (conventions: 1 is
  upright). Read as I; the demonstration's lines (1) and (2) have I in the same place.
- PDF 390, *50·58 Dem.: the first line is one line on the page; broken into two `mrow`s after the
  second "Λ̇ ." so that it fits the text block (typographic). Tag (1) on the second row.
- PDF 385, summary display "I = x̂ŷ(x = y) Df, / J = −̇I Df.": set as two aligned rows with the
  punctuation of "Df," / "Df." as printed (the later 50·01, 50·02 have "Df" without punctuation, also as printed).
- PDF 388, *50·41: substitution bracket "[(1) R̆, P̆ / R, P]" written
  `\left[(1) \dfrac{\breve{R}, \breve{P}}{R, P}\right]`; *50·43 "[*50·41 R̆/P]" likewise.
- The relation sign "∩ with a dot" is written `\mathbin{\dot\cap}` (conventions: `\dot\cap`; the
  `\mathbin` only gives it binary spacing, as appendix-b does for `\dot\cup`).
- The old not-equal sign (= with a vertical stroke), PDF 385–388, written `\neq`, as *13 does.

## References

- "(Part II, Section E)" (PDF 385): `xref` to `part-2-section-e`.
- "(Part V)", "(*174)" (PDF 385): Volume II, not in this book; printed text + XREF comment.
- "*24·52", "*24·1" (PDF 387): propositions in star-24; printed text + XREF comment.
- "(*50·33)" (PDF 387): `xref` to `star-50-prop-50-33`.
- Citations inside demonstrations (in mathematics) stay as printed text, as in the other entries.

## Renumbered divisions

None.

## Conventions to add

None needed beyond those already in use; possibly record `\mathbin{\dot\cap}` vs bare `\dot\cap`
for the book as a whole.

## Unreadable

Nothing.
