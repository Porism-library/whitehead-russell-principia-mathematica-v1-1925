# Notes: *62. The Relation of Membership of a Class (star-62)

Printed pages 395–399, PDF 447–451. The entry fills its pages exactly: the heading is at
the top of PDF 447 and *63 begins at the top of PDF 452.

## What was done

- Pass 1: read the five page images beside `./scan pagetext 447 451`; the manifest is in
  `manifest.md`.
- Pass 2: `source/entries/star-62.ptx` written in the house style of *60 and *61 (summary as
  a titled `paragraphs`; each numbered item a titled `paragraphs` with the printed star
  number, `xml:id` `star-62-prop-62-NNN`; demonstrations as `<em>Dem.</em>` and an aligned
  `md`, citations inside formulas as `\text{[*NN·NN]}`; labels (1), (2) as `\tag`). Prose
  from the OCR checked against zooms of every paragraph; all mathematics read from zooms
  (300 dpi), with 600-dpi zooms for the breves, the dotted ⊂, and the ↿ sign.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked against the pages: 10, 14, 11, 11, 14 on PDF 447–451 (a
  demonstration counted as one display); the file has 60 `md`, the same total.

## Judgments for the reviewer

- **ε as the name of a relation** (PDF 447–451). The conventions say membership ε is `\in`.
  *62 makes ε a relation and uses it as an operand (ε‘α, D‘ε, Ɑ‘ε, ε|ε̆, ε↾κ, ε“κ, P_ε, ε²).
  There I wrote `{\in}`, the same sign set as an ordinary symbol so it does not take a
  relation's spacing; between terms (x ε α) it stays `\in`. With an arrow, breve or square:
  `\overrightarrow{\in}`, `\overleftarrow{\in}`, `\breve{\in}`, `{\in}^2`, `{\in}_{\in}`. Where
  an accented ε stands between terms (β ε→ α, V ε̆ y, x ε² κ) it is wrapped in `\mathrel`.
- **Breves on ε** (PDF 448, 600 dpi): in *62·24 the breve is over the *second* ε (ε|ε̆ = V̇),
  and in its demonstration over the ε of "V ε̆ y" and over the second ε of "x ε|ε̆ y" and of
  the last line. In *62·25 it is over the *first* ε (ε̆|ε). On the last two lines of the
  *62·24 demonstration the breves sit a little to the right of the second ε; read as over it.
- **Breves on ι** (PDF 451, 600 dpi): every ι of the form ῐ was checked. In *62·51's Dem.
  the first line is ι‘ῐ‘α = α (breve on the second ι only). In *62·56's Dem. the ι of
  "x ῐ β" (two places) and the first ι of "x(ῐ↾ι“α)β" carry the breve; the ι of ι“α and ι‘x,
  ι‘y do not.
- **↿ in *62·56** (PDF 451): "α↿ῐ" has the barb on the left at the top: `\upharpoonleft`
  (limited domain, *35·01). Elsewhere "ε↾κ", "ῐ↾κ", "I↾Cls" have it on the right:
  `\upharpoonright`.
- **R ⊂̇ ε** in *62·44, ·45, ·5 (PDF 450–451): the ⊂ has a dot inside (600 dpi):
  `\mathrel{\dot\subset}`. *62·231, ·42, ·55 and the summary have the plain ⊂.
- **E!! R“Ɑ‘R** (*62·45, PDF 450): written `E!!\,` as in *37.
- **~ε** written `\sim\in`, as *60 does (some other entries use `\mathrel{{\sim}{\in}}`).
- Alignment of demonstration lines follows the page as nearly as one alignment column
  allows; in *62·34 line 2 and *62·45 line 4, `\phantom` reproduces the page's indent
  under the expression rather than under the ≡.
- The OCR's "ex- / clusively" and "under- / standing" (line-end hyphens) are joined as
  "exclusively", "understanding".

## Cross-references

- In prose: *20 → `star-20`; *83, *84, *85, *88 → those chapters; *62·4 → own
  `star-62-prop-62-4`; *20·41 → `star-20-prop-20-41` (exists).
- *83·27 and *83·28 (PDF 450): `star-83` is not yet transcribed, so printed text with
  `<!-- XREF -->` comments.
- Citations inside formulas (`[*32·13]` and the like) are text, as in the other entries.

## What looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- ε used as a relation (an operand rather than the sign between two terms): `{\in}`, with
  `\breve{\in}`, `\overrightarrow{\in}`, `\overleftarrow{\in}`, `{\in}^2`, `{\in}_{\in}`;
  `\mathrel{...}` around an accented ε that stands between two terms.
- Negated membership ~ε: the book has both `\sim\in` (*60, *62) and
  `\mathrel{{\sim}{\in}}` (other entries); one should be chosen.
