# Notes: star-3 (*3. The Logical Product of Two Propositions)

PDF pages 161-166, printed pages 109-114. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the OCR of PDF 161-166 and every page image; manifest in `manifest.md`.
  The entry fills its six pages exactly: the heading is at the top of PDF 161 and *4 begins
  on PDF 167.
- Pass 2: `source/entries/star-3.ptx`, in the pattern of the reviewed star-2 and star-10: a
  titled `paragraphs` "Summary of *3" (PDF 161 to the rule on PDF 163); then each proposition
  of the body a `p` with `xml:id="star-3-prop-3-NNN"` holding a display that begins with the
  printed number; each proof a `p` with italic "Dem." and an `md` of several lines (hint
  column and assertion column, `\amp ... \amp\amp`), proof-line labels `\tag{n}`. Every
  formula, dot group, and substitution bracket was read on 270-300 dpi zooms; prose from the
  OCR checked against the page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- No macros added; no figures.

## Counts

- 28 propositions and definitions in the body (*3·01 to *3·48), each with an `xml:id`;
  11 restatements in the Summary (no `xml:id`).
- 1 footnote (PDF 165).
- Displays per page (a proof block counts as one): PDF 161: 5 (*3·01, *3·02, three
  displays in the argument); 162: 12 ((1), (2), "what we wish to prove", the long "⊢::"
  display, 8 restatements); 163: 16; 164: 13; 165: 11 (the proof of *3·47 runs onto 166);
  166: 3 (the rest of that proof, *3·48, its proof). The file has the same.

## Judgments a reviewer should check

1. ***3·03 is stated in words** (PDF 163): written as a `paragraphs` titled "*3·03" (as
   star-1 does for *1·7, *1·71, *1·72), followed by its "Dem." as a `p`.
2. **"and" between displays (1) and (2)** (PDF 162): printed at the left margin on the line
   of (2); transcribed as prose between two displays.
3. **"(as everywhere in Section A)"** (PDF 162): linked to the entry `part-1-section-a`,
   the only entry for Section A (the section itself spans *1-*5).
4. **"*1·7·71"** (PDF 162) and **"*1·7·72"** (PDF 163, inside a proof): as printed; the
   prose one is unlinked text with an XREF comment naming *1·7 and *1·71 in star-1.
5. **"*3·26·27"** (PDF 164): linked as `*3·26`·`27` (two links), as star-2 does.
6. **Footnote mark** (PDF 165): printed inside the quotation before the full stop
   ("theorema*."); the `fn` follows the closing `q`, with a comment (as star-1).
7. **"Vol. vii."** in the footnote (PDF 165, zoomed at 600 dpi) is in small capitals;
   transcribed "Vol. VII." (small capitals as ordinary capitals), with a comment.
8. **Specks**: one to the right of line (1) of *3·26's proof (PDF 164) and one at the left of
   line 3 of *3·44's proof (PDF 165); neither is a sign. Left out, with comments.
9. **Hint alignment**: a hint printed at the right of a statement is set after `\qquad`;
   continuation lines of a proof are indented with `\qquad`, as in star-2.

## What looks wrong in the original (kept as printed)

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

None beyond those star-2's notes already propose (`{\sim}` for negation; substitution
brackets as `\left[\text{Name}\,\frac{new}{old}\right]`; the proof layout).
