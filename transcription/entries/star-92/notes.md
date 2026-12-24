# Notes: *92. Powers of One-Many and Many-One Relations

Printed pages 573-578, PDF 625-630. The entry runs from its heading at the top of PDF 625
to the last line of PDF 630 ("= R* ∪̇ R̆* : ⊃ ⊢ . Prop"); *93 begins on PDF 631. No page is
shared with a neighbour.

## What was done

- Pass 1: read the skill, scans.md, pitfalls.md, identifiers.md and conventions.md; read the
  OCR (which is useless for the formulae) and every page image; manifest written.
- Pass 2: every formula read from 260-600 dpi zooms (each page in three or four zooms, and
  600 dpi on the breve of *92·161, the union in *92·18 and the dense line of *92·34). Markup
  follows the house style of *90 and *91: each proposition a titled `paragraphs`
  (`star-92-prop-92-NNN`, title the printed number), the summary a titled `paragraphs`
  (`star-92-summary`), summary restatements as `xref`s to the propositions, demonstration
  labels as hand `\tag{n}`, bracketed references in demonstrations as `\text{[...]}`.
- Pass 3: `./scan validate`: clean, every reference has its target.

Counts: 41 numbered propositions (*92·1 to *92·34; see the manifest's table), 16 with a
demonstration; summary with 2 displays in prose and 5 restated propositions.

## Judgments for a reviewer

- Dotted and plain signs. ⊂ with a dot (relations) is `\mathrel{\dot\subset}`, plain ⊂ between
  classes (Potid‘R ⊂ 1 → Cls, Ɑ‘R ⊂ D‘R) is `\subset`; ∪ with a dot between relations is
  `\mathbin{\dot\cup}`, while "Potid‘R ∪ Potid‘R̆" in *92·18 and *92·181 (PDF 628) is a plain ∪
  (union of classes; checked at 600 dpi on *92·18).
- Limited relations: R↾β is `\upharpoonright` (barb right); "(Ɑ‘R)↿R*", "(Ɑ‘Q)↿T" in *92·111,
  ·113, ·131, ·147, ·161 (PDF 626-628) have the barb on the left, `\upharpoonleft`, as the
  conventions file describes α↿R.
- *92·33's demonstration runs over the page (PDF 629-630); it is kept as one display with the
  page comment between its lines.
- In the fraction of *92·33's line "⊢ . (2) . (3) . *91·17 (R ∪̇ R̆, S ⊂̇ R* ∪̇ R̆*)/(R, φS)"
  (PDF 630) the spacing of the denominator only approximates the page, where "R," stands
  under "R ∪̇ R̆," and "φS" under "S ⊂̇ R* ∪̇ R̆*".
- Brackets printed on their own line after a statement ([Proof as in *92·11], [*92·13·146],
  [*92·15 . *91·34]) are prose after the display, with `xref`s to propositions of this entry and
  `<!-- XREF -->` for *91·34. Brackets printed on the statement's line are `\text{}` inside the
  display, as in *91.
- "On this proposition, compare the remarks on *91·271 in the introduction to *91" (PDF 625):
  *91·271 is written as printed with `<!-- XREF: star-91-prop-91-271 ... -->`; *91, *96, *97 are
  `xref`s to the chapters.
- "[*90·15.*23·58]" (PDF 629) and "[*50·65.*71·192.*72·59·591]", "[*35·412.*91·502]" (PDF 630)
  are printed without spaces round the dot; written with the spaced dot used elsewhere.

## Looks wrong in the original (kept as printed)

- *92·161 (PDF 628, second line): the breve stands over the R of "T ε Potid‘R̆" and not over
  the Q of "Q | P" that follows (600 dpi). By analogy with *92·16 one expects
  "T ε Potid‘R : Q̆ | P = ...". Kept as printed, with a comment.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None: every glyph was covered by conventions.md and the practice of *90/*91.
