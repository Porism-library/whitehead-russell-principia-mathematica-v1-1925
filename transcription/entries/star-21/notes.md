# Notes: *21. General Theory of Relations (star-21)

PDF 252–256 (printed pages 200–204). Transcribed into `source/entries/star-21.ptx`.
`./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: read the five page images with the OCR beside them; manifest in `manifest.md`.
  The entry runs from the heading at the top of PDF 252 to the foot of PDF 256.
- Pass 2: prose from the OCR, checked against zooms; every formula read from zooms at
  270–300 dpi, single places at 600 dpi (zooms in `zoom/`). Built in the house style of
  *20: the summary is a titled `paragraphs` (`star-21-summary`) running to the rule on
  PDF 254; its restated propositions are plain `p`s ("*21·15." then an `md`); each
  proposition after the rule is a titled `paragraphs`, title the printed star number, id
  `star-21-prop-21-NNN`; PreTeXt numbers none. Every formula set on its own line is an
  `md`. A bracketed citation printed on the same line is `\qquad \text{[...]}`; one
  printed on a line of its own is a second `mrow`. Citations inside the mathematics
  stay text, as in *20.
- Display count per page, checked against the file: PDF 252: 6; 253: 6; 254: 18; 255: 21;
  256: 16.
- Pass 3: whole-book validation clean.

## References

- Own entry: xrefs to `star-21-prop-21-*` (*21·01, *21·01·02 as adjacent xrefs,
  *21·07, *21·071, *21·2·21·22) and `star-21` (*21, PDF 256).
- "cf. p. 200" (PDF 254, after *21·01): `xref` with `text="custom"` to the paragraph on
  the substitution convention, `star-21-substitution-convention` (PDF 252). Judgment:
  "the convention as to order" is that paragraph (it is what "The above convention as to
  order" refers to); the paragraph "In *21·01 the alphabetical order…" just above it on
  the same page also bears on it.
- *20 → `star-20`; *20·03, *20·5·51·52, *20·6, *20·62, *20·631, *20·632, *20·633,
  *20·701·702·703 → `star-20-prop-20-*`.
- *12·1, *12·11 → `star-12-prop-12-1`, `star-12-prop-12-11`; *11 → `star-11`; *10 →
  `star-10`.
- Citations inside formulas and the "[Proof as in *20·NN]" brackets in displays are
  text, not links (house style of *20). In the four word-propositions (*21·62, ·631,
  ·632, ·633) the bracket is in prose, so its number is an xref.
- For other entries: an XREF comment pointing at *21 or *21·NN (e.g. in star-20, PDF 242)
  can now be an xref to `star-21` or `star-21-prop-21-NN`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 254, *21·111: the hypothesis prints "g {φ!(x, y)}" without circumflexes, where the
  f before it has "f {φ!(x̂, ŷ)}" (600 dpi). Comment in the source.
- PDF 256, *21·702: "f (x, R) . ≡_{R,x} . g ! (R, x)" — the right side keeps the order
  (R, x) of *21·701. Comment in the source.
- PDF 256, *21·704 and *21·705 both say "[Proof as in *20·703]". Kept (no comment needed;
  it may be intended).

## Faint marks read at their sensible reading

- PDF 255, *21·19, "(*13·01)": the point is faint; read *13·01.
- PDF 256, *21·55: a speck before ⊢; ignored.

## Judgments for the reviewer

- PDF 252: the summary restates *21·01, ·02, ·03 (and, on 253–254, ·15, ·31, ·43, ·3,
  ·151); as in *20 these are plain paragraphs without ids, and the ids go to the
  propositions after the rule.
- PDF 253: the unnumbered definition "(R) . fR . = . (φ) . f{x̂ŷφ!(x, y)} Df." prints a
  full stop after "Df"; kept as `\text{Df.}`.
- PDF 256, *21·704, ·705: the letter is α (round loop, no top hook; 600 dpi), not a.
- PDF 254, *21·072 and PDF 256, *21·55–·58: the iota is the inverted ℩ (hook at top),
  `\text{℩}`.
- PDF 256, *21·71: the dot group after ⊢ read as ":." (600 dpi), as in *21·64.
- Second lines of propositions (citations, continued formulas) are indented with
  `\qquad`s in an aligned `md`, approximating the page's placement (some flush right).
- "Rel" is `\text{Rel}`, as *20 writes "Cls".

## Conventions to add

- "Rel" (and "Cls") as `\text{Rel}` / `\text{Cls}` in mathematics.
- Summary restatements of propositions: plain `p` without id; the id belongs to the
  numbered proposition after the rule (already the practice of *20).

## Unreadable

Nothing.
