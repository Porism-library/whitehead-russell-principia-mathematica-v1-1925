# Manifest: Introduction to the Second Edition (PDF 19–52, printed xiii–xlvi)

## 1. Front matter

- Heading (PDF 19): "INTRODUCTION TO THE SECOND EDITION", with a footnote mark `*` (thanks
  to F. P. Ramsey). No byline (the entry is the authors' own; `job.yml` lists no authors).
- Root element: `preface`, `xml:id="introduction-second-edition"`.

## 2. Divisions

A `preface` allows no `section`, so every printed division is a titled `paragraphs`, keeping
the printed numeral in its title. PreTeXt numbers none of them, so nothing is renumbered.

| printed | PDF | xml:id |
|---|---|---|
| (opening, untitled) | 19–21 | — |
| I. Atomic and Molecular Propositions | 21–25 | introduction-second-edition-i |
| II. Elementary Functions of Individuals | 25 | introduction-second-edition-ii |
| II. 1. Definition of "individual" | 25–26 | introduction-second-edition-ii-1 |
| II. 2. Definition of an elementary function of an individual | 26 | introduction-second-edition-ii-2 |
| II. 3. "Always true" and "sometimes true" | 26–29 | introduction-second-edition-ii-3 |
| II. 4. Methods of proving general propositions | 29–30 | introduction-second-edition-ii-4 |
| III. General Propositions of Limited Scope | 30–34 | introduction-second-edition-iii |
| IV. Functions as Variables | 34–39 | introduction-second-edition-iv |
| V. Functions Other Than Matrices | 39–45 | introduction-second-edition-v |
| VI. Classes | 45–49 | introduction-second-edition-vi |
| VII. Mathematical Induction | 49–52 | introduction-second-edition-vii |
| list of works (end of VII) | 51–52 | introduction-second-edition-references (the `p`) |

## 3. Numbered items

No theorem-like blocks (a preface allows none). Hand-labelled displays (`\tag`):

| label | PDF | xml:id | cited |
|---|---|---|---|
| (1), (2) in a proof | 43 | — (rows of one display) | only inside the same display |
| (A) | 43 | introduction-second-edition-eq-a | PDF 44 "(A) is always true" |
| (B) | 44 | introduction-second-edition-eq-b | not cited |
| (A) | 46 | introduction-second-edition-vi-eq-a | PDF 46 "the implication (A)" |
| (1) | 46 | introduction-second-edition-vi-eq-1 | PDF 46 "from (1) to (2)" |
| (2) | 46 | introduction-second-edition-vi-eq-2 | PDF 46 |
| (A) | 49 | introduction-second-edition-vii-eq-a | PDF 49, 50 |
| (B) | 49 | introduction-second-edition-vii-eq-b | PDF 50 |
| (C) | 50 | introduction-second-edition-vii-eq-c | not cited |

The unheaded "important proposition" (PDF 44) is a `p` with
`xml:id="introduction-second-edition-important-proposition"`, cited as "the end of the last
section" (PDF 45) and "the end of the previous section" (PDF 46).

## 4. Numbering

None of PreTeXt's own. The labels are written by hand as printed.

## 5. Macros and notation

No new macros. The book's conventions are used: `\mathpunct{.}`, `:`, `:.`, `::` for dots;
`\in`, `\exists`, `\supset`, `\vee`, `\breve`, `\overleftarrow`, `\convdom`, `\text{‘}`,
`\text{“}`. New choices, listed in notes under "Conventions to add": `\phi ! x`,
`\mathrel{{\sim}\in}`, `\neq` for the old crossed equals sign, `P_{\in}`, `\dot{p}`, upright
`\mathrm{A}`, `\mathrm{Cl}`, `\mathrm{sm}`, `\mathrm{Rl}`, `\mathrm{Potid}`, `\mathrm{NC\,induct}`,
`\mathrm{Bord}`, `\mathrm{Cl\,ex}`, `\mathrm{min}_P`.

## 6. Bibliography

The list of works at the end (PDF 51–52) is an unmarked `ul` inside a `p` (a preface allows
no `references`). No DOIs (no network, and the list is not a `biblio`).

## 7. Figures and tables

None.

## 8. Render risks

`\overleftarrow{R_*}`, `\breve{R}`, `\convdom` (book macro), `\mathrel{{\sim}\in}`.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept)

- PDF 32: `{(x) . φx)} | q`: one closing parenthesis too many.
- PDF 40: "any logical proposition which φ!x is a part" ("of" missing).
- PDF 52: "Schönwinkel" (the author is usually spelled Schönfinkel).

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (historical text).
