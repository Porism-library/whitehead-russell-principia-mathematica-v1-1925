# Notes: List of Definitions (printed pp. 667–674, PDF 719–726)

## What was done
- **Pass 1.** I looked at all eight page images and the OCR text. The OCR is of no use for
  the signs. Manifest written.
- **Pass 2.** I read every item from 300-dpi zooms (six per page, one for each third of
  each column), and doubtful glyphs again at 600 dpi: 35·24, 38·03, 55·01 against 85·5,
  120·011, 121·01, 150·03, 153·01, 154·01, 160·01, 161·01–161·212, 181·02, 212·01–213·01,
  230·01, the 255 signs, 259·01–02, 264·01, 264·429, 302·02, 303·02–03, 314·01–03,
  333·01–011 and 336·02. Each page was validated after it was written.
- **Pass 3.** `./scan validate` is clean, and every reference has its target. The file has
  498 `li` items: 56 on PDF 719, 64 on each of PDF 720–725, and 58 on PDF 726. This agrees
  with a count of the rows on the page images.

## Structure (judgments to check)
1. **Description list, not a table** (all pages). The list is one `<dl width="narrow">`
   inside a `p`, in reading order (left column, then right column, page by page), with a
   page comment where each printed page begins. I chose `dl` over `tabular` because a
   500-row tabular cannot break across pages in LaTeX, and because a `li` can carry an
   `xml:id`. Each item has the id `list-of-definitions-N-M`.
2. **Item titles are the printed numbers without the final full stop.** The skill's
   pitfalls say PreTeXt supplies a full stop after `li` titles. **A reviewer should check
   in the build** whether a `dl` title really gets one. If it does not, the full stops
   must be added to all 498 titles, except 35·24, which the page prints without one.
3. **"Dft [*95]" and the like.** On some lines, printed a little apart after the sign,
   these come after the formula in the same paragraph. "[*95]" and "[*96]" are `xref`s
   to the entries star-95 and star-96. The others (*123—4, *256 and so on) are in
   Volumes II–III and stay as plain text. The long dash in "*123—4" and "*373—5" is
   `<mdash/>`, as printed.
4. **XREF comments.** Every number up to 97·01 has an `<!-- XREF: *N in star-K -->`
   comment, because the star entries are still placeholders. Numbers from 100·01 on are
   definitions of Volumes II and III, which this book does not contain. One comment says
   so.
5. **The imprint** at the foot of PDF 726 is kept as a closing paragraph, in ordinary case
   (it is printed in small capitals). A comment marks it as the printer's.
6. 14·03 (PDF 719) runs onto a second line in the original. Here it is one formula, with a
   comment.

## Glyph readings to check
- **13·02** (PDF 719): "=" with a vertical stroke through it is written `\neq`.
- **14·02, 37·05**: the upright E of E! is `\mathrm{E}\,!`. The conventions write "E!",
  and I took that to leave the font open.
- **38·03** (PDF 720): two commas shaped like a low double quotation mark „ are printed
  under ♀. I wrote `\underset{\text{„}}{\fsign}`.
- **150·03** (PDF 723): a dot and a comma side by side under ♀. I wrote
  `\underset{\text{.,}}{\fsign}`.
- **182·01** (PDF 723): an arc over ♀, written `\overset{\frown}{\fsign}`.
- **85·5** (PDF 721): a downward arrow with a bar across its top (↧). It is clearly unlike
  the plain ↓ of 55·01 (compared at 600 dpi). I wrote it with the new macro
  `\downfrombar`.
- **160·01** (PDF 723): an upward arrow with a horizontal stroke across it (⤉), written
  `\uparrowstroke`.
- **161·01–161·213, 181·01, 181·011** (PDF 723): arrows with a vertical stroke through the
  shaft, ⇸ and ⇷, written `\rarrowstroke` and `\larrowstroke`.
- **181·02–181·571, 264·429** (PDF 723, 725): a dotted numeral 1 (upright, flagged, serifed
  foot, with a dot above), written `\dot{1}`. On PDF 725 the flag is clear.
- **212·01 and 213·01** (PDF 724): read as the final sigma ς (`\varsigma`). In 212·01 the
  letter is heavier than the s of "sym" beside it and has a curled foot. The subscript
  of 213·01 is small and looks more like a plain s. **A reviewer should decide** between
  ς and s for 213·01 (and also for 212·01).
