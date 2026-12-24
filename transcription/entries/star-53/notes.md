# Notes: *53. Miscellaneous Propositions Involving Unit Classes (star-53)

Printed pages 352–358, PDF 404–410.

## What was done

- Pass 1: read every page image; the OCR (`./scan pagetext 404 410`) is very poor on these
  pages (the Summary came out as a "sideways" block, most formulas garbled), so it served only
  as a check on the prose. Manifest in `manifest.md`.
- Pass 2: prose and all mathematics read from 270 dpi zooms covering every proposition and
  demonstration (`zoom/`), with 500–800 dpi zooms where a mark was in doubt. Structure and
  notation follow *52 (and *40, *41, *50, *51): a titled `paragraphs` per star number
  (`star-53-prop-53-NNN`), `<em>Dem.</em>` and an aligned `md`, hand tags (1), (2), …,
  bracketed citations as `\text{[*NN·NN]}`, substitutions as `\left[\text{*53·31}\, \dfrac{s}{R}\right]`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page (enunciation, Dem. and the second proof each one display):
  PDF 404: 8 (Summary); 405: 17; 406: 12; 407: 10; 408: 14; 409: 12 (plus the end of *53·4's
  Dem., which is part of the display begun on 408); 410: 16. The file has the same. Formulas
  printed in the lines of the prose are `<m>`.

## Looks wrong in the original (kept as printed)

- PDF 405, *53·14 Dem.: the last line "= p‘κ ∩ α" ends without ". ⊃ ⊢ . Prop". Kept.

## Faint marks (sensible reading kept, comment in the file)

- PDF 405, *53·14 Dem. line 2: a small slanting stroke above and right of the ∩ in "p‘κ ∩ α"
  (600 dpi); not a centred dot, and κ is a class of classes, so read as ∩.
- PDF 410, *53·63: a speck before the assertion sign (".⊢") and a small mark over the second
  reversed D; ignored.
- PDF 409, *53·601 Dem. line 2: the closing brace after "β = Λ" is worn and looks squarish;
  read as "}" to match the opening brace and *53·6.

## Judgments for the reviewer

- Breves over ι (converse), each checked on the zoom: *53·2 (enunciation and Dem.), ·21,
  ·222 (enunciation, Dem. line 1 both sides, line 2 "x = ῐ‘ι‘y"), ·23 (enunciation, Dem. line 3),
  ·4 (last member, Dem. line 6). The breve sits high above the ι in this typeface.
- Dotted signs: *53·03, ·12, ·16, ·21 ṗ; *53·04, ·13, ·17, ·181, ·21 ṡ; ∩̇ in *53·12, ·16 and the
  Summary; ∪̇ in *53·13, ·17 and the Summary; Λ̇ in *53·181, ·51, ·53, ·6; ∃̇ in *53·51, ·53.
  The minus in *53·181 is undotted (600 dpi).
- *53·221 Dem. line 1: "α ι z" (ι as a relation), as in *52·13.
- Arrows: Summary, *53·3–·4, ·6–·64: → and ← over R written `\overrightarrow{R}`,
  `\overleftarrow{R}`; in *53·63–·641 the arrow is over the R inside "D‘R" (domain of R⃗),
  `\mathrm{D}\text{‘}\overrightarrow{R}`.
- Summary: the sign in "ι‘x ↑ ι‘y" and "ι‘R ↑ ι‘S" is a full up-arrow (800 dpi), `\uparrow`
  as in *50. "α → β" (PDF 409) is `\alpha \rightarrow \beta`, as in the List of Definitions.
- "Rel" (*53·51) and "Cls" upright: `\mathrm{Rel}`, `\mathrm{Cls}`; "Similarly" in *53·6's
  Dem. is `\text{Similarly}` inside the display, where the page sets it.
- Alignment follows *52: one `\amp` per Dem. line at the printed alignment point; lines not
  sharing it end with `\amp`. Printed gaps (e.g. *53·18 line 4, *53·231 lines 2–3, *53·601 line
  1, *53·61 lines 1–2, *53·2, ·31, ·4 last lines) are `\quad`/`\qquad`, approximately.
- *53·4's demonstration runs from PDF 408 onto 409; the page comment for 357 is inside the
  `md`, between the `mrow`s, as *52 did.

## References

- "defined in *40" (PDF 404): `xref` to `star-40`.
- "as to *53·1", "as to *53·12" (PDF 405): `xref` to `star-53-prop-53-1`, `-12`.
- "*88·47" (PDF 406), "*83·731" (PDF 407), "*70" (PDF 409), "*70·12" (PDF 410): those entries are
  placeholders, so the printed words with an `XREF` comment.
- "*91·55 and *97·46" (PDF 405), "*116·71" (PDF 408): later volumes; plain text.
- Citations inside the demonstrations and the bracketed proofs stay printed text, as in *52.

## Renumbered divisions

None.

## Conventions to add

None new.

## Unreadable

Nothing.
