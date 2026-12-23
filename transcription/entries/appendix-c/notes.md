# Notes: Appendix C, Truth-Functions and Others

Printed pages 659-666, PDF pages 711-718. File: `source/entries/appendix-c.ptx`.

## What was done

- Pass 1: read all eight page images against the OCR (`./scan pagetext 711 718`); wrote
  `manifest.md`. The entry begins at the top of PDF 711 ("APPENDIX C" / "TRUTH-FUNCTIONS
  AND OTHERS") and ends at the foot of PDF 718; nothing of the List of Definitions is on
  these pages. There's no byline, no footnote, no figure, no numbered item and no division.
- Pass 2: prose from the OCR, corrected against the images sentence by sentence; every
  display and every inline formula of any density read from zooms (270 dpi; the signs with
  dots at 600 dpi). Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Counts

- Displays (`md`): 19. By page: 659 (PDF 711) 3; 660 (712) 4; 661 (713) 5; 662 (714) 2;
  663 (715) 0; 664 (716) 0; 665 (717) 5; 666 (718) 0. These match the page counts.
- Cross-references: `introduction-second-edition` (the whole entry, "Introduction to the
  present edition", PDF 711); `appendix-a-8-11` (*8·11, PDF 713).
- One XREF comment: *13·01 (PDF 711), in `star-13`, which has no proposition ids yet.

## Judgments for the reviewer

- PDF 713: "we have" / "and we infer" are printed at the left margin with the two
  formulas in a column. Transcribed as prose followed by two separate displays.
- PDF 713 (the "A asserts" formula), 714 (`Q ⊂̇ P`), 717 (`α ⊂̇ X`, twice): the union and
  inclusion signs have a dot *inside* (600-dpi zoom). Following the conventions (relation
  signs with a dot): `\dot\cup` and `\mathrel{\dot\subset}`.
- PDF 713: the ↓ of series (x ↓ y, and on PDF 717 Socrates ↓ had ↓ ...) is `\downarrow`.
- PDF 712: `(m ⩽ n)` is printed with a slanted bar; written `\leq` (plain form). `(m < n)`
  is written `\lt`.
- PDF 712: the stroke is a plain `|`, as appendix-a writes it.
- PDF 713: the quoted display “⊢ . (∃p) . p | (q | r),” is a display with its quotation
  marks and comma in `\text{}` inside the math, because `q` cannot hold a display.
- PDF 718: italic labels (a), (b) in prose are written `(<em>a</em>)`, `(<em>b</em>)`.
- PDF 711, 714, 715: *i.e.* and *e.g.* are italic on the page and marked `<em>`.
- Words hyphenated at line ends were joined: conclusion, mathematical, propositions,
  complicated, standpoint, constituent, symbolizes, occurrence, predicate, containing.
  Compounds that the entry also prints hyphenated mid-line keep the hyphen:
  particular-resemblance, predicate-resemblance, dyadic-relation-fact,
  triadic-relation-fact, dyadic-relation-resemblance.
- Small capitals "IN" at the start (PDF 711): written "In".

## Faint marks (sensible reading kept, no question raised)

- PDF 711: a speck after "mathematics" ("mathematics*is" in the OCR) and in "is,about":
  ignored.
- PDF 712: a speck between "for" and "logic": "for logic". "classes" has a damaged s.
- PDF 715: a speck after "predicate-resemblance;": ignored.
- PDF 716: a speck in "R·(x, x, z)" and above "tetradic": ignored.

## Unreadable

Nothing.

## Looks wrong in the original

Nothing. Every apparent misprint in the OCR ("1s", "js", "propvsitions", "eaactly") is
the OCR's, and the page prints the correct word.

## Renumbered divisions

None.

## Conventions to add

- **Shriek of predicative functions** (φ ! x, f ! (φ ! ẑ)): not in the conventions file.
  Written `\phi\,!\,x` (thin spaces, as the page sets the ! apart from both letters).
  First used here (PDF 711, 713, 716, 717).
- **Series arrow** x ↓ y (*55's ordinal couple, here a series of noises): `\downarrow`.
- **Stroke** p | q: plain `|` (matches appendix-a), not `\mid`.
