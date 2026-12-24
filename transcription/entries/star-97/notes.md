# Notes: *97. Analysis of the Field of a Relation into Families

PDF pages 675–686 (printed 623–634). File `source/entries/star-97.ptx`.

## What was done

- Pass 1: read the OCR text of all twelve pages and each page image; manifest written.
- Pass 2: prose from the OCR checked against the images; all mathematics read from zooms
  (270–300 dpi, 450–600 dpi where a mark was in doubt). Markup follows
  `transcription/conventions.md` and the house style of *88 and *93 (titled `paragraphs` per
  star number, `<em>Dem.</em>`, demonstrations as multi-line `md` with `\tag{n}`, citations
  inside demonstrations as `\text{[...]}`).
- One figure cropped (`assets/star-97-figure-1.pdf/.svg`, from PDF 675), not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Notation choices (conventions to add)

- **Double arrow over a relation (*97·01, the family of a term)**: `\overleftrightarrow{R}`,
  over the letter only, the subscript after it: `\overleftrightarrow{R}_*`,
  `\overleftrightarrow{R}_{\mathrm{po}}`. In the Note to *97·13 (PDF 677) the page prints
  "(R_*) not (R)_*", with the arrow over R both times; written `(\overleftrightarrow{R}_*)` and
  `(\overleftrightarrow{R})_*`, as printed.
- **Type *ω** (PDF 676, summary and footnote): `{}^*\omega`.
- **Substitution sign** (a formula written over another, as "*85·13 R̆_*/Q", "(1) y,x/x,y",
  "*97·34 B'R/α"): `\frac{...}{...}` after the reference.
- **⊂ with a dot inside** (*97·301 (2), *97·35 (4)): `\mathrel{\dot\subset}` as the conventions
  say; in *97·35 (4) it is followed by the membership relation ε, written `\in`.
- **Restriction signs**: in *97·31 the sign between (B'R) and Cnv'R_* has its barb on the
  left (α↿R), `\upharpoonleft`; in *97·3, ·301, ·35, ·44 and ·54 the barb is on the right,
  `\upharpoonright`. In *97·18 the sign has barbs at top and foot: the field-limiting sign
  `\fieldlim`.
- **E!** in *97·43: `\mathrm{E} !`.
- **=|= (not identical)** in *97·23: `\neq`, as in *93.

## Looks wrong in the original (kept as printed)

- PDF 684, *97·44: the hypothesis and the line cited from *97·4 print
  `∃! S̆''→B'R` and `S̆''→B'R = Λ`, the last R without a breve, though *97·4 itself (PDF 682)
  states `S̆''→B'R̆ = Λ` and *97·44 elsewhere has `→B'R̆`. Checked at 450 dpi: no breve.
  Kept as printed (comment in the file).
- PDF 679, *97·231 (1): the implication after "x ∈ C'R" has no subscript x, where the
  proposition itself has ⊃_x. Kept as printed.
- PDF 677, *97·1 Dem.: the first equivalence has "y ∈ C'R" where the proposition has
  "x ∈ C'R"; the next line, by *13·193, has x. This is the argument, not an error; noted only.

## Faint marks (kept at their sensible reading)

- PDF 677, *97·13 Dem., line [*51·15]: ends with a full point after "x"; kept (comment).
- PDF 678, *97·18 Dem. (1): a speck above the C, read as no sign (comment).
- PDF 680, *97·24 Dem. (2): a speck above the dot after the second ⊃, read as a single dot
  (comment).

## Judgments for the reviewer

- The summary's opening definition (PDF 675) prints `↔R'x = →R'x ∪ (ι'x ∩ C'R) ∪ ←R'x Df.`
  without the star subscript, as *97·01 does; transcribed so.
- The page break PDF 675/676 falls between the display ending the "rows and columns"
  paragraph and "The circumstances under which this occurs…"; the two are kept in one
  paragraph (the sentence follows on from the display).
- The two prose paragraphs between *97·242 and *97·3 (PDF 680) are plain `p` elements in the
  chapter, the first with `xml:id="star-97-remaining-propositions"`; its two displays are set
  as two `md`s with "and" between them, as the page sets "and" at the left margin.
- The figure (PDF 675) has no caption in the original; the `figure` has an empty `caption`
  and a `description`. Width 45%.
- The reference to *96 in the summary ("considered in *96", PDF 676) is an `xref` to the
  entry `star-96`.

## Renumbered divisions

None.

## Display count

Summary: 9 displays (PDF 675: 5, including the *97·21 restatement; PDF 676: the 4 restated
propositions), and the file has 9 `md`s there. Every numbered proposition's statement is a
display, and every demonstration a multi-line display. Checked page by page against the
images.
