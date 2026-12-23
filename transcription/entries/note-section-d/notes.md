# Notes: Note to Section D (printed pp. 299–301, PDF 351–353)

## What was done
- Pass 1: read PDF 351–353 (and 350, 354 for the boundaries) with the OCR text; manifest
  written.
- Pass 2: prose taken from the OCR and checked line by line against the page images; all
  mathematics read from 270–300 dpi zooms (`zoom/z1`–`z5`, `y1`–`y4`, `w1`–`w3`).
- Pass 3: `./scan validate`: clean, every reference has its target.

## Structure
- The entry has no displays and no starred propositions (counted 0 per page).
- The run-in italic heading "General Observations on Relations." is a `paragraphs`
  (`note-section-d-general-observations`) holding the whole note, as the skill's
  run-in-heading rule asks; PreTeXt sets its title in its own style (PDF 351).
- One footnote (PDF 353), `note-section-d-fn-1`, attached after "part".

## Judgments for the reviewer
- PDF 351: the limitation signs read on a zoom: `sin ↾ α` (barb to the right, after sin)
  → `\upharpoonright`; `α ↿ sin̆` and `(α ↿ sin̆)‘x` (barb to the left, before sin) →
  `\upharpoonleft`.
- PDF 351: breve over the whole word "sin" (converse of sin) → `\breve{\mathrm{sin}}`; the
  printed breve sits over the first letters of the word. Left arrow over "sin" in
  `sin‘x` with arrow → `\overleftarrow{\mathrm{sin}}`.
- PDF 351: "sin" written `\mathrm{sin}` (not `\sin`), so that no operator space falls
  before the inverted comma; `sin^{-1} x` likewise `\mathrm{sin}^{-1} x`.
- PDF 351: the slanted "less than or equal" ⩽ in `−π/2 ⩽ y ⩽ π/2` written `\leq`
  (clarity over typography).
- PDF 351: `R_ε` in the list "Cnv, R→, R←, D, ꓷ, C, R_ε" written `R_{\in}` per the
  conventions (ε as membership, also as subscript of R_ε, 37·02).
- PDF 352: subscript in `x_ν` (twice) read as Greek nu by its shape (pointed foot, curled
  left arm), written `\nu`. The conventions note no ν located elsewhere; reviewer may
  confirm on zoom `y4`.
- PDF 352: "x_1, x_2, x_3, ... x_ν, ...." — the four dots are the ellipsis plus the
  sentence's full stop; written `\ldots` inside the math and the full stop after it.
- PDF 352: `P‘‘α` (three times) printed with no arrow over P (checked on zooms).
- PDF 353: a raised speck between "all" and "three" ("all·three", line 4 of the last
  paragraph) is a printing mark; kept as an ordinary space.
- Hyphenated line ends joined: illustra-tion, correla-tion, more-over, corre-lated
  (none printed hyphenated mid-line).
- "the preceding section" (PDF 351) refers to Section D; left as prose, not linked.

## References
- `*38` (PDF 352, 353) → xref `star-38`; `*90`, `*91` (PDF 353) → `star-90`, `star-91`.
- `*124` (footnote, PDF 353) is in Volume II, outside this book: printed text with
  `<!-- XREF: ... -->`.

## Looks wrong in the original
Nothing. (OCR slips such as "gives ‘rise", "will.in", "not.a" are not on the page.)

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- The slanted ⩽ / ⩾ of the book written `\leq` / `\geq` (PDF 351).
- Function names used as relations (sin) written `\mathrm{sin}`, with marks over the whole
  word: `\breve{\mathrm{sin}}`, `\overleftarrow{\mathrm{sin}}` (PDF 351).
- Greek ν as a subscript index (`x_\nu`, PDF 352) — a place where ν is printed, for the
  v / ν rule.
