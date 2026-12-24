# Notes: *72 (printed pages 441–454, PDF 493–506)

## What was done

- Read the job, `transcription/conventions.md`, the skill (SKILL.md, scans.md, pitfalls.md),
  and the finished neighbours *37, *41, *55, *60 and *71 for the house style. Followed *71 exactly:
  a `paragraphs` titled "Summary of *72" for the summary; one titled `paragraphs` per numbered
  proposition with the printed star number as title and `xml:id` `star-72-prop-72-NNN`;
  propositions restated in the summary as plain paragraphs headed by their number; `Dem.` in
  `<em>`; demonstration labels as `\tag{n}`; bracketed citations inside the mathematics as
  `\text{[*NN·NN]}`.
- Pass 1: manifest at `transcription/entries/star-72/manifest.md`.
- Pass 2: every page read from the page image and zooms (270 dpi; 600 dpi where needed); the
  OCR text layer was used only for the prose and checked against the image.
- Pass 3: `./scan validate` is clean; every reference has its target.

Counts: 114 numbered propositions, 13 propositions restated in the summary, plus one
unnumbered display in the remark after *72·4 (PDF 500). Displays on each page were counted
against the image.

## References

- Within the entry: `xref` to `star-72-prop-72-*`.
- To other entries in the book that are transcribed: *71·24, *40·01, *40·02, *40·37, *40·38,
  *37·21 as `xref` (targets exist).
- Printed text plus `<!-- XREF -->` comment: *74·63·631 (star-74, PDF 498), *73·62 (star-73,
  PDF 505), and the Volume II references *272·4·41 (PDF 498), *163·15 (PDF 498), *116·659
  (PDF 500), *211·64 (PDF 502).

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 497, *72·23: the statement ends "x = R‘S‘γ" and the demonstration has "(R|S)‘γ" and
  "R‘S‘γ" where the bound variable is z (one would expect R‘S‘z, (R|S)‘z). Read at 600 dpi.
- PDF 500, *72·43, first line of the demonstration: "⊢ . *71·37 . ⊃ :. Hp …" with no ⊢ after
  the first ⊃.
- PDF 505, *72·921: "S ⋐ R ⊃ ." with no point before ⊃.
- PDF 495, *72·132: "⊢ : C ∈ 1 → Cls" has a colon where *72·13 and *72·131 have a point.
  Kept; may be the author's.

## Faint marks read at their sensible value (comment in the source; not questions)

- PDF 495, *72·11 Dem: a speck above the point after "*31·32·12".
- PDF 496, *72·17 Dem: a speck over the x of "(x)".
- PDF 501, *72·47: a stain over the α after "R̆“"; read as α, as in the demonstration.
- PDF 502, note after *72·504: the epsilon of the first "R̆ε" is set raised beside the R;
  read as the suffix, R̆_ε, which the sentence is about.
- PDF 504, *72·64 Dem last line: a speck beside the point after "(2)".
- PDF 505, *72·72: a speck after the first "1" of the final "1 → 1".
- PDF 506, *72·931: a speck before the point after "D‘R".

## Judgments for the reviewer

- PDF 498, *72·26 and *72·27: the arrow in "ε|R→" (and "ε|D→", "ε|Ɑ→") is set long, beginning
  over the bar. Read as the arrow of *32 over the relation alone (`\in \mathbin{|}
  \overrightarrow{R}`), which is what the demonstration needs (s|R→ = R). A reviewer may want
  to confirm the arrow is not meant over "|R".
- PDF 495, after *72·14: the list "↿P, P↾, P⫡, P|, |P, x↓, ↓x" — the third sign is the
  field-limiting sign of *36 (`\fieldlim`).
- PDF 499 and elsewhere: inclusion between relations (P ⋐ ṡ‘λ, ṗ‘λ ⋐ R, S² ⋐ S, S ⋐ R,
  R ⋐ S) is the dotted ⊂ (`\mathrel{\dot\subset}`); inclusion between classes (λ ⊂ 1 → Cls,
  α ⊂ D‘R, Ɑ‘S ⊂ D‘R) is plain ⊂. Each read on a zoom.
- *72·185 "(↓x)_ε", *72·15 "P_ε", *72·45 "(R̆)_ε", *72·451 "R_ε": the suffix epsilon written
  `_{\in}` as *37 does.
- PDF 504, *72·63 and *72·64: "S = R|R̆" with R ∈ Cls → 1, as printed (consistent with the
  demonstrations).
- Alignment: continuation lines of demonstrations are aligned on ⊃ or ≡ with one alignment
  column and `\hphantom` where the page aligns on a later sign; the indents are typographic.

## Renumbered divisions

None.

## Conventions to add

- Rl, Rl ex (*72·191, ·193) upright like Cl, Cl ex: `\mathrm{Rl}`, `\mathrm{Rl\ ex}`.
- Relative difference −̇ (*72·91, ·911) written `\mathbin{\dot{-}}` (conventions give `\dot{-}`;
  the `\mathbin` follows *71's `\mathbin{\dot\cap}`).
- The arrow of *32 over D and the reversed D: `\overrightarrow{\mathrm{D}}`,
  `\overrightarrow{\convdom}` (*72·27).

## Macros

None added.
