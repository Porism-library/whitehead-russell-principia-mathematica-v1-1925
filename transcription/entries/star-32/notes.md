# Notes: *32. Referents and Relata of a Given Term with Respect to a Given Relation (printed pp. 242–246, PDF 294–298)

## What was done
- Read `job.yml`, `conventions.md`, the skill's SKILL.md, `scans.md`, `pitfalls.md`, and the
  finished *31 and *30 (model for structure: the summary is a titled `paragraphs`; each numbered
  item is a `paragraphs` titled with its printed star number, with id `star-32-prop-32-NNN`;
  the propositions restated in the summary are plain paragraphs).
- Pass 1: `manifest.md` (every numbered item, with its PDF page and id).
- Pass 2: prose from `./scan pagetext 294 298` checked against the page images; all
  mathematics read from 260–300-dpi zooms (`zoom/p294*`–`p298*`), and from 400–600 dpi where
  needed (`p295ie`, `p295aso2`, `p297e`, `p297f`, `p298f`, `p298g`).
- Pass 3: `./scan validate` reports the book clean, and every reference has its target.

## Extent
The entry begins at the heading on PDF 294 and ends with *32·42 on PDF 298; *33 begins on
PDF 299. Show-through from neighbouring pages is not transcribed.

## Display count (page by page)
- PDF 294: 4 (*32·01–·04 restated in the summary).
- PDF 295: 11 (in the summary: *32·13, ·131, ·16 and the unnumbered display after "Aso by
  *32·18·181,"; after the rule: *32·01, ·02, ·03, ·04, ·1, ·101, ·11).
- PDF 296: 14 (13 propositions + the Dem. of *32·14).
- PDF 297: 17 (14 propositions + the Dems of *32·19 and ·24 + the display after "Note that we do
  *not* have").
- PDF 298: 10 (Dem. of *32·3, *32·31–·35, ·4, ·41, the Dem. of ·41, ·42).
The file has 56 `md`, the same as the page counts.

## Looks wrong in the original (kept as printed)
- PDF 295, line after *32·16: "Aso by *32·18·181," ("Also" is meant). Confirmed at 600 dpi.
- PDF 295, "Thus R←‘x = Λ, *i.e* ∼∃!R←‘x": "i.e" has no second point. Confirmed at 600 dpi.
Each has an "As printed" comment in the file.

## Judgments for the reviewer
- **sg and gs** are `\mathrm{sg}`, `\mathrm{gs}`. Before an inverted comma they are operators
  (`\mathrm{sg}\text{‘}R`); between two letters ("A sg R", *32·2, ·201, ·25, ·251, PDF 297)
  they are `\mathrel{\mathrm{sg}}`, as *31 does with Cnv. In the prose of the summary (PDF 294),
  "sg", "gs" in quotation marks and in "The definitions of R→, R←, sg, gs" are plain text.
- **The arrow over "sin"** (PDF 294, "sin‘x" with a left arrow over sin) is
  `\overleftarrow{\sin}\text{‘}x`.
- **The breve in *32·24, ·241** (PDF 297) stands over R in sg‘R̆, gs‘R̆ and over the R of xR̆y
  in the Dem.; `\breve{R}`.
- **Signs**: *32·19 (PDF 297) has ⊂ with a dot inside between R and S (`\mathrel{\dot\subset}`)
  and plain ⊂ between the classes; *32·3, ·31 (PDF 297–298) have ∩̇ between relations and plain ∩
  between classes; *32·32, ·33 have ∪̇ and ∪; *32·34, ·35 have −̇ before R (`\dot{-}`) and a plain
  minus before R→‘y, R←‘x. All read on zooms (`p298f`, `p298g`).
- **Greek α, β** in *32·1, ·101, ·132, ·133, ·14, ·24 (PDF 295–297): the round open loop of α,
  as in conventions.md; β is unambiguous.
- **Alignment** (typography only): the Dem. lines are aligned at the sign the page aligns (≡,
  ⊃ or =). In the Dem. of *32·24 the ≡ lines are placed under the ≡ of the line above with a
  `\phantom`. In the Dem. of *32·41 (PDF 298) the long line "⊢ :. (∃b) : … : ≡ : (∃b) : …" is
  broken before its ":≡:" so that it stays within the text block; the continuation lines that
  the page sets flush right are indented with `\qquad`.
- **Spacing in citations**: "[*31·11.*20·15]" and "[*30·3.*14·13]" (PDF 297, 298) are printed
  without spaces around the dot; written "[*31·11 . *20·15]", "[*30·3 . *14·13]", as elsewhere.
- **The note "Note that we do *not* have …"** (PDF 297) stands between *32·3 and its Dem.; it is
  kept inside the `paragraphs` of *32·3, before the Dem. The Dem. begins on PDF 298, so the
  page comment for PDF 298 is inside that `paragraphs`.
- **References in prose**: *14·21 and *20·57 are `xref`s to `star-14-prop-14-21` and
  `star-20-prop-20-57` (both are in the book); *32·13, *32·3 and "*32·18·181" are `xref`s inside
  the entry (the last as two links, "*32·18" and "·181", as *30 does with ranges). Citations in
  square brackets inside formulas are text in the mathematics, as in *30 and *31.

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- sg, gs (*32): `\mathrm{sg}\text{‘}R` as an operator, `A \mathrel{\mathrm{sg}} R` between
  letters (PDF 297).
- An arrow over a function name: `\overleftarrow{\sin}\text{‘}x` (PDF 294).
