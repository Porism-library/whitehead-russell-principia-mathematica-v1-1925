# Notes: *52. The Cardinal Number 1 (star-52)

Printed pages 347–351, PDF 399–403.

## What was done

- Pass 1: read every page image with the OCR from `./scan pagetext 399 403`; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; all mathematics read from
  275–300 dpi zooms of every proposition and demonstration (`zoom/`), and a 600 dpi zoom where a
  mark was in doubt. Structure and notation follow *50 and *51: a titled `paragraphs` per star
  number (`xml:id` `star-52-prop-52-NNN`), the Dem. as `<em>Dem.</em>` and an aligned `md`, hand
  tags (1), (2), …, and bracketed citations as `\text{[*NN·NN]}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan (enunciation and Dem. counted separately):
  PDF 399: 7 (five in the Summary, *52·01, *52·1); 400: 20; 401: 11; 402: 11; 403: 11. The file
  has the same counts. One formula on PDF 401 (in the paragraph after *52·4) is printed in the
  line of text and is an `<m>`.

## Looks wrong in the original (kept as printed)

Nothing.

## Faint marks (sensible reading kept, comment in the file)

- PDF 401, *52·23 Dem., fourth line: the page shows "⊢,. *52·21"; a speck before the dot after the
  assertion sign. Read as "⊢ .".

## Judgments for the reviewer

- Breves (converse of ι), each checked on the zoom: *52·15, ·17, ·173, ·6 (last member and Dem.
  line 4), ·601 (every ι in the enunciation and Dem.), ·61, ·62 (both sides and Dem. line 1
  "x = ῐ‘β") carry the breve over the ι. In *52·172 "ι‘ῐ‘α" the breve is on the second ι only.
- *52·13 and its Dem.: "α ι x" (ι as a relation between α and x), as *51·1 writes it.
- *52·21 Dem.: the subscript of ⊃ is α (checked at 600 dpi, PDF 400).
- *52·14, ·3, ·31: the double inverted comma (ι“V, ι“α) is written `\iota\text{“}`.
- *52·23: "∃ ! −1" and "Λ ε −1" (complement of 1) are written `\exists ! -1`, `\Lambda \in -1`.
- *52·45 Dem.: the substitution "*51·236 (x, y, γ over z, x, β)" stands without brackets on the
  page and is written `\text{*51·236}\, \dfrac{x, y, \gamma}{z, x, \beta}`; *52·61's bracketed
  citation is `\left[\text{*52·601}\, \dfrac{x \in \beta}{\phi x}\right]`, as *50 and *51 do.
- *52·602's citation is printed on its own line, right-aligned: a two-row display.
- Alignment: each Dem. line has one `\amp`, at the printed alignment point of most lines (the
  "⊃ ⊢" or the "≡"); lines that do not share it (opening and closing lines) end with `\amp`, as
  in *50 and *51. A few lines whose printed alignment point differs from the others (e.g. *52·13
  line 4, *52·6 line 4, *52·601 lines 2–3, *52·7 line 7) are approximated; the gap in *52·7
  line 3 ("Hp .   ⊃") is a `\quad`, and line 7 is pushed right with `\qquad`s.
- "1 (α)" and "ξ ε 1 (Indiv)" in the Summary: the letter after 1 is α (the text also says "the
  type α"); "Indiv" is upright, `\text{Indiv}`.

## References

- "(cf. *65)" (PDF 399) is an `xref` to the whole entry `star-65`.
- "from *52·4" (PDF 399) is an `xref` to `star-52-prop-52-4`.
- "Part III" (PDF 399) is left as plain text (a part of a later volume).
- Citations inside the demonstrations stay as printed text, as in the other entries.

## Renumbered divisions

None.

## Conventions to add

None new; the choices of *51 (`\breve{\iota}`, `x \sim\in \alpha`, `\neq`) were followed.

## Unreadable

Nothing.
