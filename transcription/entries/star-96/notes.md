# Notes: *96. On the Posterity of a Term (star-96)

PDF 659–674, printed 607–622. File: `source/entries/star-96.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, and the
  finished *90–*95 for the book's house style, which I followed: each definition or
  proposition is a titled `paragraphs` with the printed star number as title and id
  `star-96-prop-96-NNN`; `<em>Dem.</em>` then one `md` with an `mrow` per printed line;
  demonstration labels (1), (2), … as `\tag`; citations in square brackets as `\text{[...]}`.
- Pass 1: manifest in `manifest.md`.
- Pass 2: prose from the OCR text checked against zooms of every paragraph; every formula
  read from zooms (about 45 zooms, at 260–300 dpi). Page comments at each printed page.
- One figure (PDF 660) cropped as `assets/star-96-figure-1` (.pdf, .svg), with a description;
  not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Type that did not print, supplied (reviewer please check)

Each has an XML comment at the place.

- PDF 665, *96·22, statement: "(R⃖  x)↿R" — the asterisk and inverted comma did not print
  (a blank between R and x). Supplied as `\overleftarrow{R}_*\text{‘}x`, the form in the
  Dem.'s last line; kept with an `UNREADABLE` comment.
- PDF 671, *96·472, statement: the first "∃ J_R‘x" lacks its "!" (a gap). Supplied "∃ !",
  as in *96·473 and the summary.
- PDF 672, *96·474, Dem. line (2): "E! max_R‘J ‘x" — subscript R of J missing. Supplied.
- PDF 673, *96·492, statement line 2: "~(xR o x)" — the "p" of "po" missing. Supplied.
- PDF 674, *96·52, Dem. line (1): "R̆ o“α" — the "p" of "po" missing. Supplied.

## Faint or broken marks kept at their sensible reading

- PDF 667, *96·401, Dem. line (1): a speck over the final w ("ẇ"); read as w.
- PDF 671, *96·462: "Cls" prints like "Cis" (short or broken l); read as Cls.
- PDF 670, *96·46, Dem. line (3): a speck beside the breve of R̆‘y′; ignored.

## Looks wrong in the original (kept as printed)

- PDF 669, *96·44: the last term prints "z ε I^R‘x", with the R raised as a superscript,
  where everywhere else it is I_R. Kept as printed (`I^R`), with a comment.

## Judgments for the reviewer

- PDF 661 (summary) and *96·462, *96·47 (PDF 671): "z = {(I_R‘x)↿R}‘R̆‘max_R‘J_R‘x". The
  breve stands over the R after the brace in every place, not over the brace. Transcribed so.
- PDF 662, *96·112 (4), (5) and PDF 664, *96·21 (1): the union between relations is dotted
  (∪̇, checked on zooms); PDF 668, *96·41: "ι‘R ∪ |R“Pot‘R" is undotted (classes), checked.
- PDF 663, *96·142: breve over R_po checked on a zoom (R̆_po“α). PDF 667, *96·351/·352:
  "R_po“J_R‘x", "R_*“J_R‘x" print no breve.
- PDF 664, *96·16: the sign between R and R⃖_*‘x is the field-limiting bracket of *36,
  written with the book macro `\fieldlim`; ↾ (`\upharpoonright`) elsewhere (*96·2, ·21, ·121, ·122).
- PDF 660: "a and z are any two terms" and "R⃖_*‘a ∩ R⃗_*‘z": italic a (hooked top), not α.
  "α↿R_po and α↿R_*" a few lines below is α.
- PDF 660: "*96·24" in the summary looks slightly heavier than the other numbers; set plain.
- Line breaks in long demonstration lines follow the page; the horizontal spacing
  (`\qquad`) only approximates the printed alignment.
- The text paragraph introducing *96·3–·32 (PDF 666) is set as two plain `p` in the chapter
  (a `paragraphs` needs a title). Other connecting sentences sit inside the preceding
  proposition's `paragraphs`, as in *95.
- The figure (PDF 660) is set beside the text in the original; it is placed after the
  paragraph it illustrates, with an empty caption (the original prints none).
- "*96·3·301·302·303" (PDF 666) and "*96·45·47" (PDF 667, 672) are written as adjacent
  xrefs, one per number, so each number leads to its proposition.

## References to other entries

`*97` (PDF 666) is an xref to `star-97`. References to *120, *121·43, *121·47, *122, *122·17,
*122·23, *122·52, *123 (Volume II) and *263 (Volume III) are printed text with
`<!-- XREF: ... -->` comments.

## Renumbered divisions

None.

## Conventions to add

None needed beyond the existing ones. Followed the neighbours' forms `\exists !` and `E!`,
`x \sim\in \alpha` for "x ~ε α", `\neq` for the old not-equal sign, and
`\overrightarrow{\mathrm{min}}\,(R_{\mathrm{po}})` for the min with an arrow (*96·52).

## Display count

Every proposition and every demonstration is a display; the summary has its 10 displays
(PDF 659: 7; PDF 660: 2; PDF 661: 1), PDF 666 one introducing display, PDF 671 two displays
after "We still have to prove", PDF 673 two displays of the propositions "merely stated".
