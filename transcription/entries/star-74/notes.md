# Notes: *74. On One-Many and Many-One Relations with Limited Fields (star-74)

PDF pages 520–529, printed pages 468–477. The entry begins with its heading at the top of PDF 520
and ends with *74·843 on PDF 529. The rest of PDF 529 is blank: the faint text there is the
following leaf seen through the paper. Running heads and page numbers are left out.

## What was done

- Pass 1: I read each page image beside the OCR (`./scan pagetext`) and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/star-74.ptx` one page at a time.
  - The prose comes from the OCR, checked against zooms.
  - Every formula comes from 270–290 dpi zooms of strips of the page, about 680 px wide. Doubtful
    marks were checked at 600 dpi.
  - There is a page comment `<!-- page N (PDF M) -->` at each printed page. Two of them fall
    inside a display (the proofs of *74·82 and *74·84 run across a page turn), between `mrow`s.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts:
- 86 numbered propositions, *74·1 to *74·843, each checked against the page list in the
  manifest. There are no definitions.
- 4 propositions restated in the summary, as plain paragraphs.
- 1 unnumbered display in the summary.
- No footnotes, figures or tables.
- No macros added to `main.ptx`.

## Structure (follows *43, *72 and *73)

- The Summary is a titled `paragraphs`, `star-74-summary`. It runs through *74·775 and its comment
  on PDF 521, up to the horizontal rule.
- Each proposition is a `paragraphs` titled `*74·NNN`, with id `star-74-prop-74-NNN`.
- *Dem.* is followed by one `md`. Its rows are aligned at the `⊃` or `≡` after the justification
  brackets. The alignment is approximate, but each row's content is as printed. The labels are
  `\tag{n}`.
- One paragraph of prose stands between propositions and belongs to none: the top of PDF 527,
  "*74·772 and its immediate successors …". It is a `p` directly in the chapter.

## References

- To this entry, in the prose: *74·772·773·774·775 (PDF 520; one `xref` per number, the first
  with the text "*74·772" and the others "·773", "·774", "·775"), *74·773 (PDF 521) and
  *74·772 (PDF 527). Each is an `xref text="custom"`.
- To another entry: "Part II, Section D" (PDF 520), an `xref` to `part-2-section-d`.
- Outside this volume: *116·531 (PDF 520), written as printed with `<!-- XREF -->`.
- Citations inside the displays (in brackets or in the assertion lines) are text in the math, as
  in *71–*73.

## Renumbered divisions

None.

## Readings a reviewer should check

- PDF 520, summary: "κ↿R ∈ 1→Cls". The sign is ↿, with its barb at the top to the left (zoom
  p520a).
- PDF 520: the exponent in "μ^ϖ × ν^ϖ = (μ × ν)^ϖ" is ϖ (pi written like an omega), written
  `\varpi` (zoom p520f).
- PDF 521 (*74·13), PDF 523 (*74·31, *74·311), PDF 525 (*74·6): the subscript ε of R_ε, (R̆)_ε
  and T_ε is written `_\in`, following the conventions' rule for R_ε.
- PDF 523 (*74·32), PDF 524 (*74·51, *74·52), PDF 525 (*74·62): arrows over the letters.
  Written `\overrightarrow{R}`, `\overrightarrow{P}`, `\overrightarrow{S}`, and
  `\overleftarrow{P}` for *74·511.
- PDF 526 (*74·74, *74·741): the s of "ṡ‘λ" has a dot over it. Written `\dot{s}`, as in *43.
- PDF 528 (*74·82 Dem., line (5)): "(β − γ)↿R ∪̇ γ↿R" has a dot inside the cup, the union of
  relations (zoom p528d, 600 dpi). Written `\mathbin{\dot\cup}`. The class unions "β ∪ γ" have
  no dot.
- PDF 528 (*74·84 Dem., first line): "β↿R ⊂̇ (s‘κ)↿R", inclusion with a dot. Written
  `\mathrel{\dot\subset}`.
- PDF 528 (*74·82 Dem.): "z ∼ε R̆“γ" is written `z \sim\in \breve{R}\text{“}\gamma`.
- PDF 525 (*74·62, *74·63–632): the not-equal sign is printed as = with a vertical stroke. Written
  `\neq`, as *55 and *73 do.
- PDF 525 (*74·63, *74·631): "ε | D↾λ" and "ε | Ɑ↾λ", with membership as a relation.
  Written `\in | \mathrm{D} \upharpoonright \lambda`.
- PDF 527 (*74·81, *74·841, *74·843): "R↾“κ" and, in *74·811, *74·84 and *74·842, "↿R“κ": the
  limitation sign stands alone as a function. Written `R \upharpoonright\text{“}\kappa` and
  `\upharpoonleft R\text{“}\kappa`.
- PDF 527 (*74·774 Dem. (1)): "R̆ ∈ Cls→1", read as printed on the zoom (p527c).
- PDF 529 (*74·84 Dem., line (4)): "s‘κ↿R ∈ 1→Cls", with no brackets round s‘κ, as printed.

## Looks wrong in the original (kept as printed)

- PDF 526, *74·77 Dem., second line: "⊢ :: Hp . ⊃ :. P, P′ ∈ λ . ⊃ : Q̆|P|R = …". The second
  implication sign has no subscript (zoom p526g, 600 dpi), where the like line of *74·72 prints
  ⊃_{P,P′}. Kept, with a comment.
- PDF 528, *74·84 Dem., last line on the page: "β, γ ∈ κ . x ∈ β − γ . xRz . ⊃_{β,γ} . ∼(∃y) …".
  The subscript is printed β, γ only (zoom p528i, 600 dpi). Kept, with a comment.

## Faint marks (not questions)

- PDF 522, *74·3 Dem., last line: "*10 11·23·35" has no point between 10 and 11 (worn), and is
  read as *10·11·23·35, with a comment (zoom p522h).
- PDF 528, *74·83: a speck over the γ of "(β ∪ γ)". Read as plain γ, with a comment.
- PDF 529, *74·84 Dem.: a speck under the point before "⊃_{x,y,z}". Read as one point, with a
  comment.
- PDF 523, *74·631: a speck over the 6 of "*74·62" in the bracket. Ignored.
- PDF 525, *74·61 Dem. (1): "T‘‘‘λ . ≡ ." has a stray speck by the point. Ignored. The colon in line
  (2), "κ ⊂ Cl‘D‘T : λ = T̆‘‘‘κ", is printed (zoom p525e, 600 dpi).
- The OCR's lines "[set sideways on the page: …]" are noise. The page images show nothing
  sideways.

## Conventions to add

- Non-membership "∼ε" (as in z ∼ε R̆“γ): `\sim\in`.
- A limitation sign used alone as a function before an inverted comma (R↾“κ, ↿R“κ):
  `R \upharpoonright\text{“}\kappa`, `\upharpoonleft R\text{“}\kappa`.
- The exponent ϖ of *116 (μ^ϖ): `\varpi`.
- The subscript ε of R_ε, applied also to a bracketed converse: `(\breve{T})_\in`.
