# Notes: *56. The Ordinal Number 2_r (star-56)

Printed pages 377–385, PDF 429–437. File: `source/entries/star-56.ptx`.

## What was done
- Pass 1: read the OCR (`./scan pagetext 429 437`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against the images; all mathematics read from zooms
  (278–282 dpi, 600–900 dpi for single signs). House style copied from the transcribed
  *55 (titled `paragraphs` per proposition, `Dem.` as `<em>`, aligned `md` with the
  bracketed references in `\text{}`, labels as `\tag{n}`, dot groups as
  `\mathpunct{.}`, `:`, `:.`, `::`).
- Pass 3: `./scan validate` clean, every reference has its target. Validation asked for
  a `shorttitle` because the title holds `<m>2_r</m>`; added `The Ordinal Number 2r`.
- Displays counted per page against the images: 429: 11; 430: 14; 431: 9 (the *56·14
  demonstration runs onto 432); 432: 10; 433: 14; 434: 10; 435: 9; 436: 9; 437: 2. Every
  printed proposition and demonstration is in the file.

## Looks wrong in the original (kept as printed)
- PDF 433, *56·21: the number is printed "*56.21", with a full stop on the line in place
  of the raised point (checked at 600 dpi). The title is kept as "*56.21"; the id is
  `star-56-prop-56-21`. A reviewer may prefer "*56·21".
- PDF 431, *56·121 "⊢ . 2_r ⊂̇ 2̇": the inclusion sign has the dot inside (the sign for
  relations) although both sides are classes; checked at 900 dpi. Kept as
  `\mathrel{\dot\subset}`.
- PDF 433, *56·261 Dem., line (1): "R = x↓y ⊃ :." has no dot before ⊃. Kept.
- No *56·23 is printed (·22 is followed by ·24). Not an omission of the transcription.

## Faint or broken marks (kept at the sensible reading, with comments)
- PDF 432, first line: "ι‘z·." shows a speck beside the full stop; read as the full stop.
- PDF 436, *56·381: the = in "R = x↓x" is worn; read as =.
- PDF 436, *56·39: the assertion sign is broken (looks like F); read as ⊢.
- PDF 437: "showing" has a speck over the s; plain s.

## Judgments for the reviewer
- C̆ (breve over italic C) in *56·113, ·114, ·38, ·39 and the summary: `\breve{C}`;
  D̆ and Ɑ̆ in *56·102, ·114: `\breve{\mathrm{D}}`, `\breve{\convdom}`. The breve over the
  reversed D is put on the `\text` character of `\convdom`; check it renders in both outputs.
- The left arrow over D and over Ɑ (*56·14, ·141, ·15, ·151): `\overleftarrow{\mathrm{D}}`,
  `\overleftarrow{\convdom}` (conventions give `\overleftarrow{R}` for the relata).
- The relational sum ṡ in *56·4: `\dot{s}`.
- "R ∼ε 2_r", "x ∼ε α", "Λ̇ ∼ε 2̇": `\sim\in`.
- The substitution sign "(2) Q,P over P,Q" in *56·34: `(2) \frac{Q, P}{P, Q}`.
- *56·191: "[Proof as in *56·19]" is printed on its own line under the statement; kept as a
  second `mrow`.
- Signs read on zooms each time: ∩̇ in R ∩̇ R̆ (·35–·38) and R ∩̇ S (·27–·281), P ∩̇ Q
  (·3–·32) dotted; ∩ in 2̇ ∩ C̆“2 and in D̆“1 ∩ Ɑ̆“1 undotted; ∪̇ in Q ∪̇ R, P ∪̇ Q (·29,
  ·33, ·34) dotted; ∪ in 2̇ ∪ ι‘Λ̇ (·26, ·32) undotted; ⊂ in *56·18 and *56·4 (μ ⊂ 2̇) and
  in D‘R ⊂ ι‘x (·381) plain; ⊂̇ elsewhere; Λ undotted in D‘R ∩ Ɑ‘R = Λ (·111) and in
  Λ ∩ Rel (·25).
- Line-end hyphens joined: "con-tained" (PDF 431) → "contained", "asym-metrical"
  (PDF 436) → "asymmetrical" (the summary prints "asymmetrical").

## References
- Inside the book, as xrefs: *52·4 (`star-52-prop-52-4`), *53·23 (`star-53-prop-53-23`),
  and *56·29, ·38, ·39 within the entry. References inside the bracketed proof citations
  are `\text{}` in mathematics, as in *55.
- In Volume II, so printed with `<!-- XREF: ... -->`: *153, *153·301, *165·38, *176·19,
  *204·463, *205·4, *250·44.

## Renumbered divisions
None.

## Conventions to add
- Dotted 2 of *56: `\dot{2}`; suffixed ordinals `2_r`, `0_r`.
- Breve over the field and domain letters: `\breve{C}`, `\breve{\mathrm{D}}`,
  `\breve{\convdom}`; left arrow over them: `\overleftarrow{\mathrm{D}}`,
  `\overleftarrow{\convdom}`.
- Relational sum ṡ: `\dot{s}`.
- Negated membership ∼ε: `\sim\in`.
