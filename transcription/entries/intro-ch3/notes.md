# Notes: intro-ch3 (Introduction, Chapter III, Incomplete Symbols; printed pp. 66–84, PDF 118–136)

## What was done
- Pass 1: read the OCR text and every page image of PDF 118–136; manifest written.
- Pass 2: transcribed the whole entry, from the heading "CHAPTER III / INCOMPLETE SYMBOLS"
  (PDF 118) to the last paragraph on PDF 136 (part-1 begins on PDF 137). Prose from the OCR,
  checked against the page images; every display read on the page image and zoomed
  (300 dpi, 600 dpi where a sign was in doubt). Running heads, folios and the signatures
  "5—2" (PDF 119), "R & W I" and "6" (PDF 133), "6—2" (PDF 135) left out. One page comment for each
  printed page 66–84.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays counted page by page against the scan: 3, 1, 5, 13, 16, 14, 0, 0, 0, 0, 1, 2, 11,
  13, 4, 11, 18, 8, 4 lines (PDF 118–136); the file has the same.

## OCR errors corrected (the page shows the right word)
Too many in the mathematics to list (all formulas were read from the image). In prose:
"not.a" → "not a", "2.e."/"z.¢."/"7.e."/"1.8." → *i.e.*, "eg." → *e.g.*, "thé" → "the",
"definiensis" → "*definiens* is", "and:the" / "and·the" → "and the", "eatensional" →
*extensional*, "exeluded" → "excluded", "defintens" → *definiens*, "ts Scott" → "*is* Scott",
"istrue" → "is true", "set. of" → "set of", "ment. as" → "ment as", "to-predicative" →
"to predicative", "Of. p. 53" → "Cf. p. 53", "pp. 383—41" → "pp. 38—41", "(8)" → "(3)".
The page-124 paragraph "It is an old dispute …", which the OCR put "sideways", is the
second paragraph of that page and is in its place.

## Looks wrong in the original (kept as printed)
- PDF 122, display (4): "(∃c) :. φx . ≡x . x = c :. (∃d) : ψx . ≡x . x = c : f(c, d)". The second
  "x = c" should by the argument be "x = d" (compare (5)). Zoomed at 600 dpi: the page prints c.
- PDF 124: the paragraph ending "… except as incomplete symbols" has no full stop (600 dpi).
- PDF 133, first display: "(∃ψ) . φ̂ ! x ≡x ψ ! x . f{ψ ! ẑ}" has a circumflex over φ; the next
  display, and the definition of f ! α, have none. Kept, with a comment.

## Faint or broken marks
None that change the reading.

## Judgments for the reviewer
- Structure (PDF 118, 123, 133): the run-in italic heads "(1) Descriptions.", "(2) Classes.",
  "(3) Relations." are titled `paragraphs` with the printed label in the title (as pitfalls.md
  says for run-in heads). PreTeXt prints them bold, not italic. No division is renumbered.
- Display labels (1)–(5) on PDF 122 are written by hand with `\tag{n}` (the book keeps printed
  numbers) and referred to with `xref text="custom"`.
- Requisites (1)–(5) (PDF 128–129) are run into one paragraph, as printed; PreTeXt has no
  inline target, so the references "(1) and (4)" (PDF 129) and "(2) and (3)" (PDF 130) are
  xrefs to that paragraph, `intro-ch3-requisites`.
- Words set at the left of a display ("will mean", "while", "but", "and", "the scope is",
  "which we defined as", "without having", "is equivalent to", "Just as we put", "so we put",
  "it would mean", "The inference", "and this *does* imply", "*i.e.*", "Thus") are prose between
  the displays, not text inside them. Every formula keeps its own display.
- The quoted sentence displayed on PDF 120 ("'x wrote Waverley' is always equivalent to 'x is
  Scott,'") and "the round square = the round square." (PDF 135) are displays of words, set
  with `\text{}` in `md`; the quotation marks of displayed quoted formulas ("“∼E!(℩x)(φx),”",
  "“χ!ẑ = θ!ẑ,”", and on PDF 132, 133) are `\text{“}`…`\text{,”}`, as in appendix A.
- The footnote of PDF 133 is marked inside the display "… Df*."; a footnote cannot sit in
  mathematics, so it follows the display.
- `\neq` for the "=" with a vertical stroke on PDF 123 (twice), as scans.md says.
- "E !" is upright roman: `\mathrm{E}\,!` (conventions.md writes `E!`; the page's E is upright).
- PDF 125: the last two of the many φ ! ẑ in the paragraph are printed φ ! x̂ (zoomed); kept.
- PDF 128: "the class ẑ(ψ ! z)" has no circumflex on the second z (600 dpi); kept.
- PDF 132: "fα = . (∃ψ) …" has one dot after "=" and none before; and "φx ≡x ψx" in the
  quoted proposition has no dots round ≡x. Both kept as printed.
- "pp. 38—41" (PDF 131) is set with `<ndash/>` as a page range.
- Greek: α, β, γ, κ, θ, χ, ψ, φ are each clear on the zooms; the class letter in "a-functions",
  "a-classes" (PDF 128) is italic Latin a (hooked top, closed bowl), the individual named "a"
  just before; set as `a`.

## Page references to other entries (written as printed, with XREF comments)
- PDF 118 footnote "Cf. pp. 30, 31." → intro-ch1, pages 30–31 (PDF 82–83).
- PDF 125 footnote "Cf. p. 53." → intro-ch2, page 53 (PDF 105).
- PDF 129 footnote "Chapter I (p. 25)" → intro-ch1 (xref), page 25 (PDF 77).
- PDF 131 "Chapter II (pp. 38—41)" → intro-ch2 (xref), pages 38–41 (PDF 90–93).
- PDF 132 "(cf. pp. 15, 16)" → intro-ch1, pages 15–16 (PDF 67–68).
- PDF 135 footnote "Cf. p. 8." → intro-ch1, page 8 (PDF 60).
"Chapter II" (PDF 129 footnote, 133, 134) is an xref to `intro-ch2`; "∗21" (PDF 133 footnote) to
`star-21`.

## Renumbered divisions
None.

## Conventions to add
- Upright `\mathrm{E}\,!` for the "E !" of descriptions (the convention's `E!` would be italic).
- Negated membership "∼ε" as `\mathrel{{\sim}{\in}}` (the form appendix C already uses).
- Run-in numbered heads of an Introduction chapter ("(1) Descriptions.") as titled `paragraphs`.

## Unreadable
Nothing.
