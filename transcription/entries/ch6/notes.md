# Notes: ch6, Chapitre VI, Du mouvement de la chaleur dans un cylindre solide

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), conventions.md, survey.yml, and the transcribed ch2 for
  the book's markup style.
- Pass 1: manifest.md (15 articles, 306-320; two letter-labelled equations; no figures).
- Pass 2: the whole chapter, PDF 401-426, in `source/entries/ch6.ptx`. The prose comes from the OCR,
  checked against the page images. The mathematics was read from zooms at 300 to 600 dpi (all the zooms are in `zoom/`).
  There is a page comment at each printed page, and an `Original` comment before each article.
- Pass 3: `./scan validate` is clean and every reference has its target. I counted the displays page by
  page against the scan (87 in all), and they agree.
- Cross-references: `pag. 112` → `ch2-sec-3`; articles 118, 119, 120 → `ch2-art-118/119/120` (ch2 is
  transcribed). `art. (235)` (PDF 413) → `<!-- XREF: ch3, art. 235 -->`. Equations (e) and (f) are cited as
  `xref text="custom"`.

## Renumbered divisions

PreTeXt numbers the articles as sections 6.1-6.15, but the printed article numbers are 306-320
(`ch6-art-306` … `ch6-art-320`). That follows the book's scheme: articles are numbered straight through
the volume. A reference elsewhere to "art. 3NN" in this range should point to `ch6-art-3NN`.

## Conventions to add

