# Notes: Appendix B, *89. Mathematical Induction (printed pp. 650–658, PDF 702–710)

## What was done
- **Pass 1.** I read the nine pages from the page images. The OCR text was usable only for the
  prose. On PDF 703 and 704 it even scrambles the line order, into a "set sideways" block.
  The manifest is written.
- **Pass 2.** I transcribed the whole entry into `source/entries/appendix-b.ptx`. Every
  formula was read from 260–300 dpi zooms (`zoom/p702a` … `zoom/p710d`). Doubtful glyphs were
  read at 500–800 dpi: dot groups, breves, arrow directions, dotted and plain cups, the
  interval sign, the ↿ and ↾ signs, and subscripts such as R_{*2} against R_{*3}. I added one
  macro, `\intvl`, to `source/main.ptx`.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
- **Display count per page** (original against file): 702: 10/10. On 703–710 every display
  is in the file: each proposition, each Dem. block, and each formula set on its own line in
  the prose, including those set on the same line as their introducing words ("That is to
  say, if", "we put", "We have", "nor yet", "Observe that", "Assume, therefore,", "i.e.").

## Judgments to check
1. **Markup of propositions** (all pages). Each numbered proposition is a `p` with an
   `xml:id` (`appendix-b-89-101` and so on). The `p` holds one `md`, whose first column has the
   bold printed number `\mathbf{{*}89{\cdot}101.}`. I did not use `proposition` or `definition`
   blocks, because PreTeXt would number them, and the book's convention keeps the printed
   numbers and lets PreTeXt number none. A reviewer may prefer blocks if the book later
   finds a way to leave them unnumbered.
2. **Proofs ("Dem.")** are `<em>Dem.</em>` followed by an `md` whose rows are aligned left
   with `\amp` at the start. A hint bracket printed at the left ([*89·102], [Hp],
   [*89·12·15·17]) is put before the `\amp`. Continuation lines are indented with `\qquad`,
   which only approximates the printed position (often flush right). The printed line
   labels are `\tag{1}`, `\tag{2}`, and so on. There is no `proof` element, because PreTeXt
   would print "Proof".
3. **Star numbers.** In prose they are plain text, `*89·133`, as in alphabetical-list. In
   formulas they are `{*}89{\cdot}133`. References in prose to propositions of this entry
   are `xref`s with `text="custom"` (PDF 706, 708, 707: "As in *89·11·111·112" is three
   xrefs). References inside formulas (hint brackets, "⊢ . *89·102 . ⊃") cannot be xrefs and
   stay as printed.
4. **The interval sign** R(x⊢⊣y) (PDF 704–708) is a horizontal bar with a vertical tick at
   each end. I wrote it as the new macro `\intvl`, two overlapped tacks. Please check how it
   renders.
5. **Dotted against plain signs**, settled on zooms. The relation union is dotted (∪̇) in
   R_0 ∪̇ R_*|R and I↾C‘R ∪̇ R_*|R (PDF 703). The class union is plain in ι‘x ∪ β,
   R“β ∪ −D‘R, η ∪ ι‘y and (1→Cls) ∪ (Cls→1) (PDF 703, 704, 705, 709). The relation
   inclusion is dotted (⊂̇) in R_{*m} ⊂̇ R_{*n}, R_*² ⊂̇ R_*, *89·1, *89·101, *89·106, S ⊂̇ R
   and S|S_* ⊂̇ S_* (PDF 702, 703, 704, 707, 709).
6. **Arrows.** Over a single letter where the page prints them short
   (←R_{*m}‘x = `\overleftarrow{R}_{*m}`). Over the whole group where the page prints them
   long: →R_{*(m+2)}‘x, →(R_ε)_{*m}, →R_{*5} on PDF 709–710, and →(R_ts) in *89·221 (the
   arrow covers "(R_ts)" and not the subscript m).
7. **R_ε** (PDF 709–710) is written `R_{\in}`, following conventions.md (ε written `\in`, also
   as a subscript). "ts" in R_ts and Potid is upright roman.
8. **"Cls induct"** is `\mathrm{Cls\ induct}`, with its subscript order (Cls induct₃,
   Cls induct_{m+1}).
9. **Text inside formulas.** "i.e. ξ is a class of the second order" (*89·18 (1), PDF 707),
   "Proof as in …", "as above", "Hence", "Similarly" and "As in *89·32," are `\text` inside
   the display, where the page sets them.
10. **Reference to the Introduction** (PDF 702). "the Introduction to the present edition"
    is an `xref` to `introduction-second-edition`, with the printed words as link text.
11. **Line-end hyphens joined**: "con-templated" (702) and "ad-vantages" (709). "re-written"
    (703) has its hyphen mid-line, so it is kept. "R-interval" (704) breaks after the hyphen
    of a compound, so it is kept as `<m>R</m>-interval`.

## Faint marks read sensibly (each has a comment in the file)
- PDF 702, first display: a small speck above the dot after "R̆“μ ⊂ μ" makes it look like a
  colon. It is read as a single dot, as in *90·01.
- PDF 702, "nor yet" display: specks around R̆ are ignored.
- PDF 710, *89·32 Dem. (1): a small raised mark at the upper right of R in (R_ε)_{*3}. The
  statement prints the same expression without it, so it is read as a speck, not a prime.

## Looks wrong in the original (kept as printed)
- **PDF 709, *89·28 Dem. line (2):** "←R_{*3}‘x ⊂ →S‘x". The arrow over S points right, and
  a 500-dpi zoom confirms it. Lines (1), (4) and (5) have ←S‘x, and (5) concludes
  ←S‘x = ←R_{*3}‘x.
- **PDF 704, *89·112:** "⊢ .:", a dot at mid-height followed by a colon. Every other
  three-dot group in the entry is ":.".
- **PDF 706, *89·16 Dem.:** the proof lines begin without "⊢". This is the page's layout
  (the lines start at the margin) and may not be an error. It is kept, with a comment.
- **PDF 705, M = η̂ζ{…}:** the circumflex is printed over η only.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- **Interval sign** R(x⊢⊣y): macro `\intvl` (`\mathrel{\vdash\!\!\dashv}`).
- **Star numbers inside formulas**: `{*}89{\cdot}102`. A proposition's own number is bold at
  its left, `\mathbf{{*}89{\cdot}102.}`. In prose: `*89·102` (ASCII asterisk, U+00B7).
- **Layout of a proposition and its proof**: see judgments 1 and 2.
- **Negated membership** "~ε": `\mathrel{{\sim}{\in}}`.
- **≠** printed as "=|=": `\neq`.
- **Triple inverted comma** (p‘R̆‘‘‘κ): `\text{‘‘‘}`.
- **ṡ** (dotted s, 41·02): `\dot{s}`.
- **Roman words in formulas**: `\mathrm{Hp}`, `\mathrm{Comm}`, `\mathrm{Transp}`,
  `\mathrm{Prop}`, `\mathrm{Df}`, `\mathrm{Cls}`, `\mathrm{Cl}`, `\mathrm{Cnv}`,
  `\mathrm{Potid}`, `\mathrm{D}`, `\mathrm{E}!`. Cls→1 is `\mathrm{Cls}\rightarrow 1`.
- **Substitution brackets** [*89·102 R̆/R]: `\left[{*}89{\cdot}102 \,\dfrac{\breve{R}}{R}\right]`.
