# Notes: *73. Similarity of Classes (star-73)

PDF pages 507–519, printed pages 455–467. The entry starts with its heading at the top of PDF 507
and ends with "This is the Schröder-Bernstein theorem." on PDF 519 (the rest of the page is
blank). There are no running heads, page numbers or signature marks in the file. The signature
"R & W I … 30" at the foot of PDF 517 and "30—2" on PDF 519 are left out.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext`) and wrote `manifest.md`.
- Pass 2: wrote `source/entries/star-73.ptx` one page at a time. Prose comes from the OCR,
  checked against zooms. Every formula comes from 250–300 dpi zooms, and doubtful marks from
  600 dpi zooms. There is a page comment `<!-- page N (PDF M) -->` at each printed page.
- Added two macros to `source/main.ptx`: `\sm`, `\smbar`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 76 numbered definitions/propositions (all of *73·01 to *73·88 as printed; checked
against each page), 134 `md` displays, 1 footnote.

## Structure, following *71 and *72

- The Summary is a titled `paragraphs` (`star-73-summary`), as in star-71 and star-72. The
  propositions it restates are plain `p` with the number as text followed by the display. They
  have no id, so the ids belong to the propositions themselves.
- Each numbered item is a `paragraphs` titled `*73·NNN`, with id `star-73-prop-73-NNN`.
- Two passages of prose stand between propositions and belong to no proposition: PDF 511 ("The
  following propositions, down to *73·241 …") and PDF 517 ("The following propositions give the
  proof of the Schröder-Bernstein theorem …"). Each is a `p` directly in the chapter. Prose that
  follows a proposition and comments on it stays inside that proposition's `paragraphs`.
- Demonstrations: `<em>Dem.</em>` and then one `md`. The rows are aligned at the `⊃` after the
  justification brackets, as star-72 does. The alignment is approximate; each row's content is
  exactly as printed.

## References

- References to propositions of this entry in the prose are `xref text="custom"`: *73·241,
  *73·2, *73·1, *73·25, *73·69, *73·7, *73·8.
- Citations inside demonstrations and inside brackets in the displays stay as text in the math
  (`\text{*73·03·04}`), as in star-71 and star-72.
- References outside this book (Volume II): *102—*106 (PDF 507), *111·111 (PDF 514), *112·231
  and *114·561 (PDF 516), *94 (PDF 517). Each is written as printed, followed by `<!-- XREF -->`.
- I made no references to other entries of this volume in the prose; none occurs there.

## Readings a reviewer should check

- PDF 507, summary: "the relative product of D↾(1→1) and (1→1)↿ Ɑ̆". I read the first sign as ↾
  (barb at the top, pointing right) and the second as ↿ (barb at the top, pointing left), with a
  breve over the reversed D. Both readings come from the zoom (p507a).
- PDF 512 (*73·34) and PDF 514–515 (*73·5, *73·501): the inclusion between relations has a dot
  inside the ⊂ (sm² ⊂̇ sm, R_ε↾Cl‘Ɑ‘R ⊂̇ sm). Written `\mathrel{\dot\subset}`.
- PDF 516 (*73·69, *73·701): the union of relations has a dot inside the cup (R ∪̇ I↾γ, R ∪̇ S),
  confirmed at 600 dpi (zoom p516g). Written `\mathbin{\dot\cup}`. The union of classes (α ∪ γ)
  has no dot.
- PDF 518: the breves over R in the statements of *73·812, *73·821 and *73·83 are small but
  present (600 dpi zooms p518f–h).
- PDF 513 (*73·42 and the prose after it): ῐ“α, a breve over iota. Written `\breve{\iota}`.
- PDF 513 (*73·4): Cnv↾λ, with the barb at the top pointing right.
- PDF 515: "(3) R̆/R" and "*73·51 R̆/R" are substitutions written as fractions. Written
  `\dfrac{\breve{R}}{R}` inside `\left[ … \right]`, as appendix-b does.
- Not-equal (PDF 508 prose; PDF 517, *73·72 Dem.) is printed as = with a vertical stroke.
  Written `\neq`, as star-55 does.

## Looks wrong in the original (kept as printed)

- PDF 508: "*I.e* R↾β is a correlator …": there is no point after the e (zoom p508c). Kept, with
  a comment.
- PDF 519, *73·86 Dem. line (2): "⊢ . *34·36 . ⊃ ⊢ : Ɑ‘(R|S) ⊂ Ɑ‘S". There is a colon after the
  assertion sign although no "Hp ." follows. Kept.

## Faint marks (not questions)

- PDF 511: a speck in the left margin by *73·24. Left out.
- PDF 512: a speck in the right margin of the *73·301 Dem. Left out, with a comment in the
  source.
- The page images show none of the OCR's nonsense lines ("[set sideways on the page: …]"); they
  are OCR noise.

## Footnote

PDF 517, on "Zermelo*": "*Math. Annalen*, vol. LXV. Heft 2, February 1908." The journal is a
`pubtitle`. The volume number is printed in small capitals and written LXV, with a comment.

## Renumbered divisions

None.

## Conventions to add

- **sm and the barred sm (*73·01, ·02):** similarity between classes is
  `\sm` = `\mathrel{\mathrm{sm}}`, and the barred form is `\smbar` =
  `\mathrel{\overline{\mathrm{sm}}}`. Both are now macros in main.ptx and match the forms already
  used in introduction-second-edition and list-of-definitions. Where "sm" stands as a noun or an
  operand (sm = …, D‘sm, Cnv‘sm, sm²), it is `\mathrm{sm}`.
- **Not-membership "x ~ε α":** other entries write it several ways (`x \sim\in`, `{\sim}\in`,
  `\mathbin{\sim\in}`, `\mathrel{\sim\in}`). I used the most common, `x \sim\in \alpha`. One
  form should be fixed for the book.
- **Substitution in a citation (e.g. "*73·51 R̆/R"):** `\left[\text{*73·51} \, \dfrac{\breve{R}}{R} … \right]`.

## Not done

I did not build HTML or PDF; the worker and the reviewer do that.
