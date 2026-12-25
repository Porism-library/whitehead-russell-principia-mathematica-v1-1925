# Notes: part-2-section-b

## What was done
- Transcribed the whole entry, from the heading "SECTION B" on PDF 438 to the end of PDF 439. The next page, PDF 440, opens *60, which another job transcribes.
- The prose comes from the OCR, checked line by line against the page images. All the mathematics was read from zooms.
- The summary is one `paragraphs` titled "Summary of Section B", the form star-11 and other entries use for their summaries.
- Page comments: page 386 (PDF 438), whose folio is not printed, and page 387 (PDF 439).
- References: *62, *63, *64, *65 and *80 are each an `xref` with `text="custom"` to that chapter's id.
- Displays: 3 on PDF 438 and 3 on PDF 439. The file has 6 `md`.
- Left out: the running head and folio on PDF 439, and the signature mark "25—2" at the foot of PDF 439.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
- **PDF 439, line 18 ("We use 't‘x' for the type of x"):** the letter after "for the type of" is faint and worn, and looks like an italic *a*. At 1200 dpi it has the ball at the lower left and the curled foot of the italic *x* in "t‘x" on the same line; only its upper right stroke is missing. It is also not the α printed elsewhere on the page, which is heavier and closed. I read it as *x* and left a comment in the source. A reviewer should check this, because the reading changes the sense.
- ε as a relation standing alone (PDF 439, "ε = x̂α̂(x ε α) Df." and "ε, unlike '=', is a letter"): written `\in` as the conventions require, so the output shows ∈, even though the text calls the sign "a letter".
- "R ⋐ P" and "R ⋐ ε" (PDF 438, 439): the horseshoe has a dot inside, written `\mathrel{\dot\subset}`. "β ⊂ α" in the Cl formula has no dot (checked on a zoom).
- `\mathrm{Rl}` for "Rl", set in roman type like Cl.
- The complement "−α" in "α ∪ −α" and "ι‘x ∪ −ι‘x" is written as a plain minus.
- The closing quotation marks follow the page's placement of punctuation inside the quotes ("Cl‘α.", "Cl,", "x = y.", "=,", "ε.").

## Looks wrong in the original
- Nothing. The worn *x* above is damage to the print, not a misprint.

## Renumbered divisions
- None.

## Conventions to add
- ε standing alone as the relation of membership (*62) is still written `\in`. The conventions already say "one fixed macro everywhere"; this records that the rule holds here too.
