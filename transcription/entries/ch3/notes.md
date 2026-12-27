# Notes: ch3, Chapitre III. Propagation de la chaleur dans un solide rectangulaire infini (printed pp. 159-265, PDF 191-297)

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers), `survey.yml`, `transcription/conventions.md`,
  the ch2 file, notes and the ch1/ch2 reviews, and followed the book's practice: articles as
  `subsection` with empty title and id `ch3-art-N`; "SECTION …" in `Original` comments with the italic
  subtitle as `title`; `<nbsp/>` before ":"; `1<degree/>` for 1°; hand labels `\tag{}`; inline labelled
  equations set as displays (as ch2 did for its (b)).
- Pass 1: `manifest.md`.
- Pass 2: every page's OCR (`./scan pagetext`) read against the 150-dpi page image; every formula
  read from the image and from 250-900-dpi zooms (`zoom/`, about 120 zooms). A `<!-- page N (PDF M) -->`
  comment at each of the 107 printed pages.
- Figures 7-10 cropped from Plate I (PDF 673), Fig. 11 from Plate II (PDF 675) with `./scan crop`
  (`assets/ch3-figure-7` … `-11`), each placed after the paragraph that cites it, empty caption, with a
  description.
- Pass 3: `./scan validate` clean; every reference has its target. No HTML/PDF build (left to the worker
  and reviewer).

## Structure

Chapter `ch3` > 7 sections > articles 163-237 (75 articles, `ch3-art-163` … `ch3-art-237`), all printed
once and in order. Section membership: I 163-170, II 171-178, III 179-189, IV (printed "VI") 190-204,
V 205-206, VI 207-235, VII 236-237.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Section première | 3.1 | `ch3-sec-1` |
| Section II | 3.2 | `ch3-sec-2` |
| Section III | 3.3 | `ch3-sec-3` |
| Section VI (misprint; the fourth section, IV in the survey/table) | 3.4 | `ch3-sec-4` |
| Section V | 3.5 | `ch3-sec-5` |
| Section VI | 3.6 | `ch3-sec-6` |
| Section VII | 3.7 | `ch3-sec-7` |

## Cross-references made

- Into ch2: "art. 123" (PDF 198) → `ch2-art-123`.
- Inside ch3: art. 168, 171, 174, 194, 201, 216, 220, 234; all equation labels (`xref text="custom"`,
  nearest preceding display with that label, as ch2 did); figs. 7-11.
- Reviewer please check these label links, where the printed label and the target disagree:
  - PDF 222, art. 190: "l'équation (b) (art. 168)" — (b) is displayed in art. 169; linked to `ch3-eq-b`
    and `ch3-art-168` as printed.
  - PDF 203, art. 174: "des équations (c)" — the six equations of art. 172 carry no label; kept as text.
  - PDF 260, art. 217: "L'équation (A) (art. 216)" — (A) is in art. 215; linked to `ch3-eq-A-215` and
    `ch3-art-216` as printed.
  - PDF 275-278, 288-289 (art. 226, 228, 234): "(m)" is cited for the *sine* development. The page prints
    (m) only on the cosine formula of art. 224; the errata (PDF 670, "P. 237, lig. 2: … ajouter (m)") give
    the label (m) to the sine equation at the end of art. 221, which the page prints without a label.
    All "(m)" are linked to `ch3-eq-m-224` (the only printed (m)); the end-of-221 equation has no id.
  - PDF 284, art. 231: "l'équation (n)" → `ch3-eq-n-224`; then a second display also labelled (ν).
    "(ν)" and "(μ)" on PDF 287 are linked to the nearest preceding (ν) (`ch3-eq-nu-231b`) and (μ)
    (`ch3-eq-mu-232`).
  - PDF 293: "(M) (N) et (P) (art. 234)" — these are in art. 234 as printed.

## Uncertain readings / supplied marks (reviewer please check)

1. **PDF 263, art. 218**: the development of ½π(e^x − e^{-x})/(e^π − e^{-π}): exponents read at 800 dpi as
   2³ and 3² (second line), 2⁵, 3⁵ (third), 2⁶, 3⁶ (fourth); in the fifth line they printed only as
   specks, supplied as 9 (`UNREADABLE` comment). The run of formula (C) would give 3,3 / 5,5 / 7,7 / 9,9.
