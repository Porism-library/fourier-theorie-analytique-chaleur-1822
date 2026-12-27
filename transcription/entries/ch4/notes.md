# Notes: ch4, Chapitre IV. Du mouvement linéaire et varié de la chaleur dans une armille (printed pp. 266-339, PDF 298-371)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, the survey, and the
  ch2 file, notes and review for the book's practice (articles as `subsection` with empty title and id
  `ch4-art-N`, section headings in `Original` comments with the italic subtitle as `title`, `<nbsp/>`
  before ":", `1<degree/>` for 1°, `\sin.`/`\cos.` with the abbreviation period, `\overline{...}` for the
  vinculum, hand labels with `\tag`).
- Pass 1: `manifest.md`.
- Pass 2: every page read from `./scan pagetext`, checked against the 150-dpi page image; every formula
  read from the page image and from 280-600-dpi zooms (`zoom/`, about 170 zooms). Page comments
  `<!-- page N (PDF M) -->` at each of the 74 printed pages.
- Pass 3: `./scan validate` clean; every reference has its target. Displays were matched to the page,
  page by page, as each page was written (each display on the page is one `md`; a system that the page
  sets as several blocks with blank lines between them is one `md` per block, except the systems
  labelled (μ), (m), (M), where the label covers all the blocks and one `md` holds them). No separate
  tool count was run. No HTML/PDF build (left to the worker and the reviewer).

## Structure

- `ch4` > `ch4-sec-1` (arts. 238-246, PDF 298-314) > `ch4-sec-2` (arts. 247-282, PDF 314-371).
- The survey is right on sections and article range. Section II begins in mid-page on PDF 314.
- The running heads on PDF 315, 319, 363 read "CHAPITRE III." (misprint in the heads; not transcribed).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Section première | 4.1 | `ch4-sec-1` |
| Section II | 4.2 | `ch4-sec-2` |

Articles: printed number N is `ch4-art-N` throughout.

## Hand-labelled displays

(b) art. 238 `ch4-eq-b-238`; (ε) art. 240 `ch4-eq-epsilon`; (E) art. 241 `ch4-eq-E`; (μ) art. 266
`ch4-eq-mu`; (m) art. 267 `ch4-eq-m` (label printed at the left, under the last line; set with `\tag{m}`,
upright); (M) art. 271 `ch4-eq-M`; (ε) art. 273 `ch4-eq-epsilon-273`; (E) art. 277 `ch4-eq-E-277`;
(B) art. 279 `ch4-eq-B-279`. For the multi-row ones the `xml:id` is on the last row (the row with the
tag), since PreTeXt does not accept an `md` with an `xml:id` holding `mrow`s.
The labels (ε) and (E) each occur twice; references go to the nearest preceding display of that label,
except where the page number says otherwise ("(E) pag. 330" → `ch4-eq-E-277`; "pag. 272" → `ch4-eq-E`).

## Cross-references

- Inside ch4: équation (ε), (E), (μ), (m), (M), (B); art. 260, 261, 266, 267, 273; page references
  "pag. 272" (→ (E) of art. 241), "p. 313 et 320" (→ (m), (M)), "page 334" (→ (B)), "pag. 330"
  (→ (E) of art. 277), "pages 260 et 333" (333 → `ch4-eq-279-phi`, the display at the top of PDF 365).
- Into ch2 (targets exist): "article 105" → `ch2-art-105`; "art. 106" → `ch2-art-106`.
- Into ch3 (not yet transcribed), as XREF comments: "l'équation (H) art. 234" (PDF 303); "la dernière
  section" (Section VII) of the "chapitre précédent" (PDF 303); "l'équation (p) ... pag. 256" (PDF 364:
  (p) is in art. 233, page 256 = PDF 288); "page 260" (PDF 366, 369: art. 235, PDF 292).
- Whole entry: "chapitre précédent" → `xref ch3` (PDF 303, 368).
- "l'application successive de cette équation différentielle (a)" (PDF 367): no display of ch4 is
  labelled (a); kept as text with a comment. A reviewer may want to identify what (a) points to.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 299: "à la variable *a*" (italic a, for u), 600 dpi.
