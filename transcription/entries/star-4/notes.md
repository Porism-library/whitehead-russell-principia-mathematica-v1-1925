# Notes: star-4 (*4. Equivalence and Formal Rules)

PDF pages 167-174, printed pages 115-122. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the OCR of PDF 167-174 and every page image; manifest in `manifest.md`.
  The entry fills its eight pages: the heading is at the top of PDF 167 and *5 begins on
  PDF 175.
- Pass 2: `source/entries/star-4.ptx`, in the pattern of star-3: a titled `paragraphs`
  "Summary of *4" (PDF 167 to the rule on PDF 168), then each proposition or definition of
  the body a `p` with `xml:id="star-4-prop-4-NNN"` holding a display that begins with the
  printed number; each proof a `p` with italic "Dem." and a multi-line `md` (hint column
  `\amp ... \amp\amp` assertion column), proof-line labels `\tag{n}`. Every formula, dot
  group and hint was read on 280-300 dpi zooms (600 dpi for the doubtful marks below); prose
  from the OCR checked against the page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- No macros added; no figures; no footnotes.

## Counts

- 61 propositions and definitions in the body (*4·01 to *4·87), each with an `xml:id`;
  17 restatements in the Summary (no `xml:id`); 13 proofs.
- Displays per page (a proof counts as one): PDF 167: 2; 168: 16; 169: 15; 170: 15
  (including the three displays of the Note after *4·3); 171: 9; 172: 20; 173: 10; 174: 8.
  The file has the same.

## Judgments a reviewer should check

1. **References to *1** (PDF 167 "enumerated in *1", PDF 168 "primitive ideas of *1"):
   `xref` to the entry `star-1` (a whole number).
2. **References in prose** to propositions: *4·2, *4·21, *4·22, *4·24·25, *4·43, *4·78·79,
   *4·78, *4·82·83, *4·87 link inside the entry; *2·31 (PDF 170) to `star-2-prop-2-31`,
   *1·01 (PDF 172) to `star-1-prop-1-01`. "*4·24·25" and the like are two links, as star-3 does.
   Hints in square brackets inside displays are text, as in star-2 and star-3.
3. **"For"** before the last display of the Note to *4·3 (PDF 170) is printed at the left
   margin on the line of the display; transcribed as prose before the display.
4. **Damaged assertion sign** (PDF 171, proof of *4·44, line (1)): its bar sits high, so it
   looks like "+"; read as ⊢, with a comment.
5. **Raised dot after *4·65's formula** (PDF 172, zoomed at 600 dpi): a small dot, clearly
   printed, between "~p . ~q" and the hint. Kept as `{\cdot}` with a comment. It does not
   change the mathematics; a reviewer may prefer to drop it as a stray mark.
6. **"≡ ." in the proof of *4·78**, line 2 (PDF 173, zoomed at 600 dpi): one dot where the
   other lines have a colon. Kept as printed.
7. **Specks**: one below "41" in the hint of *4·76 (PDF 173): not a sign, left out with a comment.
8. ***4·87's hint** (PDF 174) is printed on a line of its own: a second `mrow`.
9. **"pre-requisite"** (PDF 167) is hyphenated at a line end and the entry does not print the
   word elsewhere; written "prerequisite", with a comment. ("truth-value", printed with a
   hyphen mid-line, keeps it; "propo-sitional", "virtu-ally", "im-portation" and "pro-position"
   are joined.)
10. **"p = English people"** (PDF 173): written in math with the words as `\text{}`.
11. **Spacing**: hints after a statement are set after `\qquad`; continuation lines of a
    proof are indented with `\qquad`; the column of assertion signs on PDF 172 (*4·5 to
    *4·67), set apart from centred formulae, is typography and not kept.

## What looks wrong in the original (kept as printed)

- PDF 173, proof of *4·78, line 2: "≡ ." for the expected "≡ :" (item 6).
- PDF 172, *4·65: the stray raised dot (item 5).

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None beyond those star-2 and star-3 propose (`{\sim}` for negation; substitution brackets
as `\left[\text{Name}\,\frac{new}{old}\right]`; the proof layout).
