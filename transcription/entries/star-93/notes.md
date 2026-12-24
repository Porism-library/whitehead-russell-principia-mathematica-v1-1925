# Notes: *93. Inductive Analysis of the Field of a Relation

Printed pages 579-587, PDF 631-639. The entry runs from its heading at the top of PDF 631 to
*93·56 at the foot of PDF 639. *94 begins on PDF 640. No page is shared with a neighbour.

## What was done

- Pass 1: read the skill's SKILL.md, scans.md and pitfalls.md, plus conventions.md, the
  reviewers' files for *91 and *92, and the markup of *84, *90, *91 and *92 (for house style
  and notation). Read the OCR (useless for the formulae) and every page image; wrote manifest.md.
- Pass 2: every formula read from zooms at 270-300 dpi (three or four per page), and at
  600-1200 dpi for one dot group in *93·27. House style of *91/*92: each definition or
  proposition is a titled `paragraphs` (`star-93-prop-93-NNN`, its title the printed number);
  the summary is a titled `paragraphs` (`star-93-summary`); propositions restated in the
  summary are `xref`s to the propositions; demonstration labels are hand `\tag{n}`; bracketed
  references are `\text{[...]}` when printed on the statement's line, and prose with `xref`s
  when printed on a line of their own (*93·102, ·2, ·21, ·32, ·33, ·41).
- Pass 3: `./scan validate`: clean, and every reference has its target.

Counts: 61 numbered items (4 definitions, 57 propositions), 23 with a demonstration. Displays
in the summary: 7 on PDF 631, 6 on PDF 632 (two of them the restated *93·25 and ·261), 3 on
PDF 633 (restated *93·32, ·36, ·381). These match the page.

## Judgments for a reviewer

- *93·27, line "[*93·21] ≡ : T ε Potid‘P . ⊃_T : x ∼ε Ɑ‘T − Ɑ‘(T|P) :" (PDF 636): the dot group
  after ⊃_T is read as ":". At 1200 dpi the lower dot is clear and the upper one faint but
  placed directly above it. A single dot is the other possible reading. It changes only how
  the dots group the formula; a comment in the source marks it.
- Specks read as no sign (they do not change the meaning): "y.ε" in (3) of *93·104 (PDF 633),
  and "x ε· C‘P" in *93·271 (PDF 636).
- Arrows: the arrow over "min" stands over the word only (`\overrightarrow{\mathrm{min}}_P`),
  as printed. Over P_* and P_ts the arrow is written over the letter only
  (`\overrightarrow{P}_*`, `\overleftarrow{P}_*`, `\overrightarrow{P}_{\mathrm{ts}}`), following
  *90/*91, although on the page it reaches part-way over the suffix.
- "B‘P" without an arrow (PDF 631, "that first term is B‘P", and *93·102) is the description
  function, as printed. With an arrow it is \overrightarrow{B}.
- The union in *93·23, *93·261, *93·274, *93·37, *93·382 is the plain ∪ (classes); the dotted ∩̇
  appears only in *93·55 and ·56, together with the dotted ∃̇!.
- `(| S)“`, `(T |)“` and `| P“` are written as `| S\text{“}`, `T |\text{“}` and `| P\text{“}`, with no
  brackets, as printed (*93·26, *93·5, *93·412, ·42, ·431).
- "*93·431" (PDF 639): the line "[*53·14] ⊃ ⊢ . p‘Ɑ“Pot‘P = ..." keeps the "⊢" as printed
  after the implication sign.
- The bracket ranges in the summary ("*93·2—·275", "*93·3—·41", "*93·274·275") are written as
  two `xref`s, one for each printed number. Numbers in brackets on their own line point to
  propositions in other entries where these exist: *53·4, *37·67, *91·27, *91·28, *91·281,
  *84·13, *24·63 (all resolve).
- Alignment of the demonstrations ("[*37·25]   = ...") is approximated with `\qquad` spacing,
  as in *91/*92.

## Looks wrong in the original (kept as printed)

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None. Every glyph was covered by conventions.md and the practice of *84, *90, *91 and *92.