- PDF 300: "on trouve *n* = a sin. ix/r" (n for u), 600 dpi.
- PDF 302: first coefficient "a sin.(0 x/r)" without subscript; "u = b° + ..." (b with a raised o,
  written `b^0`); both bracketed terms have exponent −kt/r² (second should have 2²).
- PDF 303: "augmentéra".
- PDF 304 (E): the parenthesis opened after e^{−ht} is never closed (written `\left( ... \right.`);
  the second exponent is again −kt/r².
- PDF 309: "(v₁+v₂)/2 = a e^{−ht}" with plain a (for a₀), also in the text.
- PDF 310: "cos X/r" without its period.
- PDF 311: "v = e^{−ht}(a_a + b sin. u/r ...)", subscript an italic a (for 0).
- PDF 316: "(mβ + *a*ω)/(m+ω)" italic a for α (600 dpi); "α + (α − β)ω/m" with + (− meant).
- PDF 317: "dα = ... dt et de dβ = ...".
- PDF 319: "−dy = −(z−y)K/m, (c−y, c−z)dt": a comma where φ stands in the companion equation.
- PDF 320: the last term of both displays begins with a plain ω where ω̄ is meant (600 dpi).
- PDF 321: third line "dβ" (for dγ); last line "((ω−ω)−(ω−ψ))" with no bars.
- PDF 322-323: "a_{n+1} = a_n(q+2) − a₁" (a_{n−1} meant), 600 dpi; "a_m = a₁ sin. mu − a₁/sin u ...".
- PDF 324: "q + 2 = cos. u" (2 cos u meant; PDF 336 prints 2 cos. u).
- PDF 327: the second block is headed δ (γ meant), with "sin. 3u − sin. u"; its second line has
  exponent "sin. V u''" and its third numerator "sin. 3u'' − sin. 3u'" (600 dpi).
- PDF 328: "Δ sin" equations: denominators "sin. u" in the last term of the d line; c printed partly
  upright, partly italic (kept: upright ones `\mathrm{c}`). "1.ω/n, 2.ω/n ..." with ω (no bar) for π.
