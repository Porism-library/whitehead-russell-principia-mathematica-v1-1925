# Notes: *12. The Hierarchy of Types and the Axiom of Reducibility (star-12)

PDF 213-219, printed pages 161-167. File: `source/entries/star-12.ptx`.

## What was done

- Pass 1: read the seven page images with the OCR beside them; manifest in `manifest.md`. The OCR of PDF 213-216
  came partly as a "set sideways" block, so all prose on those pages was read against the image line by line.
- Pass 2: prose from the OCR checked against the images; every formula read from zooms (`zoom/p213*` to `zoom/p219*`,
  about 270-300 dpi). Page comments at the start of each printed page (161-167). Italic terms checked on zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target. No macros added, no figures.

## Counts

- Numbered items: 2 (`paragraphs` titled with the printed number, as in star-11): *12·1 (`star-12-prop-12-1`),
  *12·11 (`star-12-prop-12-11`), both Pp.
- Displays (`md`) per page: 213: 0, 214: 1, 215: 2, 216: 1, 217: 1, 218: 0, 219: 1 (6 in all; the one on 215 with
  the matrices has two `mrow`s). The two axioms are inline `m` after their number, as star-11 does for one-line statements.
- Footnotes: 2 (PDF 213, * and †).

## Judgments for the reviewer

1. **Structure.** No divisions; plain paragraphs. The definitions on PDF 215 ("A *second-order matrix* is one ...")
   and PDF 216 ("A function is said to be *predicative* when it is a matrix") are paragraphs with the defined term in
   `em`, not `definition` blocks: the page sets them as ordinary paragraphs introduced by "the following definitions:".
   The numbered examples (1)-(4) (PDF 215-216) and the summary points (1)-(4) (PDF 219) are paragraphs beginning with
   the printed label.
2. **Example (2), PDF 215.** Its formulas stand on a line of their own, indented, after a short line ending in a colon;
   taken as a display (`md`) inside the paragraph. Examples (1), (3), (4) run their formulas in the text.
3. **Page references.** "on p. 162" (PDF 217) is an `xref` to the paragraph "Let us denote by φ!x̂ ..." on PDF 214
   (`star-12-p162`), which gives the reasons (first-order functions treated as a type through systematic ambiguity).
   "under the heading (3)" (PDF 216) is an `xref` to example (3) (`star-12-ex-3`). Page references into other entries
   are printed text with `<!-- XREF -->`: "pp. 91, 92" (footnote †, star-1, PDF 143-144), "p. 43" (intro-ch2, PDF 95),
   "pp. 127, 128" (star-9, PDF 179-180).
4. **References to other entries.** "Introduction, Chapter II" (footnote *, PDF 213, and in the text, PDF 218) and
   "Chapter II of the Introduction" (PDF 214) are `xref`s to `intro-ch2`; *9, *20, *21 are `xref`s to their chapters; *9·14, *13·01,
   *13·101 are printed text with `<!-- XREF -->`.
5. **"φ ! a ⊃ φ ! b"** (PDF 216, "Thus φ!a, ∼φ!a and φ!a ⊃ φ!b are predicative functions") is printed without dots
   round ⊃, unlike the same formula in example (1); kept as printed (no comment needed: it matches the page).
6. **Hyphenation.** Line-end hyphens removed: arguments, generalization (twice), Accordingly, negation, predicative,
   individual(s) (twice), indefinitely, propositions, first-order/second-order/third-order and common-sense kept with
   their hyphen, since the entry prints them hyphenated mid-line.

## Faint or broken marks

None that needed a reading.

## Looks wrong in the original (kept as printed)

Nothing.

## Unreadable

Nothing.

## Look-alikes

- The class in "x belongs to the class α" (PDF 218) is Greek α (open loop, no top hook), per conventions.md.
- u in "fu", "f ! u" (PDF 218) is Latin italic u. χ in the matrix list (PDF 215) and in f(χ!ẑ) (PDF 217) descends below
  the line: χ, not x. Every "v" between matrices is the disjunction `\vee`.

## Renumbered divisions

None.

## Conventions to add

- None new. Followed star-11's: numbered items as `paragraphs` titled "*12·1"; `\text{Pp}` after `\qquad` in the formula;
  φ!ẑ as `\phi ! \hat{z}`.
