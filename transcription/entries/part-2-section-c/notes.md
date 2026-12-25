# Notes: part-2-section-c (Section C, printed pp. 418-419, PDF 470-471)

## What was done
- Pass 1: read both pages and their OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/part-2-section-c.ptx`: prose from
  the OCR checked line by line against zooms; every formula read from zooms
  (`zoom/p470a-c`, `zoom/p471a-d`). Page comments for 418 (PDF 470) and 419 (PDF 471).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure
- Chapter title as the job gives it; the printed two-line heading is in a comment.
- The italic "Summary of Section C." heading runs to the end of the entry and is a titled
  `paragraphs` (`part-2-section-c-summary`), following `part-1-section-e` and `star-65`.
- Display count: PDF 470 has 3, PDF 471 has 5; the file has 8 `md`. The lead-in words that
  stand at the left margin on a display's line ("whence", "*i.e.* when", "We put") are
  set as prose before the display.

## Cross-references
- `*37·77·771·772·773` → four custom xrefs to `star-37-prop-37-77`, `-771`, `-772`, `-773`
  (PDF 471).
- `*53·61` to `*53·641` → custom xrefs to `star-53-prop-53-61` and `star-53-prop-53-641` (PDF 471).

## Judgments for the reviewer
- PDF 470: the sine is written `\sin` (upright, as printed); "sin with a left arrow" is
  `\overleftarrow{\sin}\text{‘}x`.
- PDF 470: "one-many" in display (1) is upright prose inside the formula: `\text{one-many}`.
- PDF 470: in the list of one-many relations, C is italic (field), D upright, Cnv, sg, gs, Cl,
  Rl upright, p, s, ṗ, ṡ, I italic, the last item is iota with a breve (`\breve{\iota}`), as
  on PDF 471 as well. Each item is its own `<m>`.
- PDF 470: "a *many*-valued function", "a *one*-valued function": only "many" and "one" are
  italic on the page, so only they are `<em>`.
- PDF 471: the closing quotation mark of "α is similar to β." stands after the full stop,
  and on PDF 470 the comma of "y=sin⁻¹x," inside the quotation marks: kept so.
- PDF 471: display (8) is the definition of *70·01 printed without its number here; it is
  left unnumbered, with a comment.

## Faint marks (kept at their sensible reading)
- PDF 470, last line: a speck over the second c of "occur" (the OCR's "octur"); transcribed
  "occur", with a comment.

## Looks wrong in the original
Nothing.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
None needed; the entry uses the choices of conventions.md and of star-70 to star-72
(`\alpha \rightarrow \beta`, `\mathrm{Cls}`, `\breve{\iota}`, `R_{\in}`, `\sm`).