2. **PDF 276, art. 226**: a reader's ink covers the printed denominators of the first, third and fourth
   fractions (an arrow over the first, "3", "4" written under the others) and of the coefficients ¼, ⅕ of
   the next display. The printed digits cannot be seen; supplied 1, 3, 4 and 4, 5 (`UNREADABLE`).
3. **PDF 200, art. 171**: a reader struck out the printed "cos." three times in the fourth line and wrote
   "sin." below; the printed "cos." is transcribed. The y of "lorsque y = 0" is overwritten in ink; read y.
4. **PDF 211, art. 180 / PDF 219, art. 186-187**: denominators 2²m², 2³m³: exponents faint; the second of
   art. 180 reads 3 at 900 dpi. In art. 187's first equation the fraction is "+K / 2².m²" (faint
   exponents; art. 188 quotes the same term as K/2m).
5. **PDF 267, art. 221**: "le seul terme a? S(sin. ix.sin. ix dx)": the subscript is blurred, 1 or i; read i.
6. **PDF 261, art. 217**: the exponent of the first π in the second series is broken (2 or 3); read 2.
7. **PDF 257, art. 214**: the exponents 8 of the last terms are faint; the "+" before 1/3⁸ is broken.
8. **PDF 273, art. 225**: a₀ = ¼π² — the exponent of π is a faint mark.
9. **PDF 265**: the last term's 1/n⁸ (faint, could be n³); read 8.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 195-196: F''x/Fx = m and f''y/fy = −m with Fx = e^{−mx}, fy = cos. my (m for m²).
- PDF 202: third of the six equations, "+5⁴b" for 3⁴b (600 dpi).
- PDF 204: d-factors begin 9²/(9² − 5²) (for 9² − 7²).
- PDF 205: "7² − 9" and numerator "13" in the last two lines (exponents absent).
- PDF 206: "a = +1. 3.3/2.3" (for 2.4); "7.7/1.12" in c (for 2.12); "a = 2. π/2" (for 2/π); Wallis product
  first factor 2.2/1.2 (the errata, PDF 670, read 1.3).
- PDF 207: the equation repeated at art. 177 with x for y.
- PDF 208: "derner" (for dernier).
- PDF 209: no bar over 2m − 1 in the last term.
- PDF 214: "sin..x"; the finite series skips ¼ sin 4x (… ⅓ sin 3x − ⅕ sin 5x + 1/7 sin 7x).
- PDF 222: "SECTION VI." for IV.
- PDF 224: third surface πv₃/4 = e^{−5x} cos 5y without 1/5; stray point "e.^{−3x}".
- PDF 227: ⅕ e^{−3x} sin 5y (for e^{−5x}).
- PDF 230 (B): "cos. 5 ωy/2l" (ω for π, 900 dpi) and exponent 7πy/2l (y for x).
- PDF 236: edges B and C "conservent la température 1" (for 0).
- PDF 238: φ(x, 0) = 1 (for φ(0, y)).
- PDF 245: "dss" and "Css" (for des, Ces); "designe".
- PDF 246: "c⁵" for c₅.
- PDF 247: second line of (c) "a₂ = a₃(2² − 1)" (for 3² − 1); first line of (e) skips 5² − 1.
- PDF 250: "1³ − 5²" (faint); PDF 252: "3b₂" and "1³" in the second general equation.
- PDF 251: R₂'s third term 1/(3².3².4²); S₂ "4²5²".
- PDF 253: in the 3c equation every numerator factor has −2².
- PDF 254: "+" before x⁷/2.3.4.5.6.7 in the sine series; product's last factor 5².π; second product
  repeats 2².π² three times.
- PDF 255: S = π⁷/2.3…9 (for π⁸); factor (1 − 1/3²) without q.
- PDF 256: last line "4 d⁹ + 5 e⁹".
- PDF 257: E terms π⁶/2.3.4.5.7 throughout; in the 2b group π⁴/2.3 and 1.3.4.5; in the 4d group
  π⁴/3.3.4.5, π⁴/2.3, and the D term inverted 2.3.4.5.6.7/π⁶.
