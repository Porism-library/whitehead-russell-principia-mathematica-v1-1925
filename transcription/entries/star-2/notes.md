# Notes: star-2 (*2. Immediate Consequences of the Primitive Propositions)

PDF pages 150-160, printed pages 98-108. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the OCR of PDF 150-160 and every page image; manifest in `manifest.md`.
  The OCR is useless for the formulas (and on PDF 153 it moved half the page into a
  "[set sideways ...]" line), so every formula, every dot group and every substitution
  bracket was read from 300-dpi zooms, and doubtful dot groups at 600 dpi.
- Pass 2: `source/entries/star-2.ptx`, following the pattern of the reviewed star-10:
  a titled `paragraphs` "Summary of *2" (PDF 150-151); then each proposition a `p` with
  `xml:id="star-2-prop-2-NNN"` holding a display that starts with the printed number
  (`\text{*2·05.}`); each proof a `p` with italic "Dem." and a several-line `md`, the
  hint column (`[*2·05]`, `[(1).(*1·01)]`, substitution brackets as
  `\left[\text{Sum}\,\frac{{\sim}p}{p}\right]`) and the assertion column aligned with
  `\amp ... \amp\amp`, proof-line labels as `\tag{n}`. Lines the original breaks are broken
  in the same place, the continuation indented by `\qquad`.
- Pass 3: `./scan validate` is clean, and every reference has its target. (One warning on the
  first run, a typographic apostrophe in "d’ un" in the Vailati footnote, now a plain `'`.)
- No macros added; no figures.

## Counts

- 68 propositions and definitions in the body (*2·01 to *2·86), each with an `xml:id`;
  10 restatements in the Summary (no `xml:id`).
- 3 footnotes (PDF 150, 152, 156).
- Displays per page: PDF 150: 0 (the two "Taut ~p/p" are inline in the sentence);
  151: 10; 152: 12; 153: 10; 154: 4 (2 statements, 2 proofs) + 1 (the quoted "[Syll]"
  display); 155: 1 (quoted "⊢.p₁.⊃ / [etc.] ⊢.p₂,") + 6; 156: 12 (incl. the 9-line schema);
  157: 2 schemas + 8; 158: 2 quoted + 8; 159: 22; 160: 17. Counted on the page images and
  matched against the file (a proof block counts as one display).

## Judgments a reviewer should check

1. **"Abs." quotation marks** (PDF 152): the page prints a single opening mark and a double
   closing one (‘Abs.”), at the start of a line. Written `<q>Abs.</q>` with a comment.
2. **Stray mark in *2·4's proof** (PDF 158, line 1, "p.∨'.p∨q"): a speck above the dot after the
   second ∨. Read as a single dot (matching the statement of *2·4), with a comment.
3. **Heavy colon in *2·15 line (7)** (PDF 154): "~q⊃~(~p) : ⊃ :." — the colon's dots are
   heavier than usual but there are two of them; read as ":".
4. **"Rather than"** (PDF 158): printed at the left margin on the line of the second quoted
   display; transcribed as prose between two displays.
5. **Hints on a second line** (*2·37, *2·38, *2·82, *2·83, PDF 157 and 160): written as a second
   `mrow`, pushed right with `\hspace{10em}`; the original sets them right-aligned under
   the statement.
6. **References.** In prose, references to propositions of *2 are `xref`s; to *1·01, *1·1,
   *1·11, *1·3 and *13·15 they are printed text with `<!-- XREF -->` (entry rule 4); to *1,
   *3, *4 as wholes, `xref`s to `star-1`, `star-3`, `star-4`. References inside displays
   (the bracketed hints) are plain text, as in star-10. "*2·37·38" in prose is linked as
   `*2·37`·`38` (two links), as star-10 links "*10·1·11·12"; inside the quotation "We use
   “*2·37·38” as an abbreviation" it is left unlinked, being a mention of the notation.
7. **Vailati footnote** (PDF 152): the article title is an `articletitle` (PreTeXt supplies the
   quotation marks; the page's comma inside the closing quote now follows it); the journal a
   `pubtitle`. "affine" is as printed.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- *2·13, proof line (1) (PDF 153): the antecedent is printed "~p.⊃.~{~(~p)}.⊃:" with dots
  round the ⊃ inside it, where the parallel line (2) prints "~p.⊃.~{~(~p)}" as an asserted
  proposition. Kept, with a comment.
- *2·18, proof line (1) (PDF 155): "[*2·05] ⊢.~p⊃p.⊃.~p⊃~(~p)" with one dot after ⊢, where
  the parallel line of *2·16 has "⊢:". Kept.
- *2·17, proof (PDF 155): "[*2·14] ⊢:~(~q)⊃q:⊃" with colons, where the parallel lines of
  *2·16 and *2·18 have "⊢.q⊃~(~q).⊃". Kept.
- Vailati footnote (PDF 152): "scienze affine" (the journal's name is usually "affini"). Kept.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Negation `~` written `{\sim}` (as star-10 does; star-1 writes bare `\sim`). The book
  might fix one.
- Substitution brackets: `\left[\text{Name}\,\frac{\text{new}}{\text{old}}\right]`, the
  substituted terms separated by `,\ ` above and spaced below with `\quad`/`\qquad` to stand
  roughly under them.
- Proof layout: `\amp hint \amp\amp assertion \tag{n}`; a line whose left part is an
  asserted premiss ("⊢.(1).(2).Syll.") puts that part in the hint column and
  "⊃⊢.Prop" in the assertion column (as star-10).
