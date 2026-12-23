# Notes: *23. Calculus of Relations (star-23)

PDF 265–267 (printed pages 213–215). Transcribed into `source/entries/star-23.ptx`.
`./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: read the three page images with the OCR beside them (the OCR of the formulas is
  useless, as expected); manifest in `manifest.md`.
- Pass 2: the one prose paragraph from the OCR, checked against a 278-dpi zoom; every
  formula read from 300-dpi zooms of bands of five to seven lines (zooms in `zoom/`), the
  number "*23 35" at 600 dpi. Built in the house style of *20–*22: summary as a titled
  `paragraphs` (`star-23-summary`); each definition and proposition a titled `paragraphs`
  with the printed star number as title and id `star-23-prop-23-NNN`; PreTeXt numbers none.
- Display count per page, checked against the file: PDF 265: 26; 266: 40; 267: 13
  (79 `md`s in the file).
- Pass 3: whole-book validation clean. No HTML/PDF build (left to the worker/reviewer).

## References

- Whole entries: *22 (three times in the summary, once after the definitions) → `star-22`;
  "Section D" → `part-1-section-d` (the entry holding Section D's opening page).
- No references into other entries' items; none within the entry.

## Renumbered divisions

None.

## Looks wrong in the original

Nothing kept as a misprint.

## Faint marks read at their sensible reading

- PDF 265, "*23 35.": the point between 23 and 35 is not printed (a gap only, 600 dpi).
  Title written *23·35, with a comment.
- PDF 266, *23·45: a speck below the final T; ignored. *23·54: a speck beside the final
  ⊂̇; ignored.

## Judgments for the reviewer

- The dotted signs follow the conventions (`\dot\cap`, `\dot\cup`, `\dot{-}`,
  `\mathrel{\dot\subset}`), wrapped in `\mathbin{...}` when binary so that they space as
  operators (as appendix-b does); prefix negation −̇R is a bare `\dot{-} R`.
- PDF 265, *23·351 "⊢ . −̇R ≠ R": the sign is = with a vertical stroke, written `\neq` as
  in *13 and *22.
- PDF 265, *23·35 "x −̇R y" is written `x \dot{-} R y` (the page sets −̇R between x and y
  with no brackets).
- PDF 265, "Similar remarks apply to these definitions as to those of *22." is a plain
  `p` between *23·05 and *23·1 (not inside *23·05's block), since it comments on all
  five definitions.
- PDF 266: the numbers pass from *23·66 to *23·68; no *23·67 is printed (noted in a
  comment, not a misprint to correct).
- PDF 267, *23·95: the existential sign is the turned E, `\exists`.
- "Section D" is linked to `part-1-section-d`, the entry for the opening page of Section D.

## Conventions to add

- Binary dotted signs as `\mathbin{\dot\cap}`, `\mathbin{\dot\cup}`, `\mathbin{\dot{-}}`;
  prefix relational negation as `\dot{-} R` (as the List of Definitions writes it).