- **255·01–255·07** (PDF 724): the signs have a dot inside them. ⋖ and ⋗ are `\lessdot`
  and `\gtrdot`. The slanted ≤ and ≥ with a dot inside have no command, so they are
  `\mathrel{\dot{\leq}}` and `\mathrel{\dot{\geq}}`, which puts the dot above. This
  follows the book's convention for ⊂ with a dot inside (23·01).
- **117·05, 117·06** (PDF 722): the page prints the slanted ⩾ ⩽, written `\geq` and `\leq`
  as the plain forms.
- **23·03 and 23·71**: ∪ has its dot inside the cup. Following the conventions, it is
  `\dot\cup`.
- **24·01, 25·01**: V is upright on the page, so I wrote `\mathrm{V}` and
  `\dot{\mathrm{V}}`. The conventions' example writes `\dot{V}`.
- **37·04**: the triple inverted comma is `\text{‘‘‘}`.
- **336·02, 312·02, 313·01, 354·02**: the subscript is the italic a (top hook, tail), not
  α.
- **330·05, 352·02, 333·011**: the subscript ι is the small iota. 333·011 is
  `\kappa_{\iota\dot{\partial}}` (∂ with a dot above, at 600 dpi).
- **302·02**: the subscript of Prm is τ.
- **310·01–310·03**: Θ is a heavy upright capital theta, written `\Theta`.
- **314·03**: the male sign ♂, written with the new macro `\msign`.

## Faint marks (kept at their sensible reading)
- 303·02 (PDF 725): the 0 is worn at its top and foot and looks like "()". Read as 0, with
  a comment.
- 312·01 (PDF 726): a speck after the number's full stop. It is ignored, with a comment.
- 354·01 (PDF 726): a reddish stain near κ. Not a mark of the text.

## Looks wrong in the original (kept as printed)
- 259·01 and 259·02 (PDF 724) print "Dft [*256]", although the numbers are in *259.
  Confirmed at 600 dpi.
- 264·01 (PDF 725) prints "Dft [*263]", although the number is in *264. Confirmed at
  600 dpi.
- 35·24 (PDF 720) is printed without its full stop. Confirmed at 600 dpi.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Macros added to main.ptx
- `\downfrombar` = `\mathrel{\overline{\downarrow}}` (↧)
- `\rarrowstroke` = `\mathrel{{\rightarrow}\mkern-13mu{|}\mkern8mu}` (⇸)
- `\larrowstroke` = `\mathrel{\mkern8mu{|}\mkern-13mu{\leftarrow}}` (⇷)
- `\uparrowstroke` = `\mathrel{{\uparrow}\mkern-11.5mu{-}}` (⤉)
- `\msign` = `\text{♂}` (♂). Like `\fsign`, it needs a print-side definition, such as
  `\newunicodechar{♂}{\male}` beside the existing `\newunicodechar{♀}{\female}` in
  the `latex-image-preamble`. I may not edit that preamble, so it is left for the
  maintainer.

The kerned macros were built from commands that MathJax and LaTeX share. I have not seen
them rendered, since I do not build: **a reviewer should check them in both outputs**.

## Conventions to add
- ↧ (85·5): `\downfrombar`. ⇸ / ⇷ (*161, *181): `\rarrowstroke`, `\larrowstroke`.
  ⤉ (160·01): `\uparrowstroke`. ♂ (314·03): `\msign`.
- The dotted 1 (*181, 264·429): `\dot{1}`. The dotted plus (*180, *181): `\dotplus`.
  The dotted times (*184): `\mathbin{\dot{\times}}`.
- Subscripted operators: `+_{\mathrm{c}}`, `\times_{\mathrm{c}}`, `-_{\mathrm{c}}` (the c is
  upright). Subscripts in other numbers as printed (`+_s`, `+_g`, `+_p`, `+_a`, `+_r`,
  `+_{\sigma}`).
- ⋖ / ⋗ (*255): `\lessdot`, `\gtrdot`. Slanted ≤ / ≥ with a dot inside:
  `\mathrel{\dot{\leq}}`, `\mathrel{\dot{\geq}}`. Plain slanted ⩽ ⩾: `\leq`, `\geq`.
- Roman abbreviations: `\mathrm{...}` (Nc, NC, Cls, Nr, Prod, FM's suffixes). A space
  inside a name is `\ ` within `\mathrm` ("Cls induct" is `\mathrm{Cls\ induct}`), as
  other entries already write it. FM is italic.
- A bar over a relation word (sm̄, smor̄, contin̄): `\mathrel{\overline{\mathrm{sm}}}`.
- The upright E of E!: `\mathrm{E}\,!`. Upright V: `\mathrm{V}`.
- ς (*212, *213): `\varsigma` (provisional, see above).