- PDF 329: "sin. V u'" (fourth term, one prime visible where u''' is expected).
- PDF 332: "parelèle". PDF 334: "pendent" (for pendant); "(a_n − 2α₁ + α₂)" italic a_n; second line
  "dα" without subscript (600 dpi). PDF 335: "valeurs de a₁ a₂ a₃ ... a_n" italic a (for α).
- PDF 336: "q = −sin.V.(u)" and "b = −2 sin.V(2π/n)" (b for h); last line "sin. n − 1.u" without bar.
- PDF 338: "l'art. 2π/n" (for l'arc); "recurrente" (no accent) here and later.
- PDF 340: exponent of the third term of α₁ ends "u₂" (600 dpi).
- PDF 341, 344: exponents printed "−2 k/m + sin. v.u" (a + where t stands, small v); α₃ line 1
  "B₁ sin. 2.u₁"; α_n block: "A₁ sin ... u₂", "B₂ cos" in the third line (600 dpi).
- PDF 343 (μ): α₃ first line "2π/π" in the cos term; second line "sin. 2.0", "cos. 2.0".
- PDF 344: "sin. v.0, sin. V.1, sin. V.3" (3 for 2).
- PDF 345 (m): "B₂ cos. 1.1", "A₂ cos. 0.1", "B₂ sin. 1.1"; left sides a₁, a₂, α₃, α_n (mixed a/α);
  third terms of the last block stop at "n−1".
- PDF 347: the suite "0... 1... 2... 2... 3... i... n−1" (2 twice).
- PDF 348: third term "cos. 0 \overline{μ+ν} q" (0 for 2); "s = cos 0α + cos 2α + cos 3α ..." (cos 1α
  missing); "1 − cos. α = 1".
- PDF 349: "est nulle, est que".
- PDF 350: "les deux deux séries".
- PDF 351: "a₁ + a₂ + a₃ + .... a_n = B₁" (n B₁ in the system that follows); "cos. 3q" (2q meant).
- PDF 352 (M): line for A₃ has "sin. 0.3", "sin. 1.2", "sin. 2.2" and "Sa_i cos." on the right; the
  lines for B₃, A₄, B₄ all have "0.3, 1.3, 2.3".
- PDF 353: "N₂ = (2/a) S ..." (a for n) and "M₃" in the second row; "+ esc." at the end of the α₃ line.
- PDF 356: "valeur de a_j" (italic a). PDF 357: "S α_i cos." (Greek α).
- PDF 361: "remplacé par dx/x" (x/dx meant); "2/n ∫(a_i sin.(i−1)2π/n" (∫ for S, unclosed parenthesis).
- PDF 362: second display has "∫φx" in its second line where the first has "∫fx".
- PDF 365: "2 cos. x cos. 2" (α meant), 600 dpi.
- PDF 367: "dv/dt = k d²v/dt²" (dx² meant).

## Faint marks kept at their sensible reading (no question raised)

- PDF 301: "s'agit," — the mark is a comma or a period; read as a comma (lower case follows).
- PDF 318: the 2 of the second exponent e^{−2Kt/m} is small and raised.
- PDF 324: h'' (third line) — the second prime faint.
- PDF 325, 327: the m of k/m in some exponents faint.
- PDF 333: very faint print in both displays of art. 260 (subscripts, parentheses) — `UNREADABLE`
  comment kept, readings from the pattern (α₁ ... α_n, α_{i±1}).
- PDF 335: faint subscripts b₂, b_{n−1}, b_n and some parentheses.
- PDF 339: several subscripts i of u_i faint.
- PDF 341: in the α_n block the second subscript of line 1 is broken (read u₁).
- PDF 345: subscript of the last left side broken (read α_n).
- PDF 351: the subscript of a₃ in the B₂ line faint.
- PDF 353: subscripts of α₃ and N₀ (α₃, α_n lines) faint; the N of the second row (read N₂).
- PDF 354, 355: the subscript j of α_j on the left faint; a₂ (first term, PDF 355) faint.
- PDF 357: the denominator n of "(j−1) 2π/n" barely printed.
- PDF 365: the parentheses of "2πφ(x, t)" on the first line faint.

## Judgments for the reviewer

1. **Upright c (PDF 328)**: the page mixes an upright c (in the sentence "représentant par c la
   température moyenne", in c₁ and on the left of the third equation) with an italic c (after each =).
   Kept as printed, upright ones as `\mathrm{c}`. Conventions may prefer to normalise.
2. **Fourier's S**: written `\mathrm{S}` (it is an operator, upright); Σ (also used, PDF 349, 365-370)
   is `\sum` per the conventions. A reviewer may prefer plain `S`.
3. **"sin. V"** (versed sine) written `\sin.\text{V}`; once "sin. vers." (PDF 324) written
   `\sin.\text{vers.}`; the small v on PDF 341, 344 as `\text{v}`.
4. **"+" in the exponents on PDF 341 and 344**: the page clearly shows a plus sign where the other
   pages have t. Kept as printed. (It could be a damaged t, but it is shaped as +.)
5. **b° on PDF 302**: written `b^0` (a raised old-style zero); could be intended as b₀.
6. **Bracket notation (PDF 302, 304)** rendered with arrays and a closing vertical rule, keeping the
   page's layout; the empty middle row stands for the page's centred "+".
7. **No theorem-like blocks** in this chapter.
8. **y/γ**: no case arises (γ appears only among α, β, γ, δ as successive temperatures, PDF 320-329,
   where it is upright Greek).
9. **ω vs ϖ (PDF 328)**: printed ω without a bar in "1.ω/n" (π meant); transcribed ω.
10. **μ, ν (PDF 347-350)**: small upright Greek letters, read μ and ν (ν as a small v-like upright
    letter next to the italic v of the arc v).

## Conventions to add

- Fourier's summation sign S (upright capital, distinct from Σ): `\mathrm{S}`.
- Versed sine "sin. V" / "sin. vers.": `\sin.\text{V}`, `\sin.\text{vers.}`.
- Fourier's bracket notation (stacked terms closed by a vertical rule): `\left.\begin{array}{r} ... \end{array}\right|`.
- Multi-row hand-labelled display: `xml:id` on the tagged `mrow` (an `md` with an `xml:id` may not hold `mrow`s).
- Superscript "ième" after a mathematical n: `<m>n^{\text{ième}}</m>`.
