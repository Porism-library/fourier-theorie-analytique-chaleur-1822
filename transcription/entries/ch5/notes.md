# Notes: chapter V (ch5), De la propagation de la chaleur dans une sphère solide

## What was done

- Pass 1: read all 29 pages (PDF 372-400) as images next to the OCR (`./scan pagetext`); wrote
  `manifest.md`. Checked conventions.md and the transcribed ch1/ch2 to match their markup
  (articles as `subsection` with `<title/>`, `\sin.`/`\cos.`, `\tag{...}` for letter labels,
  figure blocks with empty caption and description).
- Pass 2: transcribed the whole chapter into `source/entries/ch5.ptx`, from the heading on p. 340 to
  the closing ornament on p. 368. Prose from the OCR corrected against the images; every formula read
  from the image and zoomed at 300 dpi (600-800 dpi where a subscript or sign was in doubt).
  Page comments for every printed page 340-368. Figures 12-14 cropped from Plate II (PDF 675).
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count, per page, matches the scan: PDF 374:1, 377:1, 380:4, 381:3, 382:1, 383:2, 384:2,
  388:2, 390:1, 391:1, 395:3, 398:1, 399:1 (23).

## Renumbered divisions

None renumbered by label. Sections I and II become PreTeXt sections 1 and 2 of the chapter
(`ch5-sec-1`, `ch5-sec-2`); articles keep their printed numbers in comments (`ch5-art-283` ... `ch5-art-305`).
**Article 300 is printed twice** (p. 360, PDF 392, and p. 361, PDF 393, both zoomed at 600 dpi): the
second is `ch5-art-300-bis`. A reference elsewhere in the book to "art. 300" is ambiguous; the
table des matières may show which is meant.

## Kept as printed (checked on zooms: true misprints, not OCR)

- PDF 372: title prints "DANS UNF SPHÈRE" — taken as a damaged E; title written "une" (comment).
- PDF 372: "K désigne le rapport K/CD": the first K upright, the numerator K italic; both written K
  (no convention distinguishes them; the h/K denominator is italic too).
- PDF 373: exponent e^{-kn²t} with lower-case k (also PDF 378, 380, 382, 384, 395) where the text uses K.
- PDF 373: "le terme A cos. x doit être omis" (no n).
- PDF 374: display "nx cos. nx (hx − 1) sin. nx = 0" with no sign before the bracket.
- PDF 376: "équatiou" (turned n); "abcisse".
- PDF 379: "précedemment".
- PDF 380: "les deux nombres de l'équation" (for membres).
- PDF 380: "L'intégrale ∫ sin. mx sin. nx dx" (as printed).
- PDF 381: last factor "cos. nx" with small x in "m cos. mX sin. nX − n sin. mX cos. nx = 0".
- PDF 382: dv/dt = K d²v/dx² + 2/x dv/dx without brackets.
- PDF 384: "cos. ec nX" (cosec split); second denominator "n(n₂X cosec. …)" without subscript on the first n;
  in the final display, the first term has "x/x" twice (second term x/X), "cos. ε'" (raised mark for ε₁),
  exponent X² in the first term but X₂ in the second.
- PDF 389: "la température du thermomètre à celle du mercure" (the liquid is meant); "y fut plongé".
- PDF 390: "hAe^{-ht}" with small h in the exponent (800 dpi), where u = Ae^{-Ht}.
- PDF 395: denominators "ε₁²(2ε₁ − sin. 2ε₁)ε₁" (bracket closed before the last factor); second exponent
  "−K C.D.X²/ε₂²" (inverted); "HX/K" with capital H in art. 302.
- PDF 398: "l'équation ε − λ tang. ε," (minus sign, no "= 0"; 600 dpi).
- PDF 399: "propoposition"; "quelque soit".

## Faint or broken marks (sensible reading, comment in the file)

- PDF 378 "nécessaire" (broken c); PDF 381 "racines" (worn c), "terminée" (last e looks like c);
  PDF 387 "reconnaître" (broken e); PDF 393 "procédé" (broken o).
- PDF 379: mark after "quelconque" read as a comma.
- PDF 385: subscript of "n₂" confirmed at 800 dpi (old-style 2 looks like a comma throughout).
- PDF 392: speck over the first e of "température"; PDF 397: speck over "est" ("ést") and after "sphère".

## Judgments for the reviewer

- PDF 375: point labels "o 1 ω 1" and branches "n ω n, n 2 ω n": the glyph is a round omega, unlike
  the π of the same pages; kept ω.
- PDF 397: durations θ, θ' — a small upright Greek letter of x-height (oval with a bar); read as θ,
  not Θ. Reviewer may confirm.
- Inline vs display: formulas set in the line (even tall ones, e.g. the fractions on PDF 385 and the
  formula ending PDF 378) are `<m>`; only formulas set on their own line are `<md>`.
- PDF 384 and 395: the large braces are written `\left\{ … \right\}` (a brace across two mrows on 395).
- Art. 283: "chapitre II, section 2, article 117 (page 111)" linked to `ch2`, `ch2-sec-2`, `ch2-art-117`
  (page 111 = PDF 143, where art. 117 is).
- Art. 302: "l'article 285" is an xref to `ch5-art-285`.
- Art. 304: "un chapitre séparé" on terrestrial temperatures: `<!-- XREF: ... not in this book -->`.
- "1°, 2°, 3°" and temperatures "8°, 12°, 60°" written with `<degree/>` (validation asks for it);
  "600e" (superior e) written "600e".
- Numbers in the prose (0,000042; 0,98514) kept as text; those inside formulas use `{,}`.

## Conventions to add

- `tang.`, `arc. tang.`, `cosec.` as `\operatorname{tang.}`, `\operatorname{arc.\,tang.}`, `\operatorname{cosec.}`.
- Upright vs italic K (and other capitals) in one formula: both written as plain K.
- Ordinal "1°" and degrees: `1<degree/>`.
- Small upright theta (θ) of chapter V: `\theta`.

## Figures

Figs. 12, 13, 14 cropped from Plate II (PDF 675) as `assets/ch5-figure-12/13/14.{pdf,svg}`; placed in
arts. 285, 286, 287 where each is first cited. The plate is so faint that only traces of the lines show
and no lettering can be read; the descriptions say so. Redrawing is left for later.
