# Notes: *61. The Sub-Relations of a Given Relation

Printed pages 393–394, PDF 445–446.

## What was done

- Pass 1: read both pages and the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/star-61.ptx`. The summary paragraph from the OCR text checked
  against a zoom; every formula read from 300-dpi zooms (600 dpi for *61·33). The markup
  follows *60 (the neighbouring entry): summary as a titled `paragraphs`, then each
  definition and proposition as a titled `paragraphs` with the printed star number as
  title and `xml:id` `star-61-prop-61-NNN`, PreTeXt numbering none. The page prints no proofs.
- Pass 3: `./scan validate` clean; every reference has its target.

## Counts

52 numbered items (4 definitions, 48 propositions), one display each: 31 on PDF 445
(*61·01 to *61·371), 21 on PDF 446 (*61·372 to *61·7); the file has 31 + 21 displays.
One prose paragraph after *61·6 (PDF 446), kept inside the *61·6 block, as *60 does with
remarks following a proposition.

## References

- "*60" (twice, PDF 445): `xref` to the chapter `star-60`.
- "*60·371" (PDF 445) and "*60·61" (PDF 446): printed text with `<!-- XREF -->` comments
  naming `star-60-prop-60-371` and `star-60-prop-60-61`.
- "*61·371·372·373" (PDF 445): three `xref`s, link texts "*61·371", "·372", "·373".

## Judgments for the reviewer

- Dotted versus undotted signs, each read on a zoom:
  - *61·31, ·36, ·361: the ∃! before "Rl‘P" / "Rl ex‘P" undotted (class); before P dotted.
  - *61·33 (PDF 445): right side "Λ ∩ Rel" with undotted Λ and ∩ (600 dpi), left side Λ̇.
  - *61·372, ·373 (PDF 446): ⊂ and ∪ undotted (classes); *61·52: ⊂ undotted after λ, the
    dotted ⊂ before Q.
  - *61·39, ·391, ·43, ·44, ·62: ∪̇ dotted between relations, ∪ undotted between ι‘ terms;
    *61·41: ∩̇ dotted.
  - *61·391: the 2 is dotted (2̇), seen on the zoom of the full line (PDF 446).
- *61·321 (PDF 445) prints "Rl‘P = ι‘P" on the right; kept as printed (it is correct as it
  stands, given P = Λ̇).
- Rl, Rl ex, Rel written `\mathrm{Rl}`, `\mathrm{Rl\ ex}`, `\mathrm{Rel}` after *60's
  `\mathrm{Cl}`, `\mathrm{Cl\ ex}`; "λ Rl P" uses `\mathrel{\mathrm{Rl}}` as *60 does for Cl.
- The arrow of *61·03, ·04 is `\uparrow`, as *35 writes the sign of *35·04.

## Looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Rl, Rl ex, Rel upright: `\mathrm{Rl}`, `\mathrm{Rl\ ex}`, `\mathrm{Rel}` (with `Rel^2`,
  `Rel^3` as printed), parallel to Cl, Cl ex of *60.
- The dotted s and p of *41/*61 (ṡ‘λ, ṗ‘λ): `\dot{s}`, `\dot{p}`.

## Macros

None added.
