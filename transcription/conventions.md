# Transcription conventions: Principia Mathematica, Volume I

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/whitehead-russell-principia-mathematica-v1-1925-glyphs.png`.

## Glyphs

- **printed numbers**: Keep the printed star numbers with the raised point (*120·4501) as printed, in place of PreTeXt numbering (maintainer's decision).
- **dot groups**: Groups of dots (. : :. :: and longer) are brackets as well as 'and'; keep the exact count of each group and do not normalise them (maintainer's warning, confirmed on PDF 152 and 228). Write: `\mathpunct{.}, :, :., ::`. (see PDF 152, 228)
- **a / α**: Italic a has a closed bowl with a hooked top stroke and a tail at the right foot; α is a rounder open loop whose right stroke crosses and ends in a flick, with no top hook. a is a constant individual, α a class variable. Write: `a, \alpha`. (see PDF 719)
- **ε (membership) / ∈**: Membership is printed as a small lunate Greek epsilon ε, lower than x-height letters; the book has no separate ∈ sign and uses ε only for membership (also as a subscript in R_ε, 37·02). Write it as one fixed macro everywhere. Write: `\in`. (see PDF 719, 720)
- **ι / ℩**: Upright small iota ι (51·01, unit class ι‘x) is a short stroke without a dot; the description sign is an inverted iota ℩, with its hook at the top, used only as (℩x)(φx). Write: `\iota, \text{℩}`. (see PDF 719, 720, 228)
- **I / ι / 1**: Three look-alikes printed one above another in the List of Definitions: italic capital I (50·01, the identity relation) is slanted with serifs at both ends; small iota ι (51·01, unit class, ι‘x) is a short slanted stroke of x-height with a curled foot and no dot; the numeral 1 (52·01, the cardinal number 1) is upright, full figure height, with a flag at the top and a flat serifed foot. Read each by slant, height and serifs; they mean different things ('ι‘x ε 1'). Write: `I, \iota, 1`. (see PDF 720)
- **| / ‖**: A single vertical bar between relations is the relative product R|S (34·01); a double bar is R‖S (43·01), a different sign. Count the strokes; never merge ‖ into |. Write: `R|S, R\Vert S`. (see PDF 720)
- **κ / k**: κ (classes of classes, p‘κ, s‘κ, R‘‘‘κ) is a small Greek kappa without ascender; an italic k with ascender was not seen in formulas. Write: `\kappa`. (see PDF 720)
- **v (disjunction) / ν**: Disjunction is a heavy upright roman v set between spaces (p v q); write it as \vee. A Greek ν was not located in this volume for comparison. Write: `\vee`. (see PDF 152, 719)
- **⊃ / ⊂**: ⊃ (implication, opening left) and ⊂ (inclusion of classes, opening right) are mirror horseshoes of the same weight; read by the side the opening faces. Write: `\supset, \subset`. (see PDF 719)
- **dotted ∩̇ ∪̇ ⊂̇ −̇ V̇ Λ̇ ∃̇! / undotted**: Signs for relations carry a dot over (∩̇, ∪̇, −̇, V̇, Λ̇, ∃̇) or inside (⊂ with a dot, 23·01) the class sign; the dot is small but always present and changes the meaning. Never drop it. Write: `\dot\cap, \dot\cup, \mathrel{\dot\subset}, \dot{-}, \dot{V}, \dot\Lambda, \dot\exists`. (see PDF 720)
- **∃ (reversed E)**: The existential sign is a roman E turned round (∃), smaller than a capital; with ! it is ∃!α. E! (upright E with !) is the different sign 'exists' for descriptions (14·02). Write: `\exists, E!`. (see PDF 228, 720)
- **‘ and “ (inverted commas)**: The single inverted comma in R‘y and the double in R“β are operators ('the R of y', 'the Rs of members of β'), not quotation marks; keep them as one fixed macro each, raised after the relation letter. Write: `R\text{‘}y, R\text{“}\beta`. (see PDF 720)
- **R̆ / R→ / R← (marks over relation letters)**: A breve over a capital is the converse (31·02 P̆); a right arrow over R (32·01) and a left arrow (32·02) are the referents and relata functions; the arrows extend the width of the letter. Never omit or swap them. Write: `\breve{P}, \overrightarrow{R}, \overleftarrow{R}`. (see PDF 720)
- **↿ / ↾ (limited domains)**: α↿R (35·01) has the barb on the left, pointing up, before R; R↾β (35·02) has it on the right, after R. They are half-arrows, not brackets. Write: `\upharpoonleft, \upharpoonright`. (see PDF 720)
- **field-limiting bracket (36·01 P⫡α)**: An upright stroke with a barb to the right at the top and another at the foot, between P and α (relation with limited field). Distinct from ↾ (barb at the top only) and ↿ (barb to the left). Use the book macro, already defined in main.ptx. Write: `P\fieldlim\alpha`. (see PDF 720, 348)
- **♀-shaped sign of *38**: *38 uses a sign shaped like the astronomical/female sign ♀ between or beside letters (x♀, ♀y, α♀y with a double inverted comma below in 38·03). It stands for any functional sign. Use the book macro, already defined in main.ptx; MathJax has no \female. Write: `x\fsign, \fsign y`. (see PDF 720, 348)
- **D / reversed D / C / F**: Domain D is an upright roman capital D; converse domain is the same letter reversed (Ɑ, bowl on the left); C (field) and F are italic capitals. Each is followed by an inverted comma: D‘R. For the reversed D use the book macro, already defined in main.ptx; MathJax has no \reflectbox. Write: `\mathrm{D}, \convdom, C, F`. (see PDF 720)
- **φ / ψ**: φ is an upright closed loop with a vertical stroke through it; ψ is a trident-like open fork with a long stem. Both function letters; x̂ (circumflex over a variable) forms abstracts. Write: `\phi, \psi, \hat{x}`. (see PDF 228, 719)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