- PDF 258: "a sin x + b sin 2x + d sin 3x + e sin 4x"; last C term 1/n² in each bracket.
- PDF 259: "C − x²/4" then "la constante c".
- PDF 260: "½x = sin x − ½ sin 2x − ⅓ sin 3x − ¼ sin 4x" (signs).
- PDF 261: derivative orders out of order in the four equations.
- PDF 262: (B) first line 1/6⁶; (C) last line "− 1/3⁷ sin 3x".
- PDF 264: "coëfficents", "lorqu'on".
- PDF 267/269: errata: "(art. 220)" should read 219; end of art. 221 lacks (m); art. 222 "½π" should be ¼π.
- PDF 270: last term −1/7 sin 7x after 1/5 sin 5x.
- PDF 271: the brace after 2/π is not closed.
- PDF 273: "−i²/2" (for −2/i²).
- PDF 274: "inpaires".
- PDF 275: last denominator 13.15 (for 15.17).
- PDF 286: "Fx = φx + ψx + et …" (stray +); errata (P. 254, lig. 20) read "la demi-différence".
- PDF 287: "cos. x ∫φx dx", "sin. x ∫ψx dx" (the cos x, sin x inside the integrals missing).
- PDF 288: "(ψx + ψx)" (800 dpi).
- PDF 289: (N) begins ∫₀^r fx dx without ½.
- PDF 292: "sin. 2x sin. 3α".
- PDF 293: "la table BAC".
- PDF 294: last term without "sin."; the second coefficient's subscript did not print.
- PDF 295: "cos. 2(x+α) − cos. 2(x+α)" with the bracket unclosed; series e^{−y}, e^{−2y}, e^{−4y};
  "F(y, x − α,)".
- PDF 296: first exponent "e^{−(y + p√−1}" unclosed.

## Faint marks kept at their sensible reading (no question raised)

- PDF 197: the 5 of "cos. 5y" blotted. PDF 202: faint exponents 2. PDF 210: stray comma "sin. 2,x".
- PDF 219: faint exponents. PDF 234: speck after "initial,". PDF 239: broken exponent of dy².
- PDF 243: first φ broken at the margin. PDF 256: odd glyph for the 3 of 5³e. PDF 259: "2,3" read 2.3.
- PDF 277: exponents of the second-line denominators. PDF 289: mark after F of "F x".

## Glyph judgments

- φ throughout is `\varphi`; ψ (PDF 239-240, 286-288) `\psi`; capital Φ (PDF 234, 236) `\Phi`; Δ (PDF 234-236).
- α vs italic a in figure labels (PDF 283-285): "φφα", "oφaπ", "φφa", "φα", "αφa" — kept each as the
  zoom shows; reviewer may wish to check.
- Greek labels: (α) PDF 222, (μ) PDF 278 and 285, (ν) PDF 283-284 — zoomed; (Π) PDF 290 capital pi.
- γ: PDF 291 only (α, β, γ, δ, ε as coefficients of a second series), upright and paired with a, b, c, d, e:
  read γ (conventions ask to flag: flagged here; context and shape agree).
- ε: PDF 291 `\varepsilon` (coefficient series). ω: PDF 230 (misprint in (B)).
- The definite integral is a capital roman **S** in art. 219-221 (PDF 265-268): kept as `S`.

## Conventions to add

- Fourier's capital S for a definite integral (art. 219-221): write `S\,(\ldots)`.
- Versed sine "sin. V. x": `\sin.\,\text{V}.x`.
- Derivatives of φ at 0: primes up to three (`\varphi'''0`), small roman numerals beyond (`\varphi^{\text{iv}}0`).
- Greek and capital-Greek hand labels as `\tag{\alpha}`, `\tag{\mu}`, `\tag{\nu}`, `\tag{\Pi}`.
- Two-row developments set after a common first term: `\begin{array}{l} … \\ … \end{array}` inside the `mrow`.
- Reader's ink corrections (PDF 200, 276) are not transcribed; the printed text is, with a comment, and
  `UNREADABLE` where the ink hides it.
- Labels the errata add or correct are not applied; a comment cites the errata line.

## Not done here

No HTML or PDF build. Figures not redrawn: Plates I and II are very faint in this scan.