- θ is `\theta` (printed as an old-style closed theta). ψ is `\psi`, σ is `\sigma`, the upright v-shaped
  letter in `√(n/k) = ν` (PDF 422) is `\nu` (it is upright, not italic like the text's v), and μ, λ are `\mu`, `\lambda`.
- Derivatives of high order with small-capital Roman numerals (y^IV, φ^VI, y^V) become
  `y^{\mathrm{IV}}`, `\varphi^{\mathrm{VI}}`.
- Continued fractions printed as a staircase (each partial denominator under a bar, offset to the right)
  become nested `\cfrac`. The numerators θ, which the staircase implies, are written out (PDF 413, 414, 415,
  425).
- An exponent printed as a fraction on the line after the e, not raised (PDF 416, 424, 425), is written as a
  superscript: `e^{\frac{-2^2kt\theta_1}{X^2}}`.
- Letter labels are `\tag{e}`, `\tag{f}` with no period, as printed here (ch2 wrote `\tag{b.}`
  where its page printed the period).

## Looks wrong in the original (kept as printed; each checked on a zoom)

- PDF 402: in the series for u the fourth term is `+ g³x⁶/…` (alternation broken); in the equation for g,
  the left side has `+ g³X⁶/…` and the right side `6g³X⁴` (for X⁵).
- PDF 403: "toutes les valeurs de *u* qui satisfont" (the roots meant are values of g).
- PDF 403: a stray point after the fourth term: `θ⁴/(2².3².4²). + etc.`
- PDF 404: `dy/dt` (for dy/dθ) in the second of the stacked equations.
- PDF 405: `d³X/dx` (no exponent in the denominator); `dθ^{i+2}` in the middle denominator of the general
  equation; and in "les deux autres termes", the second term is `d^{i+1}y/dθ^{i+1}` (for i+2).
- PDF 406: "depuis θ jusqu'à l'infini": the page prints a theta, not a zero (600 dpi zoom p406-theta).
- PDF 407: the displayed equation for g is scrambled: the numerator is `g²X²/2² − 2 g²X⁴/(2².4²) + 6 g³.X⁴/(2².4².6²)`
  and the denominator is `1 − (gX²/2²)(X²/2²) + (2².4²)/(g²X⁴) + g³X⁶/(2².4².6²)`. The small exponents
  are hard to tell apart (old-style 2 and 3): **reviewer, please check against zooms p407-num, p407-den.**
- PDF 408: `+ etc..` (two points); `ou u = 1 − gx²/2² + g²x⁴/(2² 3²)` (3² for 4²; the glyph has the
  descender of an old-style 3).
- PDF 410: in the art. 311 display the third and fourth terms are inverted (`2².4²/θ⁴`, `2².4².6²/θ⁶`).
- PDF 411: the last coefficient is labelled `A₄` (for A₈) with denominator `1.2.3.6` (for 1.2.3.4); the
  art. 311 series has `2.3.4.6` under θ⁶ (for 2.3.4.5.6).
- PDF 413: the left-hand column of art. 313 is printed `−y = y' + yθ''`, `−y' = 2y'' + yθ'''`, … (the primes
  stand on θ, not on y); in the middle column `2y''' + θy'''` and `1 + θ y'''/y''` (second line), where the
  derivation needs `2y'' + θy'''` and `2 + …`. Also in art. 313 `θ dy/dθ²` (dy for d²y).
- PDF 415: the exponent of x in the third term has the shape of a 9 (`x⁹`), probably a turned 6.
- PDF 416: `2³kθ₂/X²` (2³ for 2²) among the values of m.
- PDF 417: `m²/k³` and `m³/k⁴` (for k², k³); "aux fonctions u₁, u₂, u etc." (u without subscript).
- PDF 419: `(u ρ/x)_ω`: a rho, not a sigma (600 dpi zoom p419-rho).
- PDF 420: `n/k s + d²σ/dx² + 1/x dσ/dx = 0` (σ for s in the last two terms); "On aura maintenant
  du/dx σ **+** u dσ/dx + u σ/x =" (+ where the earlier expressions have −).
- PDF 421: in the first line of the top display, `x√(n/k) ψ'(x√(m/k)) ψ(x√(m/k))` (m/k twice, where
  the derivation needs n/k in the ψ' term); the two values of hX/2k have opposite signs.
- PDF 423: `m_i ou (k/2²)X²θ_i` (for 2²kθ_i/X²); "jusqu'à *a* = X" (for x = X).
- PDF 424: in the complete solution, the first exponent has `θ₂` (for θ₁); there is no + before the
  second term; the first denominator has `h²X` (for h²X²); the third integral has `u₂` (for u₃), and the
  third term `u.e` (u without subscript); "complète de / de la question" (de printed twice).
- PDF 426: `e^{−2 h/X}` (no k, no t), as printed.

## Faint or broken marks, read at their sensible reading

- PDF 410: the exponent of the first θ in a denominator (`θ⁴`) is a broken speck.
- PDF 411: no point visible between 6 and 7 in `5.6 7.8`: a point is supplied.
- PDF 412: a stray point after `φ^IV` and after the φ of the last term: left out.
- PDF 419 and 420: the σ of `d²σ/dx²` inside the brace, and in `∫σu dx` (PDF 420), is printed like a final
  sigma ς: taken as σ.
- PDF 424: the subscript of θ in the second exponent is faint: read as 2.
- PDF 425: the exponent of k in the final-state denominator is faint: read as k².

## Judgments for the reviewer

- PDF 408: in `2cos.(α sin.x) = e^{αω/2}.e^{(−αω/2)^{-1}} + …` the exponent −1 is printed after the
  fraction bar at the height of the numerator, so it is kept there (`{\frac{-\alpha\omega}{2}}^{-1}`), not
  moved onto ω.
- PDF 416: "On peut mettre, au lieu de θ₁," is read with subscript 1 (faint).
- PDF 423: in `∫₀^X(x u_j u_i dx) = 0` the two subscripts are tiny. They are read as j then i, from the
  descender on the first; the text speaks of "les nombres i et j".
- PDF 424: the θ₂ in the first exponent (not θ₁) was read on a 600-dpi zoom (p424-e). **It needs
  confirming.**
- PDF 413: the three columns of art. 313 (equations, "ou" with the fraction chains, "d'où l'on conclut"
  with the continued fraction) are set one after another as three displays.
- PDF 408: the two series "u = 1 − θ …" and "ou u = 1 − gx² …" are separate centred lines, so they are
  two displays.
- PDF 401: "On désigne par *k* le coëfficient K/CD … et par *h* le coëfficient h/K", as printed (h is
  redefined).
- y / γ (conventions: unsettled): only y occurs in this chapter (y = fθ). There is no γ.
- In the first display (PDF 401) both `V` and `v` occur, as printed.
