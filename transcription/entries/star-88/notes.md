# Notes: *88. Conditions for the Existence of Selections (star-88)

PDF pages 588–594, printed pages 536–542. File: `source/entries/star-88.ptx`.

## What was done

- **Pass 1.** I read every page image beside the OCR (`./scan pagetext 588 594`) and wrote
  `manifest.md`. The entry fills PDF 588–594 whole: it starts at the chapter heading on 588 and
  ends with *88·53 at the foot of 594.
- **Pass 2.**
  - Prose is from the OCR, checked against the image.
  - Every formula is read from 270–300 dpi zooms. Four spots were checked at 600 dpi: the ≡ in
    *88·361 (PDF 589), and the arrows in *88·13 (589), *88·21 (590) and *88·33 (591).
  - The layout follows `star-85.ptx`, the house style of *80–*85:
    - the summary is a titled `paragraphs`;
    - each definition or proposition is a `paragraphs` titled with its printed star number, id
      `star-88-prop-88-NNN`;
    - demonstrations are `<em>Dem.</em>` and an `md` with one `mrow` per printed line;
    - labels (1), (2), … are hand tags;
    - square-bracket references inside demonstrations are `\text{…}`.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.

Displays, counted page by page against the scan (one `md` for each display, one `mrow` for
each printed line):

| PDF | displays | contents |
|---|---|---|
| 588 | 4 | the seven-line list, and three Df |
| 589 | 13 | six restatements, *88·01–·03, ·1, ·11 with Dem, ·12 with Dem, ·13 |
| 590 | 14 | *88·14–·26 with their Dems; *88·26's Dem runs on to 591 |
| 591 | 9 | *88·3, ·31, ·32, ·33, ·34 with their Dems |
| 592 | 14 | *88·35 to ·39; *88·39's Dem runs on to 593 |
| 593 | 10 | *88·4 to ·431 |
| 594 | 14 | *88·44 to ·53 |

## References

- **Inside *88:** xrefs. These are *88·1—·15, *88·2—·26, *88·3—·39 (two xrefs each, joined by
  an `mdash`), *88·48, *88·46, and the six restated propositions.
- **Into later volumes:** printed text and an `XREF` comment. These are *258, *114·26 and
  *258·37 (PDF 588), and *114 (PDF 589).
- **References in brackets inside demonstrations** (*80·6, *85·63, …) are text, as in *85.

## Judgments for the reviewer

1. **↧ versus ↓ (PDF 589, 590, 591, 592).** Every arrow in P↧“ꓷ‘P, P↧x and ε↧“Cl ex‘α is
   `\downfrombar`, the arrow with a bar across its top (*85·5). The bar was seen at 600 dpi in
   *88·13, *88·21 and *88·33, and at 274 dpi in *88·35.
2. **≡ in *88·361 (PDF 589 and 592).** The page prints "κ ⊂ ꓷ‘R . ≡_{R,κ} . ∃! R_Δ‘κ" in the
   summary and in the body alike, against ⊃_{R,κ} in *88·36. It is kept as printed; it was
   confirmed at 600 dpi.
3. **ν in *88·26 (PDF 590, 591).** "(∃ν) : … ν ∩ α ε 1 : ν ⊂ s‘κ" is read as Greek ν. It is the
   variable in the place of μ, and its shape matches the book's ν: pointed at the foot, with no
   serif. The roman v of disjunction is set upright and heavier.
4. **κ↿C̆l (PDF 593, *88·4, *88·411).** The barb is at the top, on the left: `\upharpoonleft`,
   as in α↿R (*35·01). The breve is over "Cl": `\breve{\mathrm{Cl}}`. "Cl↾κ" has the barb on the
   right: `\upharpoonright`.
5. **Dotted signs (PDF 592, 593).** All were read on zooms:
   - R ⊂̇ ε (*88·39, *88·4 (3)) is `\mathrel{\dot\subset}`;
   - R ∩̇ ε (*88·39 (3)) is `\mathbin{\dot\cap}`;
   - Λ̇ in "Λ̇ ε ε_Δ‘Λ" (prose after *88·42) is `\dot\Lambda`;
   - ṡ in *88·43 is `\dot{s}`.
6. **Faint marks, kept at their sensible reading with a comment:**
   - *88·32 as restated in the summary (PDF 589): a speck above "excl". It is not a sign, and the
     body's *88·32 has none.
   - *88·21 (PDF 590): a dot touching the left of ε after "ꓷ‘P". It is read as a speck.
7. **"inter se" (PDF 588)** is italic on the page. It is `<foreign xml:lang="la">`, which sets
   italic, as *85 did with "loc. cit.".
8. **Df. / Df.** The summary's three definitions print "Df." with a full stop. *88·01–·03 print
   "Df" without one. Both are kept as printed.

## What looks wrong in the original (kept as printed)

Nothing found that changes the mathematics.

*88·35's demonstration names its relation P in lines (1)–(3), against R in the statement. That
is the book's way, not a misprint.

## Renumbered divisions

None.

## Conventions to add

- Negated membership "∼ε" is `\mathrel{{\sim}{\in}}`, as in the List of Definitions' header
  comment. Already in use; it could be listed in conventions.md.
- Dotted Λ̇ in running prose is `\dot\Lambda` (as conventions.md's list of dotted signs implies).
