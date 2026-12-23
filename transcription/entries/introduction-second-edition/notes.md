# Notes: Introduction to the Second Edition, PDF 19–52, printed xiii–xlvi

## What was done

- **Pass 1.** I read the OCR of all 34 pages and looked at every page image. The manifest
  is in `manifest.md`. The OCR is poor on this entry: PDF 20, 31, 32, 35, 43, 47, 49 and 50
  came out partly "set sideways", and almost every formula is garbled. So the prose was
  checked against the page images line by line, and every formula was read from the image.
- **Pass 2.** Wrote `source/entries/introduction-second-edition.ptx`. Prose comes from the
  OCR, corrected against the image. Mathematics was read from zooms at 270–300 dpi of every
  display and of dense inline formulas (about 60 zooms, in `zoom/`). Page comments
  `<!-- page xiii (PDF 19) -->` … `<!-- page xlvi (PDF 52) -->` mark every page.
- **Pass 3.** `./scan validate` is clean, and every reference has its target. No HTML or PDF
  build was made, as the job says.
- No figures, and no macros added to `main.ptx`.

## Structure (please check)

- **No sections in a preface.** The schema allows only `p`, `paragraphs`, `blockquote` and
  the like in a `preface`. So the printed divisions I–VII, and the numbered divisions 1–4 of
  II, are each a titled `paragraphs`, with the printed numeral in the title ("I. Atomic and
  Molecular Propositions", "1. *Definition of "individual"*"). PreTeXt numbers none of them,
  so no division is renumbered.
- **Heading of II (PDF 25).** The heading of II is followed at once by the heading of 1. An
  empty `paragraphs` is invalid, so the II block holds a single empty `<p/>`. A reviewer may
  prefer another solution, such as joining the two headings in one title.
- **Main headings in title case.** The main headings are printed in capitals, and the
  subheadings in italic ("Definition of …"); the italic is kept with `em` in the title.
- **No theorem blocks.** A preface allows none. So the unheaded "important proposition"
  (PDF 44, "Whenever (φ).g!(φ!ẑ, x) is known to be true …") and the definitions of
  "matrix", "general proposition" and "first-order proposition" (PDF 28–29) are paragraphs.
  The proposition has an `xml:id`, and the two later references to it (PDF 45, 46) link to it.
- **List of works (PDF 51–52).** This is an unmarked `ul` inside the paragraph that
  introduces it, since a preface has no `references` division. Authors' names are printed in
  small capitals; they are written here in ordinary case. Italic book and journal titles are
  `pubtitle`; "ib." is `em`. Roman numerals printed in small capitals ("Vol. xiv") are
  lowercase. Chwistek's footnote on PDF 20 ("See references at the end of this
  Introduction") links to this list.
- **The atomic-proposition list (PDF 21)** "R₁(x), meaning …" is an unmarked `ul` (four
  indented lines).

## Displays and their markup

- Every formula set on its own line is an `md`. Where a line starts with a word ("and",
  "or", "i.e.", "Thus", "Then", "Similarly", "Hence", "whence"), the word is `\text{}` at the
  head of the row, and `&` lines up the formulas as the page does.
- Hand labels are `\tag{…}`: (1), (2) on PDF 43; (A) on PDF 43; (B) on PDF 44; (A), (1), (2)
  on PDF 46; (A), (B) on PDF 49; (C) on PDF 50. The labels restart in each section, so
  each cited one has its own `xml:id` and its references are `xref text="custom"`.
- **Kept as prose, not displays** (lines that mix words and formulas, or labelled items):
  - PDF 24: the rule of inference ("Given, whatever elementary propositions … both
    "⊢.F(p,q,r,…)" and "⊢.F(…)|{G(…)|H(…)}," we can infer …"). Its second line is indented
    further, but it is a sentence with formulas in quotation marks.
  - PDF 23: "If p, q, r are elementary propositions, given p and p|(q|r), we can infer r."
    This is printed as an indented paragraph.
  - PDF 33: the primitive propositions (1)–(4), printed as indented paragraphs.
  - PDF 20: the paragraphs (1)–(3).
- **Displays of prose:** PDF 22 "Given p and p|(q|r), we can infer r." is centred on its
  own line, and is an `md` with `\text`. On PDF 24, 26, 27 and 29, displays printed inside
  quotation marks (“⊢ . F(p, q, r, …)”, “(∃x) . φx.”) keep the marks as `\text{“}…\text{”}`
  inside the math, since `q` cannot enter math.
- The `*8·1.` / `*8·11.` lines on PDF 29 are flush left. They are an `md` with the
  numbers as `\text{*8·1.}`. They are Appendix A's propositions, so they are not given ids
  here.
- I counted the displays page by page while writing, against each page image.

## References to other entries

- `*1`, `*5`, `*9`, `*20`, `*73`, `*90` → `xref` to `star-N`. `*1—*5` is two `xref`s
  joined by `<mdash/>`, as appendix-a does.
- `*8` and "Appendix A" → `xref` to `appendix-a`; "Appendix B" → `appendix-b`; "Appendix C"
  → `appendix-c`; "Part II, Section E" → `part-2-section-e`.
- Propositions inside other entries (`*1·2·3·4·5·6`, `*1·11`, `*12·1·11`, `*9·1`, `*9·11`,
  `*13·1`, `*40·81`, `*72·341`, `*73·8`, `*73·81`, `*73·82`) are written as printed, with
  `<!-- XREF: … -->`.
- References into Volumes II and III (`*102`, `*211·63—·692`, `*214·3—·34`, `*211·64`,
  `*250·01`, `*250·122`, `*310`, "Part III, Section C") are text with an XREF comment saying
  they are outside this book.

## Glyph readings a reviewer should check

- **a / α.** Settled by the glyph shape on zooms (the conventions' rule):
  - PDF 46: in κ = α̂(R̆"α ⊂ α . a ε α) and R̆"p'κ ⊂ p'κ . a ε p'κ, R←*'a, aR*z, a ε β, the
    individual is italic *a* (closed bowl, hooked top). The classes are α.
  - PDF 45: (α) . fα, f(p'κ).
- **The old not-equal sign** (PDF 48, "ξ ≠ R̆'y"). It is an equals sign crossed by a
  vertical stroke, written `\neq` as `references/scans.md` advises.
- **ẑ against x̂** (PDF 34, 36, 37, 39). Each was read on a zoom: "x and φ ! ẑ" (PDF 34);
  "φ ! x̂" in "Every elementary proposition is a value of φ ! x̂" (PDF 35) and "define a
  function φ ! x̂" (PDF 36); "F ! {f ! (φ̂ ! ẑ, x̂), …}" (PDF 39, with a circumflex over φ
  as printed).
- **φ¹ẑ against φ² ! ẑ** (PDF 39). The page prints "(φ¹) . f ! (φ¹ẑ, x)" with no "!", and
  "(φ²) . f ! (φ² ! ẑ, x)" with "!", but "(φ²) . f ! (φ²ẑ, x)" in the last line. Kept as
  printed.
- **Dots after ⊢.** PDF 24 prints "⊢ : p ⊃ q . ⊃ . s|q ⊃ p|s", and PDF 34 prints
  "⊢ . p ⊃ q . ⊃ . s|q ⊃ p|s" (a single dot). Both were checked on zooms and kept.
- **ṗ'λ** (PDF 49), with a dot over p: `\dot{p}`.
- **R←\*** (PDF 46). The arrow spans R and the star: `\overleftarrow{R_*}`. **P←"** (PDF
  51) is `\overleftarrow{P}`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 32: "the definitions of {(x) . φx)} | q": one closing parenthesis too many (comment in
  the source).
- PDF 40: "without interfering with the truth of any logical proposition which φ!x is a
  part": "of" is missing (comment in the source).
- PDF 52: "M. Schönwinkel" (the name is usually spelled Schönfinkel). The page prints W.

## Faint or broken marks (sensible reading kept)

- PDF 25: the first stroke in {p|(q|q)} is broken in the print; read as a stroke.
- PDF 20: a speck between "his" and the opening quotation mark in footnote * ("In his “Theory
  …") is ignored.

## Hyphenation

Words broken at line ends are joined: molecular, implication, Consequently, justification,
propositions, condensed, existence-propositions, elementary, generalization, individuals,
indicate, constructed, sometimes, enlarge, independently, proposition, Amsterdam,
Mathematiker-Vereinigung (the hyphen is the name's own), Cambridge. "well-defined"
(PDF 41) is hyphenated at the line end and kept, since "well-ordered" is hyphenated mid-line.
"Schröder-Bernstein" keeps its hyphen.

## Conventions to add

- Preface divisions: a `preface` allows no `section`. Its printed divisions are titled
  `paragraphs` blocks, with the printed numeral in the title.
- φ ! x (function with elementary values): `\phi ! x`; φ ! ẑ: `\phi ! \hat{z}`.
- ~ε (not a member): `x \mathrel{{\sim}\in} \alpha`.
- The old crossed equals sign: `\neq`.
- Membership as a subscript (P_ε): `P_{\in}`, as the conventions already do for R_ε.
- Upright names: `\mathrm{A} ! x`, `\mathrm{Cl}\text{‘}\alpha`, `\alpha \mathrel{\mathrm{sm}} \beta`,
  `\mathrm{Rl}\text{‘}P`, `\mathrm{Potid}\text{‘}R`, `\mathrm{NC\,induct}`, `\mathrm{Bord}`,
  `\mathrm{Cl\,ex}`, `\mathrm{min}_P`, `1 \rightarrow 1`.
- ṗ (dotted p of relations): `\dot{p}`.
- The ancestral with an arrow: `\overleftarrow{R_*}`.
- A formula in quotation marks on a line of its own: `\text{“}…\text{”}` inside the `md`.

## Renumbered divisions

None. The divisions are `paragraphs` blocks, which keep their printed labels:
I → `introduction-second-edition-i`, II → `-ii`, II.1–4 → `-ii-1` … `-ii-4`, III → `-iii`,
IV → `-iv`, V → `-v`, VI → `-vi`, VII → `-vii`. "Section III of this Introduction"
(PDF 27) links to `-iii`.

## Not done

- No HTML or PDF build (by the job's terms). So `\overleftarrow{R_*}`, `\convdom`,
  `\mathrel{{\sim}\in}` and the empty `<p/>` of II have not been seen rendered.
