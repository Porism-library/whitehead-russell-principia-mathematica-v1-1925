# Notes: *22. Calculus of Classes (star-22)

PDF 257–264 (printed pages 205–212). Transcribed into `source/entries/star-22.ptx`.
`./scan validate`: clean; every reference has its target.

## What was done

- Pass 1: read the eight page images with the OCR beside them; manifest in `manifest.md`.
  The entry runs from the heading near the top of PDF 257 to the foot of PDF 264.
- Pass 2: prose from the OCR, checked against zooms at 270–300 dpi; every formula read
  from zooms, single places at 600 dpi (zooms in `zoom/`). Built in the house style of
  *20 and *21: the summary is a titled `paragraphs` (`star-22-summary`) running to the
  rule on PDF 259; its restated propositions are plain `p`s ("*22·51." then an `md`);
  each proposition after the rule is a titled `paragraphs`, title the printed star
  number, id `star-22-prop-22-NNN`; PreTeXt numbers none. Proof lines are aligned `md`s,
  citation column left of `\amp`; labels (1), (2) are `\tag{}`.
- Display count per page, checked against the file: PDF 257: 5; 258: 6; 259: 24;
  260: 21; 261: 18; 262: 14; 263: 22; 264: 7.
- Pass 3: whole-book validation clean.

## References

- Own entry: xrefs to `star-22-prop-22-*` (in the summary's list of postulates, and in
  prose: *22·33·34·35, *22·64·65, *22·62, *22·621, *22·63, *22·68·69, *22·84·85·86·87,
  as adjacent xrefs where printed as a run).
- Whole entries: *20, *21, *23, *24, *25, *10 → `star-20`, `star-21`, `star-23`,
  `star-24`, `star-25`, `star-10`.
- Into transcribed entries: *20·43 → `star-20-prop-20-43`; *10·11 → `star-10-prop-10-11`;
  *10·41 → `star-10-prop-10-41`.
- Into entries not yet transcribed (printed text + `<!-- XREF -->`): *24·24, *24·26,
  *24·21·22, *24·1 (twice: PDF 258, 260); *4·78, *4·79 (PDF 261); *4·44 (twice, PDF 262);
  *90·102, *90·132 (PDF 264).
- Citations inside formulas and brackets stay text, as in *20 and *21.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 260, *22·47: the citation "[22·43·44]" has no star (600 dpi). Comment in source.
- PDF 263, *22·84 "−(α ∩ β) = −α v −β" and *22·85 "α ∩ β = −(−α v −β)": the sign is
  the pointed disjunction v, not the class sum ∪ that the sense (and *22·86, *22·87)
  would lead one to expect (600 dpi, compared side by side with ∪ in *22·86). Written
  `\vee`, with a comment. A reviewer may want to confirm against another printing.

## Faint marks read at their sensible reading

- PDF 258, postulate VI: the full stop after "x ≠ y" is worn into a small hook; read as a
  full stop. Comment in source.
- PDF 260, *22·47: a speck below the citation; ignored.
- PDF 264, *22·94: a speck under the colon after ⊢, and one before "proof" in the prose
  after it; ignored.

## Judgments for the reviewer

- PDF 257–259: as in *20, *21, the summary's restated propositions are plain paragraphs
  without ids; the ids go to the propositions after the rule.
- PDF 257–258: Huntington's ten postulates are a narrow `dl`, labels "I *a*" … "VI" as
  titles (PreTeXt prints them bold; the page sets them roman with italic letter). The
  following list "I a, in *22·37, namely “…”" is one `p` per line.
- PDF 257: the footnote's journal "Trans. Amer. Math. Soc." is `pubtitle`.
- PDF 258: the not-equal sign (= with a vertical stroke) in VI and in "⊢ . Λ ≠ V" is
  `\neq`, as *13 writes it.
- V (universal class) written `\mathrm{V}` (upright, as printed, and as in the List of
  Definitions); relational signs on PDF 258 as `\dot\cup`, `\dot\cap`, `\dot\Lambda`,
  `\dot{\mathrm{V}}`; the dots are clearly present (270 dpi).
- PDF 260 *22·43 and PDF 262 *22·63: a colon after ⊢ where a single point might be
  expected; both confirmed on zooms and kept.
- PDF 261: the two unnumbered formulas after *22·59 ("The analogue of *4·78, i.e. …",
  "We have only …") are displays inside the commentary of *22·59; the second ends with
  the sentence's full stop.
- PDF 263, *22·74: the substitution "(1) γ, β / β, γ" is `\frac{\gamma, \beta}{\beta, \gamma}`
  as in *10 and *13.
- Indentation of continuation lines in proofs approximates the page with `\qquad`s.

## Conventions to add

- Universal class V as `\mathrm{V}` (and `\dot{\mathrm{V}}` for the relation), as the
  List of Definitions has it; intro-ch1 writes plain `V` / `\dot{V}`.
- Not-a-member "∼ε" as `\sim\in` (as *20); intro-ch1 has `\mathrel{{\sim}\in}`.

## Unreadable

Nothing.
