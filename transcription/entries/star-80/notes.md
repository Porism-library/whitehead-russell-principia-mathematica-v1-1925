# Notes: *80. Elementary Properties of Selections (star-80)

Printed pages 483–495, PDF pages 535–547. Written to `source/entries/star-80.ptx`.

## What was done

- **Pass 1.** I read every page image beside the OCR and wrote `manifest.md`. The entry runs from
  the chapter heading (top of PDF 535) to the paragraph after *80·94 (foot of PDF 547). *81 begins on PDF 548.
- **Pass 2.**
  - Prose comes from the OCR, checked against zooms.
  - All mathematics was read from 270–600 dpi zooms (kept in `zoom/`), one block of propositions at a time.
  - The house style follows *55 and *74:
    - Summary restatements are plain paragraphs.
    - Each numbered proposition is a `paragraphs` titled with its star number, with `xml:id` `star-80-prop-80-NNN`.
    - Demonstrations are `md` with one `mrow` per printed line, and the labels (n) are `\tag{n}`.
    - In the demonstration lines, `\amp` sits before the first ⊃ / ≡ / = of the line's main column, so continuation lines (headed by a reference in brackets) line up as on the page. The indents made with `\qquad` are typographic only.
  - There is a page comment at the start of each printed page; two of them fall inside a display (PDF 540 and 546), where a demonstration crosses the page.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.

## Counts

- 76 numbered items: one definition (*80·01) and 75 propositions.
- 13 restatements in the Summary.
- Every numbered item has its statement display, and each printed demonstration is one display.

## References outside the entry

All are written as printed, with an `XREF` comment:

- Volume II: *172·162, *117·68, *111·3, *113, *172, *120·611.
- "the note to *83·15" (in star-83, not yet transcribed).

References inside the entry are `xref`s with `text="custom"`.

## Judgments for the reviewer

1. **P_Δ.** The subscript is a small solid triangle, written `P_\Delta` (likewise `Q_\Delta`, `\dot\Lambda_\Delta`, `(P \upharpoonright \kappa)_\Delta`). The conventions file has no rule for it. See below.
2. **Dotted signs.**
   - ∪̇ (a dot inside the cup) is printed between relations everywhere in this entry: R ∪̇ S, P ∪̇ Q, x′↓y, M↾κ ∪̇ M↾λ. I checked it at 600 dpi on PDF 535 and 541.
   - The cup between classes (κ ∪ λ, ι‘y ∪ ι‘z) is plain, and so is the cup in ι‘(M‘y)↓y ∪ ι‘(M‘z)↓z (*80·91, PDF 547).
   - ∩̇ appears in M ∩̇ P (PDF 541, 544, 545), ∸ (`\mathbin{\dot{-}}`) in R ∸ x↓y and M ∸ R, and ṡ in ṡ‘P_Δ‘κ (PDF 539, 546, 547).
3. **Reversed D with a dot** in "(where y ε Ɑ‘P)", in the Summary (PDF 535). The dot above the sign is most likely a speck, since no dotted converse domain is defined. It is read as `\convdom`, with a comment.
4. **Limited domain in *80·83–·84** (PDF 546–547). The sign in (−ι‘Λ)↿P_Δ has its barb at the top, pointing left, so it is `\upharpoonleft` (conventions: α↿R).
5. **"vPz·." in *80·92** (PDF 547). A small raised dot stands before the full point. Read as a single dot, with a comment.
6. **Specks, not transcribed, each with a comment.** None changes the meaning:
   - a stroke before label (1) in *80·36 (PDF 539);
   - a speck over κ in *80·74 (PDF 545);
   - a speck over "=" in line (2) of *80·76 (PDF 545);
   - a coloured mark under R in *80·771 (PDF 546);
   - a coloured mark between "proof" and "that" after *80·94 (PDF 547).
7. **Breve over P_Δ** in *80·84 (PDF 547) is written `\breve{P}_\Delta`.

## Looks wrong in the original (kept as printed)

- **Demonstration of *80·53** (PDF 541). Its first two lines begin "*80·52 ." and "*80·29 ." with no "⊢ ." before them. The other demonstrations print "⊢ .".
- **Not misprints, though they look odd:**
  - the hypothesis of *80·71 (PDF 544) has no κ ⊂ Ɑ‘P, λ ⊂ Ɑ‘Q;
  - *35·64 is cited twice in the demonstration of *80·36 (PDF 539).

## Conventions to add

- **Selections:** `P_\Delta`. The subscript triangle of *80·01 is a capital Delta.
- **Dotted s (sum of a class of relations, *41):** `\dot{s}`.
- **Dotted minus (relative difference, *25):** `\mathbin{\dot{-}}`. The convention already lists `\dot{-}`; this entry wraps it in `\mathbin`.
- **Not-member:** `\sim \in`.
- **E!!** (*37): `E!!\,`, as in *74.

## Renumbered divisions

None.
