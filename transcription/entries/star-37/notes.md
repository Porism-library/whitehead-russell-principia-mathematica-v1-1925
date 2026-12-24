# Notes: *37. Plural Descriptive Functions (PDF 331-347, printed 279-295)

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-37.ptx` page by page. Prose is from the OCR,
  checked against the page image; every formula was read from zooms (about 270-290 dpi,
  600-900 dpi for doubtful marks). The house style of `star-36.ptx` and `star-35.ptx` is
  followed: the Summary as one titled `paragraphs` (`star-37-summary`), its restated
  propositions as plain paragraphs with displays; each numbered definition or proposition
  after the rule on page 282 as a titled `paragraphs` (`star-37-prop-37-NNN`), its
  demonstration under an italic *Dem.* in an aligned `md`, labelled lines with `\tag{n}`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Counts: 138 numbered items (all of *37·01 to *37·82 that the pages print), 213 displays,
17 page comments, 2 footnotes. Displays were counted page by page against the scan.

## References

- Prose references to propositions of *37 are `xref`s to `star-37-prop-37-NNN`.
- Into other entries (transcribed, targets exist): *10·42 (`star-10-prop-10-42`) and
  *10·5 (`star-10-prop-10-5`) on PDF 336; *32·12·121 (`star-32-prop-32-12`) on PDF 345.
- "(in *70)" on PDF 345 is printed text with `<!-- XREF: *70, in Volume II -->`.
- References inside demonstrations and in square brackets are math text, as in the other
  entries.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 337, *37·264 statement: "≡ . E! β ∩ R̆‘‘α" (upright E, 600 dpi), where line (3)
  of its demonstration (PDF 338) has "∃ ! β ∩ R̆‘‘α".
- PDF 344, *37·67 Dem.: the lines from *37·6 and [(1)] end "x = (R|S)‘γ}" and
  "x = R‘S‘γ}" (600 dpi), where the statement has "R‘S‘z".
- PDF 345, *37·68 Dem., last line: "= R‘‘z : ⊃ ⊢ . Prop" (600 dpi), where the
  proposition has "R‘‘γ".

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 333, Summary *37·29: a short bar over the last Λ ("R̆‘‘Λ = Λ̄"). The statement of
  *37·29 itself (PDF 338) has a plain Λ, so it is read as Λ.
- PDF 333, Summary *37·412: the point of the star number is missing ("*37 412").
- PDF 340, *37·37: the point after ⊢ is faint, with a tail; read as ".".
- PDF 340, *37·402 Dem. line (2): a speck beside the ∩; not a dot over it.

## Judgments for the reviewer

- PDF 346, *37·76 Dem., first line "⊃ ⊢ :. α ∈ R→‘‘β": at 900 dpi the dot group after
  the second ⊢ shows a colon followed by a lower dot and a slanted, broken mark above it.
  It could be "::" with one dot damaged; it is read as ":." because the demonstration
  closes with ":. ⊃ ⊢ . Prop". Worth a look, since the number of dots is the scope.
- PDF 336: the footnote mark of the Jungius quotation stands inside the quotation
  ("describit*.”). PreTeXt allows no `fn` with italic content (`<em>n.</em>`) inside `q`,
  so the `fn` follows the closing quotation mark (comment in the file).
- PDF 331: in *37·02 and *37·23 the circumflexes are written `\hat{\alpha} \hat{\beta}`;
  in *37·7, ·701, ·79, ·791 `\hat{\alpha}`, `\hat{\beta}`.
- PDF 332: "λ" (class of relations) is an upright small lambda, written `\lambda`; "D" in
  "say D", "D‘‘λ" is the upright domain sign `\mathrm{D}`; "×n" is `\times n`.
- PDF 333/341, *37·41 and *37·413: the sign between R and α is the field-limiting sign of
  *36 (barbs at top and foot), written `R \fieldlim \alpha`; *37·41 cites *36·11. The
  sign in *37·401, ·412, ·421 has a barb only at the top: `R \upharpoonright \beta`. The
  left-barbed sign of *37·4, ·402, ·411, ·42 is `\alpha \upharpoonleft R`.
- PDF 333, 347: the sign of *37·8-·82 and of "α ↑ β" in the summary is the upward arrow,
  `\uparrow`, as in *36 (*36·29).
- Substitution fractions in brackets ([*37·15 R̆/R . *33·2], [*37·35 Q_ε/Q . ...],
  "⊢ . (2) R̆/R .") are `\tfrac{...}{...}`.
- Long statements with their reference on a second printed line (*37·103, *37·302,
  *37·351, *37·352) keep the break as a second `mrow`.
- Running heads, page numbers and the signature marks "R & W I" (PDF 341) and "19—2"
  (PDF 343) are left out.

## Conventions to add

- The triple inverted comma of *37·04 (R‘‘‘κ) is `R\text{‘‘‘}\kappa`, as in the List of
  Definitions and Appendix B.
- The suffix epsilon is `R_{\in}`; the converse with suffix `\breve{R}_{\in}`; the suffix
  on a bracket `(\breve{R})_{\in}`, `\{\mathrm{Cnv}\text{‘}(P|Q)\}_{\in}`; square of a
  suffixed relation `R_{\in}^2`.
- "E!!" (*37·05) is `E!!`, after the book's `E!`.

## Renumbered divisions

None.
