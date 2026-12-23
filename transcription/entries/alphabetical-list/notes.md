# Notes: Alphabetical List of Propositions Referred to by Names (printed p. xii, PDF 18)

## What was done
- Pass 1: read PDF 18 (the entry's only page) from the page image; the OCR text was of no
  use for the formulas. Manifest written.
- Pass 2: transcribed the heading and the three-column list (header row and 27 rows) into
  `source/entries/alphabetical-list.ptx`. Every formula was read from 300-dpi zooms (four
  bands of the table), and two places at 600 dpi (*3·34, *4·11). Dot groups were counted on
  the zooms.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Judgments to check
1. **Table markup** (PDF 18). The list is a bare `tabular` with a header row. It is not a
   `table`, because the original prints no caption or number. The third column has no
   heading in the original, so its header cell is empty. The formulas are `<m>` in cells.
   This is not a breach of the display rule: they are table entries, not displays in prose.
   The `tabular` has no `xml:id`, because the schema does not allow one on a bare `tabular`.
2. **Ditto marks** (PDF 18, under Simp, Syll, Transp). The page prints a ditto mark (two
   raised commas) where the name repeats. I wrote it as `<rq/>` (a closing double
   quotation mark), which is the nearest PreTeXt element. A reviewer may prefer U+3003 〃
   or the name written out.
3. **Star numbers** (PDF 18). Written as plain text: ASCII `*`, the middle dot `·` (U+00B7)
   and the final full stop as printed (`*2·01.`). The bold type of the Number column is not
   kept. These numbers refer to propositions in other entries (star-1 to star-4), which are
   not yet transcribed. So each one is the printed text followed by an
   `<!-- XREF: *N in star-K -->` comment. They are not `xref` elements yet.
4. **Negation** written `{\sim}p` so that ∼ sits close to its letter, as printed.
5. **Small marks, read sensibly.** *3·34 has a faint speck above the dot before the second
   ⊃; it is a single dot, like *3·33. *4·11 has a speck beside ⊢, which is followed by a
   colon. Each place has a comment in the file. Neither changes the meaning.

## Looks wrong in the original
Nothing.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- The ditto mark in tables is `<rq/>` (see judgment 2).
- Star numbers cited in running text or tables, outside the entry that defines them, are
  written `*2·01` with ASCII asterisk and U+00B7 middle dot (see judgment 3).
- `\sim` for the negation sign, written `{\sim}` before its argument.
- `\vdash` for the assertion sign ⊢.
