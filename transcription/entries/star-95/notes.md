# Notes: *95. On the Equi-factor Relation

Printed pages 596–606, PDF 648–658. File `source/entries/star-95.ptx`.

## What was done

- Read job.yml, transcription/conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and
  the finished *93 and *94 (source, notes, review) for house style: titled `paragraphs` per
  proposition with the printed number, ids `star-95-prop-95-NNN`, demonstration hints as
  `\text{[*NN·NN]}` inside the display, hand `\tag`s for (1), (2), ...; bracketed references set
  on a line of their own as text with xrefs.
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against 270–280-dpi zooms line by line; every formula read
  from zooms (600 dpi for the doubtful marks listed below). The OCR of PDF 649, 654 and 656 was
  partly garbage ("set sideways"); those pages are upright and clean and were transcribed wholly
  from zooms.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added to main.ptx; no figures.

## Judgments for the reviewer

- **(P∗Q)**: written `(P \ast Q)`, as the List of Definitions already writes it (PDF 648 ff.).
  The ancestral (P‖Q)∗ is `(P \Vert Q)_*`, as R_* elsewhere.
- **Summary** (PDF 648–649): one `paragraphs`, titled "Summary of *95", ending at the rule on
  PDF 649; the definition displayed in the summary is repeated as *95·01 after the rule, as printed.
- **Footnote** (PDF 648) attached to "we put", where the asterisk stands. "Dft" in it is `<q>`.
- **Quoted formula** (PDF 657, after *95·65): the page sets “C‘P = P̆∗“B→‘P” as a display in
  quotation marks. Kept as a display (`md`), with the quotation marks as `\text{“}` and
  `\text{”}` inside the mathematics, since `<q>` cannot enclose a display. The opening mark is the
  same character as the book's double inverted comma operator; a reviewer may prefer another form.
- **The x {ṡ‘(P∗Q)‘R} y** of the summary (PDF 648) is in `<q>` with the mathematics inside.
- **Hp *95·304 etc.**: written `\mathrm{Hp}\, \text{*95·304}`.
- **Bracketed references on their own line** ([*95·302·303 . *34·36], [*95·304·22], [*95·33·211],
  [*95·34 . *93·32], [*92·15·151], [*95·41·22], [*95·36·361], [*95·52·6·601 . *41·43·44],
  [*95·63 . *93·274 . *33·181], [*95·63 . *93·36], and every "[Proof as in ...]") are text with
  xrefs, as in *94. The one with a substitution fraction (*95·132, PDF 649) is its own display.
  Brackets at the end of a formula's line ([*95·1], [*95·31·22], [*95·382 . *33·24 . *22·621],
  [*95·61 . *73·2]) are `\text{}` inside the display.
- **Negated membership** "∼ε" (PDF 655, *95·46, *95·47): `\sim\in`, the form most entries use.
- **=|=** (PDF 652–653, *95·38, ·381, ·382, ·383, ·46): `\neq`, as in *91.
- **Dotted ∃!, Λ̇**: read on each zoom; dotted ∃! where the subject is a relation (∃̇! R, ∃̇! S|R|T,
  ∃̇! M, ∃̇! P̆|R), undotted before a class (∃! Ɑ‘(...) ∩ ..., ∃! B→‘Q ∩ Ɑ‘R, ∃! D‘P ∩ D‘R).
- **Dotted minus** in "P = R ∸ R²" (PDF 657): `\dot{-}`.
- **Layout of continuation lines**: the page's indentation is imitated with `\qquad`s only.
- The relations of *38 in *95·23 Dem. (PDF 651): `(P |)`, `(| Q)`, as in *43.

## Faint or broken marks (kept at the sensible reading, commented in the source)

- PDF 653, *95·382 Dem. line (6): the colon after the first ⊃ has a worn upper dot (600 dpi);
  read ":", as in line (3).
- PDF 654, *95·43 Dem. first line: the point after "Hp" is printed low, like a comma; read ".".
- PDF 654, *95·44 Dem. last line: the page prints "*95:14" with a colon for the point; read
  *95·14.
- PDF 656, *95·52: a speck below the inverted comma of the first "D‘P"; not a sign.

## Looks wrong in the original (kept as printed)

- PDF 652, *95·37: no dot after "∃̇! R" at the end of the first line of the hypothesis (*95·36
  and *95·361 have one in the same place). Kept, with a comment.

## References outside the book or to other entries

- *301 (Volume II) and *257 (Volume III): printed text with `<!-- XREF -->` (PDF 648).
- Whole-entry reference *43: xref to `star-43`.
- Prose xrefs into *94 (94·53, 94·54), *73 (73·88, 73·71), *93 (93·32, 93·274, 93·275, 93·36),
  *92 (92·15, 92·151), *41 (41·43, 41·44), *34 (34·36), *33 (33·181) all resolve.
- Other entries still carry `<!-- XREF -->` to *95 (star-94: *95·23, *95·71; star-34: *95·31;
  list-of-definitions: 95·01). Their targets now exist: `star-95-prop-95-23`,
  `star-95-prop-95-71`, `star-95-prop-95-31`, `star-95-prop-95-01`. I could not edit those files.

## Renumbered divisions

None.

## Conventions to add

- Negated membership ∼ε: `\sim\in` (the majority form; a few entries write `\sim \in` or
  `\mathrel{\sim\in}`).
- A displayed formula printed inside quotation marks: `\text{“}...\text{”}` inside the `md`.
