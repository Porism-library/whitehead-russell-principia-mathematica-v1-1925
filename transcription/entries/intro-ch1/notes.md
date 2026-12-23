# Notes: intro-ch1 (Introduction, Chapter I), printed pp. 4–36, PDF 56–88

## What was done

- Pass 1: read the OCR text of PDF 56–88 and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/intro-ch1.ptx`, from the heading "CHAPTER I / PRELIMINARY
  EXPLANATIONS OF IDEAS AND NOTATIONS" (PDF 56) to the last word "definitions." (PDF 88);
  Chapter II begins on PDF 89.  Prose from the OCR, checked against the page images; every
  formula read from 270–300 dpi zooms, doubtful marks at 450–600 dpi.  Running heads,
  folios and the signatures "R & W I", "2", "2—2", "3", "3—2" left out.  A page comment
  marks the start of each printed page 4–36.
- Pass 3: `./scan validate` is clean; every reference has its target.  No HTML or PDF build
  (left to the worker and reviewer).
- Displays: counted page by page while writing and checked against the file: 132 `md`
  elements in all (per PDF page: 58:1, 61:3, 62:4, 63:1, 64:1, 65:7, 66:6, 67:1, 68:3,
  69:7, 70:7, 71:3, 72:3, 73:5, 74:6, 75:1, 76:1, 77:8, 78:4, 79:8, 80:8, 81:12, 82:1,
  83:5, 84:2, 85:4, 86:9, 87:6, 88:5; none on 56, 57, 59, 60).

## Markup choices (for the reviewer)

- **Structure.** The chapter has no sections.  Its italic run-in headings ("Variables.",
  "The use of dots.", "Descriptions.", ... 26 of them, listed in the manifest) are each a
  `paragraphs` with the heading as `title` (no final period), running to the next heading.
  The opening paragraph (PDF 56) stands before the first one.
- **No numbered items.** The chapter numbers nothing of its own, so no `number="yes"` and no
  hand tags.  Star numbers at the left of displays ("(*4·1)", PDF 66) are written inside
  the display as `\text{(*4·1)}`.
- **Primitive propositions (2)–(6), PDF 65.** Each stands on its own line at the paragraph
  indent, followed by an "i.e." line.  They are displays with the label inside
  (`\text{(2)}\quad ...\quad\text{Pp,}`); (1) and (7) are prose.  The two Pp of *9 on PDF 72
  are one two-row display with the labels (1), (2).
- **Quoted displays.** Several displays are printed inside quotation marks
  ("“⊢ : p v q . ⊃ . q v p,”", PDF 61, 62, 68, 69, 70).  A display cannot hold `q`, so the
  marks are written as `\text{“}` and `\text{”}` inside the display.
- **Words at the left of a display line** ("rather than", "or", "we may infer", "We have",
  "This gives us", "Just as we have" / "so we have", "which leads to", "Similarly", "and",
  "whence", "This leads to"; PDF 69, 70, 78–81, 85, 86, 88) are prose between two displays,
  with a comment.  "Thus paternal grandfather = (father)², / maternal grandmother =
  (mother)²." (PDF 87) is "Thus" plus a two-row display aligned on "=".
- **Footnotes inside quotations** (PDF 73 "satisfy*", PDF 83 "Classical Dictionary*.")
  are placed just after the closing quotation, since PreTeXt allows no `fn` inside `q`;
  a comment records the printed position.
- **Book titles** printed in roman — *Waverley* (PDF 75, 83) and *Classical Dictionary*
  (PDF 83) — are `pubtitle`, as the standing rules ask; they will set in italic.
  *Formulario Mathematico* (PDF 56) and *Algebra und Logik der Relative* (PDF 84 fn) are
  italic in print and `pubtitle` too.
- **Dot groups** follow the conventions (`\mathpunct{.}`, `:`, `:.`, `::`); each was counted
  on a zoom.  Notable as printed: PDF 66 *4·4 "⊢ :. p . q v r . ≡ : ..."; PDF 68
  "(x) . φx . v . p : = . (x) . φx v p"; PDF 80 "⊢ : α = α ∩ α" (colon after ⊢).
- **Signs.** ε (membership, and the letter ε named on PDF 57 and 77) is `\in` everywhere,
  per conventions; "x ∼ε α" is `x \mathrel{{\sim}\in} \alpha`; not-equal (= crossed by a
  vertical stroke, PDF 81, 83) is `\neq`; dotted relation signs `\mathbin{\dot\cap}`,
  `\mathbin{\dot\cup}`, `\dot{-}`, `\mathrel{\dot\subset}`, `\dot\exists`, `\dot\Lambda`,
  `\dot{V}` (PDF 81, 84, 86, 87); converse `\breve{R}` (PDF 84), `\breve{\iota}` (PDF 88,
  the breve checked at 450 dpi on all three occurrences); arrows `\overrightarrow{R}`,
  `\overleftarrow{R}` (PDF 85); converse domain `\convdom` (PDF 86); `R_{\in}\text{‘}\alpha`
  (PDF 87); E! written `E!` as the conventions say (printed upright).  Cls, Rel, Cnv, sg,
  gs, D are `\mathrm`.
- **References.** "Chapter II/III" (and "next Chapter", PDF 76) are `xref`s to
  `intro-ch2`/`intro-ch3`; "*1", "*9", "*20", "*33", "*40" to the star entries.
  Propositions in other entries (*2·75, *2·11, *3·24, *3·03, *1·7, *1·71, *1·72, *4·13,
  *9·11, *13·01) are printed text with `<!-- XREF -->` comments; the bracketed numbers inside
  displays on PDF 66 are plain text.  Page references inside the entry: "pp. 16, 17"
  (footnote, PDF 61) → `intro-ch1-dots-examples-2` (the paragraph on scope, pp. 16–17);
  "pp. 9 and 10" (footnote, PDF 69) → `intro-ch1-dots-rule` (the rule of dots, pp. 9–10).
- Line-end hyphens joined (Dis-junctive, determina-tion, propo-sition, enun-ciation,
  in-structed, exten-sional, aggre-gate, corre-sponds, pre-liminary, de-fining, ...).

## Looks wrong in the original (kept as printed)

- **PDF 86, line "have in general R  R = R":** the page prints a space and no stroke
  between the two R's (checked at 600 dpi); the sense requires R|R.  Kept as printed
  (`R \;\; R = R`) with a comment.  **Reviewer: this changes the mathematics; confirm
  whether to keep the gap or supply the stroke.**
- PDF 71: "namely φẑ, is a real variable" — printed with z where the sentence speaks of x
  (φx̂ elsewhere in the paragraph).  Not strictly wrong (any letter may be used); kept.
- PDF 84: "cause of effect husband of wife" — no comma after "effect" at the line end.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 61: a speck over the z of the first "(x, y, z)"; read z.
- PDF 63: a speck over the first e of "declaration".
- PDF 64: after "in what follows" a comma with a faint speck above it, like a semicolon;
  read as a comma.
- PDF 72: after "formally implies ψx" a small comma-like mark before the semicolon; read
  as the semicolon alone.
- PDF 74: a speck before "x = y" (the display after "Identity."); ignored.

## Renumbered divisions

None.

## Conventions to add

- Italic run-in headings in the Introduction's chapters become `paragraphs` with a title.
- Quotation marks printed around a displayed formula: `\text{“}` / `\text{”}` inside the
  `md`.
- Negated membership "∼ε": `\mathrel{{\sim}\in}`.
- Not-equal (= with a vertical stroke): `\neq`.
- Converse of a Greek letter (ῐ): `\breve{\iota}`.
- Star numbers cited in prose: ASCII "*" with U+00B7 ("*4·13"), as in appendix-a and
  conventions.md (intro-opening used U+2217; the book should pick one).

## Unreadable

Nothing.
