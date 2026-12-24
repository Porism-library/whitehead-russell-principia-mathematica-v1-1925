# Notes: *42. Miscellaneous Propositions (star-42)

PDF pages 372–375, printed pages 320–323.

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: `source/entries/star-42.ptx`, in the house style of star-40 and star-41: the
  summary as a titled `paragraphs` (`star-42-summary`), each proposition a titled
  `paragraphs` with the printed star number and id `star-42-prop-42-NNN`, demonstrations
  as aligned `md` with justification brackets in `\text{...}`, labels (1)–(3) as `\tag`.
  Every formula read from 300-dpi zooms (600 dpi for the dots of *42·12 and *42·22).
  The OCR's "*118" in the summary is "*113" on the page (PDF 372).
- Pass 3: `./scan validate` clean; every reference has its target.
- Display count checked page by page: PDF 372: 4; 373: 8; 374: 5 (plus the end of the
  *42·13 demonstration, which continues one `md` across the page turn, with the page
  comment between its `mrow`s); 375: 3.

## References

- Inside the entry, xrefs: *42·1, *42·12·2 (two xrefs), *42·22, all in the summary.
- *112, *113, *160, *162 (summary, PDF 372) are in Volume II: printed text with an
  `XREF` comment.
- Numbers inside demonstration brackets and "[Proof as in *42·3]" are plain text in the
  mathematics, as in star-40 and star-41.

## Judgments for the reviewer

- PDF 373, *42·12: read as ṡ‘ṡ“λ = ṡ‘s‘λ (inner s on the right undotted) and in the Dem.
  x(ṡ‘s‘λ)y in the last line; the right-hand inner s shows no dot at 600 dpi.
- PDF 373, *42·13: ṗ‘ṗ“λ = ṗ‘s‘λ, inner s on the right undotted; likewise x(ṗ‘s‘λ)y (PDF 374).
- PDF 374, *42·21 and *42·22: C‘‘‘ (three inverted commas) written `\text{‘‘‘}` as in star-41;
  dotted ṡ in C‘ṡ‘C‘P and C‘ṡ‘C‘ṡ‘C‘P, all other s undotted, read at 600 dpi.
- PDF 374: the arrowed F with exponent written `\overrightarrow{F^2}`, `\overrightarrow{F^3}`
  (arrow spans letter and exponent on the page), following star-37's `\overrightarrow{R^2}`.
- PDF 374, *42·22: the justification bracket stands on its own line at the right; set as a
  last `mrow`.
- PDF 374, *42·21 Dem.: a wide space between "*40·38 ." and "⊃"; rendered `\quad`.
- Faint marks read as noise: PDF 372, a speck between "ξ," and "η" in "namely ξ, η, ξ′, η′";
  PDF 373, a speck after "xPy ." in the second line of the *42·12 Dem. Comments in the file.
- PDF 374: "C“C‘P is the fields of the various series" is printed so; kept.

## Renumbered divisions

None.

## Conventions to add

- Arrow over a letter with exponent (F→², F→³): `\overrightarrow{F^2}`, the arrow over both.

## Unreadable / wrong in the original

Nothing unreadable; no misprint found.
