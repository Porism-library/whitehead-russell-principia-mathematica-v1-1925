# Notes: *24 (star-24)

## What was done

- Pass 1: read the OCR text and the page image of each of PDF 268–279. The manifest is in `manifest.md`.
- Pass 2: wrote `source/entries/star-24.ptx` page by page. Prose comes from the OCR, checked against the page image. All the mathematics was read from 270–300 dpi zooms (600 dpi for *24·6); the zooms are in `zoom/`.
  The structure copies the finished *22 and *23:
  - a `paragraphs` "Summary of *24";
  - then one titled `paragraphs` per printed star number, with id `star-24-prop-24-NNN`;
  - each proof is an `md` after an italic *Dem.*;
  - a citation that serves as a proof stays as `\text{[...]}` inside the display.
- Display count: checked page by page against the scan. Every display on PDF 268–279 is an `md` in the file: 4, 12, 16, 15, 16, 15, 11, then *24·47–481, *24·482–492, 12, 16, and 2 on PDF 279.
- Pass 3: `./scan validate` is clean, and every reference has its target. HTML and PDF builds were not run, as the job asks.

## Title

The heading prints "THE NULL-CLASS", with a hyphen. Following "put the title as the scan prints it", the `title` is "The Universal Class, the Null-Class, and the Existence of Classes". The job and the survey write "Null Class". **Reviewer: check.**

## References

- References to this entry's own propositions in the prose are `xref`s with `text="custom"`.
  - Run-together citations such as "*24·102·103" or "*24·26·24" are split into adjacent `xref`s, one per number: "*24·102" and "·103".
  - Citations inside a proof's brackets stay plain text, as in *22.
- References into other entries of this volume have the printed text plus `<!-- XREF: star-N, *N·NN -->`. These are *14·02, *10·1, *10·24, *10·251, *9·1, *9·2, *22·351 and *54·6.
- References into Volumes II and III have the printed text plus `<!-- XREF: ..., in Volume II/III, not in this book -->`. These are *234·181, *117·632, *170·68, *83·74, *117·582, *257, *232·34, *83·63·65, *211·84, *93·273, *83·63, *88·45 and *205·83·832·84.

## Looks wrong in the original (kept as printed)

- PDF 278, *24·6: "⊢ :. α ⊂ β ⊃ : α ≠ β . ≡ . ∃!β − α". No dot is printed between β and ⊃, which I confirmed at 600 dpi. Kept without the dot.

## Faint or broken marks kept at their sensible reading (each has a comment in the source)

- PDF 268: a blot on "case" ("in that case").
- PDF 270, *24·102 Dem. line 2: a speck below the colon after "(x)". Read as ":".
- PDF 271, *24·15 Dem.: the dot after "(x)" is worn to a comma shape. Read as ".".
- PDF 272, *24·311 Dem.: a raised speck after "*10·11·271". Ignored.
- PDF 272, *24·312 Dem.: the point of "*22·34" has a speck below it. Read as "*22·34".
- PDF 273, *24·4: a speck above the Λ of the statement. Ignored; no comment.
- PDF 274, *24·43: the ≡ of the statement is blotted. Read as ≡.
- PDF 275, *24·47 Dem.: a breve-like mark over the second ∪ in "α ∪ β = γ". It is read as an undotted class ∪: the number deals only with classes, and the mark is not the dot of the relation signs.
- PDF 277, *24·493 Dem.: an ink mark under the last line. Ignored.
- PDF 277: the citation "(*83·63 and *88·45)" is printed so; "88" was checked on a zoom.

## Judgments for a reviewer

- "1 and of ∞" (PDF 268) and "the analogy of V to ∞" (PDF 271): the OCR read 0, but the page prints ∞. Written `\infty`.
- Substitution signs are written `\frac{\beta, \alpha}{\alpha, \beta}` etc. They occur in *24·4, *24·411, *24·481 and *24·482.
- *24·482 (PDF 276): its bracketed citation is set on a line of its own under the statement. It is written as the second `mrow` of the statement's display, using `\left[ ... \right]`.
- Statements printed on two lines (*24·48 on PDF 275, *24·491 on PDF 276) are two `mrow`s.
- *24·481's proof runs from PDF 275 onto PDF 276. The page comment for 224 (PDF 276) is inside its display, between the `mrow`s.
- The horizontal spacing inside proofs (`\qquad` runs) only roughly follows the page's alignment. It does not change the mathematics.
- Two unnumbered paragraphs of comment are plain `p` elements at chapter level:
  - "The following propositions, down to *24·495 inclusive, ..." (PDF 274);
  - "In the remainder of this number ..." (PDF 277).

## Conventions to add

- Existence of a class: `\exists ! \alpha`. Its negation: `\sim \exists ! \alpha`.
- Substitution signs after a citation: `\frac{new, new}{old, old}`.
- Universal class V: `\mathrm{V}`, as *22 has it.

## Renumbered divisions

None.
