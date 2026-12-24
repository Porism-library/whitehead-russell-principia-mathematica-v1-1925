# Notes: *94. On Powers of Relative Products

Printed pages 588–595, PDF 640–647. File `source/entries/star-94.ptx`.

## What was done

- Read job.yml, transcription/conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and
  the finished neighbouring entries *43, *73, *92, *93 for house style (titled `paragraphs`
  per proposition with the printed number, ids `star-94-prop-94-NNN`, demonstration hints as
  `\text{[*NN·NN]}` inside the display, hand `\tag`s for (1), (2), ...).
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page image line by line; every formula read
  from zooms (263–300 dpi; 600 dpi for the dotted inclusion and the broken subscript on PDF 647).
  The OCR of PDF 646 was mostly garbage (it reported part of it as "set sideways"); the page
  itself is upright and clean, and was transcribed wholly from zooms.
- Figures: two diagrams cropped with `./scan crop` (`assets/star-94-figure-1`, PDF 641, box
  140,364,155,157 pt; `assets/star-94-figure-2`, PDF 642, box 254,295,228,136 pt). Crops checked:
  complete, with a little bleed-through from the reverse page at the right edge of figure 1.
  Not redrawn. Each has a `description`, and an empty `caption` since the page prints none.
- Pass 3: `./scan validate` clean; every reference has its target.
- No macros added to main.ptx (used `\convdom`, `\sm` already there).

## Judgments for the reviewer

- **Figure placement** (PDF 641, 642): both figures stand in the middle of a paragraph (figure 1
  between "those of the" and "inner rectangle form"; figure 2 between "which = D‘(R|S)," and
  "the oval is"). Each is placed after the paragraph that describes it, with a comment. Figure 1
  therefore comes after the page-590 comment.
- **Bracketed references on their own line** after a formula ([*94·3], [Proof as in *94·12],
  [*94·14·42], [*94·5·442], [Or, *94·52 . *93·261 . *73·22]) are text with xrefs; those set at
  the end of the formula's line ([*94·41·42], [*94·14·41], [*94·5·441]) are `\text{}` inside the
  display, as in *93. "*94·14·42" is linked as two xrefs, *94·14 and ·42.
- **Substitution brackets**: *94·201's "*91·171 (S|R, / P,) (... / φT)" written as two
  fractions so that each denominator stands under its numerator, as printed (PDF 644).
  *94·54's "[*94·53 S,R / R,S]" is its own display (PDF 646).
- **φ in substitutions** (PDF 643, 644, 647) written `\phi`, per the conventions.
- **Relations of *38**: `R |\text{“}`, `| R\text{“}`, `R | \text{‘}T`, `| R\text{‘}P`, as in *43.
- **Footnote range** "pp. 102—7" (PDF 641): the page prints a long dash; kept as `<mdash/>`.
- **Summary** runs from page 588 to the rule on page 590 (PDF 642), all in one `paragraphs`,
  like the other entries; the propositions restated there (*94·14, ·21, ·31, ·5, ·51) are plain
  paragraphs with their number an xref.

## Faint or broken marks (kept at the sensible reading, commented in the source)

- PDF 647, *94·63 Dem., the line after (2): the first subscript prints as "ro" (the descender of
  the p broken off, 600-dpi zoom); read `R_{\mathrm{po}}`.
- PDF 640, summary statement of *94·14: a brown speck over the point after ⊢; not a sign.
- PDF 645, *94·3 Dem., line [*13·195]: a speck before ⊃; ignored.

## Looks wrong in the original (kept as printed)

- PDF 640, summary: "(R|S)|(R|S) … (R|S)" on the right of the second display has no bar before
  the last factor, unlike the left side. Kept, with a comment.
- PDF 640, summary: "the propositions are all concerned with p‘Ɑ“(R|S) and p‘Ɑ“(S|R)" — no
  "Pot‘" (the propositions concern p‘Ɑ“Pot‘(R|S)). Confirmed on the zoom; kept.
- PDF 640, summary display: "P ε Pot‘R|S . ⊃ . (∃T) . T ε Pot‘S|R" without brackets round R|S
  and S|R. Kept.
- PDF 643, *94·2 Dem.: the continuation line of step (2) "(S|P|R)|S|R ε Pot‘(S|R)" has no ⊃
  before it. Kept, with a comment.
- PDF 644, *94·22 Dem. (1): "∪ ι‘(S|R)" (not "ι‘(S‖R)‘…"); consistent with the later line; kept.
- The number begins at *94·12; no *94·1 or *94·11 is printed.

## References outside the book or to untranscribed entries

- *150 (Volume II): printed text with `<!-- XREF -->` (PDF 640).
- *95·23 (twice, PDF 640) and *95·71 (PDF 642): star-95 is still a placeholder, so printed
  text with `<!-- XREF -->`. When *95 is transcribed these become xrefs.
- Whole-entry references *73 and *95 are xrefs to `star-73`, `star-95`.
- xrefs into *73 (73·81, 73·811, 73·83, 73·87, 73·88, 73·22) and *93 (93·274, 93·275, 93·261)
  resolve.

## Renumbered divisions

None.

## Conventions to add

- Dotted inclusion between relations (printed like a ⊂ with a dot inside, *94·63–64):
  `\mathrel{\dot\subset}`, as the conventions file already says for 23·01; confirmed at 600 dpi
  on PDF 647.
- An uncaptioned figure of the original: `figure` with an empty `<caption/>` (validates).
