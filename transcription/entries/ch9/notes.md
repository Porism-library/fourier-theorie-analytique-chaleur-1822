# Notes: chapter IX, De la diffusion de la chaleur

## What was done

- Entry `ch9`, printed pages 425-601, PDF 457-633. The chapter opens at the top of PDF 457 and ends with
  "FIN." on PDF 633 (kept as a last paragraph). Nothing of ch8 or of the table is included.
- Pass 1: manifest in `manifest.md`; the outline (four sections, articles 342-433) taken from the
  chapter itself and checked against the analytic table (PDF 660-669).
- Pass 2: every page read from the OCR text with the page image beside it; every formula read on the
  image, with zooms (300-600 dpi) where it was dense or faint (about 230 zooms in `zoom/`). One page
  comment per printed page: 177 comments, 425-601. Prose kept in the spelling of 1822
  ("coëfficient", "quarré", "déja", "théorême"/"théorème", "développemens", "abcisses").
- Structure: 4 `section`s (SECTION PREMIÈRE, DEUXIÈME, III, IV, with the italic titles), 92 article
  `subsection`s with empty titles (`ch9-art-342` ... `ch9-art-433`), each preceded by its
  `Original` comment. No division renumbered beyond PreTeXt's own numbering (sections 9.1-9.4).
- Displays: 418 `md`. Each display set off on the page is an `md`; formulas inside the line stay `m`.
  Labelled displays carry hand tags (`\tag{a}`, `\tag{\alpha}`, `\tag{E'}`, `\tag{\delta'}`, `\tag{BB}`)
  and ids `ch9-eq-LABEL-ART`; references to them are xrefs with the printed label as custom text.
  A label written again on a repeated equation (art. 401, 404, 405, 413) keeps its tag with no id.
- Figures: Figs. 16-20 cropped from Plate II (PDF 675) with `./scan crop` (boxes in points:
  16: 286 72 134 142; 17: 298 230 120 55; 18: 298 312 120 72; 19: 298 398 120 46; 20: 298 480 120 77)
  as `assets/ch9-figure-16` ... `-20`; placed after the paragraph that first cites each (art. 344,
  354, 354, 358, 358). The plate is very faint; the descriptions say what the crop shows and what the
  text says the figure is. Their placement on the plate (right column, top to bottom) follows the survey.
- Pass 3: `./scan validate` is clean, every reference has its target.

## Renumbered divisions

None. (The printed article "252." on PDF 468 is article 352; id `ch9-art-352`, comment records it.)

## Conventions to add

- The origin as a point label is the letter o (`<m>o</m>`), a value zero is 0 (an application of
  "0 / o"; ch9 has many "l'origine o").
- Roman-numeral derivative primes as `^{\mathrm{iv}}`, `^{\mathrm{vi}}` (as ch1 already does).
- Fourier's lower (inferior) primes, a_, b_, v_, f_ written with commas below the line (PDF 547, 553),
  as `_{\prime}`, `_{\prime\prime}`, `_{\prime\prime\prime}`.
- "1/0" for infinity is `\frac{1}{0}`; where the page prints ∞ (Section IV) it is `\infty`.
- A stacked two-row expression inside braces (PDF 501, 563, 604) is an `array` inside `\left\{ \right\}`.
- "sin. vers." is `\sin.\operatorname{vers.}`.

## Kept as printed (zoomed)

- PDF 459, art. 344: "voyez fig. 15" (errata: fig. 16); the xref leads to Fig. 16.
- PDF 460, art. 345: d²u/dz², with z.
- PDF 461, art. 345: second exponent of the series for u prints q₃ (zoomed 600 dpi, same glyph as the third).

- PDF 467, art. 351: "la température initiale du point opposé ... a pour valeur Fx", no minus sign.
- PDF 468: the article number prints "252." between 351 and 353; id ch9-art-352, comment records it.
- PDF 468, art. 352: "− C.D.S/HL v" (the fraction inverted against h = HL/CDS of art. 345); the second
  exponent of the series in π/X prints k².
- PDF 469, art. 352: "X/2 a_i = ∫dx Fx. sin.(ix X/π)", X/π inverted.
- PDF 469, art. 353: "on écrira qd/1 au lieu de n".
- PDF 470, art. 353: last display e^(−q²t), with no k.
- PDF 471, art. 354: first display "∫ da Fα", the differential with an italic a.

- PDF 473, art. 354: "∫dα φα sin. qα au lieu de ∫dα fα cos. qα" (cos. in the second, zoomed 450 dpi).
- PDF 474, art. 356: "l'intégrale étant prise de q = 0 à q = −1/0" (minus sign printed).
- PDF 476, art. 358: "fig. 28" (errata: fig. 20); the xref leads to Fig. 20. In the series quoted from
  art. 226, the third denominator prints "π − 3²α²"; "s'n." with a broken i (read sin.).
- PDF 480, art. 361: "et π Fα = ∫dq cos. qx ∫ dα Fα cos. qα" with Fα on the left and +∞ as the inner
  lower limit; "Fx satisfait à la condition fx = F(−x)" (small f); in the last display the limits of
  the second line are displaced (∞/0 on the dα integral, +∞/−∞ after cos. qα): set as printed.
- PDF 483, art. 363: "la valeur de u ou v − e^... en celle de la différence" ("en").
- PDF 484, art. 363: "il faut con-/voir" (for concevoir), kept "convoir".
- PDF 486, art. 364: "a¹" in the first term of the series for u, and the third exponent lacks its
  closing parenthesis; "L'intégrale doit être prise de u = −1/0 à u = 1/0" (u for q); the next display
  has "− e^(−x√(H.L/KS))" where the later formula of p. 455 has the same term with a minus in front.
- PDF 488, art. 365: "r = √(HL/C.D.S) t − x/√(Kt/C.D)" without the 2 of the q-limit above; the
  expression "− e^(−x)/√π √(H.L/K.S). e^(...)" sets the radical on the line, as printed.
- PDF 489, art. 365: limits "x + 2q√(Kt/C.D) = −1/0 jusqu'à ... = −1/0" (second also −1/0).
- PDF 490, art. 365: "√(Ht/C.D)" under the last radical of u' (H for K), zoomed 500 dpi.
- PDF 491: the folio prints "495" for 459; art. 366: "en supposant que ce mu / infiniment épais".
- PDF 492, art. 366: "après des temps différents x₁ x₂ x₃ etc." (x for t).
- PDF 493: folio printed "471" for 461. Art. 366: the exponent of e in −KS dv/dx prints no square.
- PDF 495, art. 368: both exponents of the display for v print "−x√(h/k)".
- PDF 496, art. 368: "... ou e^(x√(h/k)) ∫dr e^(−r²)" without the factor 1/√π e^(−ht)...; art. 369: both
  arguments of ψ print "−x + α" (zoomed 400 dpi).
- PDF 497, art. 369: "v = e^(−kt){ψ(−α/2√kt − ψ(α/2√kt))}" (kt; parenthesis misplaced); the series
  "q⁶/2.3.4.5.6" (no 7).
- PDF 498, art. 370: "du/dt = K d²u/dx²" with capital K.
- PDF 499, art. 370: "e^(a²) = 1/√π ∫dq e^(−q²) e^(−2aq²)" (q² in the second exponent).
- PDF 500, art. 371: "sin. n(x + 2q√k)" (no t); both exponents "2q√(−kt)" in the sin.x bracket;
  the cos.x line repeats e^(−q²) in its first integral.
- PDF 501, art. 371: "h₂ sin. n₂(v + 2q√kt)" in the braced display.
- PDF 504, art. 372: multipliers "dn/√π e^(−n²t)" etc. (with t); "z + 2√t" (no q) in the first
  triple integral.
- PDF 505, art. 373: "F(x + 2n√t)" with the other two arguments left out; exponent "−(n²+p²+q²)t".
- PDF 506, art. 374: lower limit "1/0" printed without a sign.
- PDF 508, art. 374: the label "(i)" is printed on two successive displays (and also on PDF 503,
  art. 372); each has its own id (ch9-eq-i-372, ch9-eq-i-374-a, ch9-eq-i-374-b).
- PDF 510, art. 376: "par deux autres fonctions semblables l'une en y et t;" (the z factor not named).
- PDF 512, art. 376: "lorsque y fait t = 0" (italic y). Art. 377 cites "la section IX du chapitre II
  page 152": section IX of ch. II begins at the foot of p. 152; both "section IX" and "page 152" are
  xrefs to ch2-sec-9.
- PDF 515, art. 379: the repeated display (y) prints the limits +h / −g, against +g / −h on PDF 513.
- PDF 518, art. 381: "et que 0 et soient g, les limites" (word order as printed).
- PDF 519, art. 381: "t = 1/ω ((2αx − α²)/4kt)" (t also in the denominator); art. 382: "ou commettra"
  (turned n).
- PDF 521, art. 383: the display prints e^(x²/4kt), no minus (zoomed 450 dpi).
- PDF 524, art. 385: the approximate integral "v = B 2⁻³ π^(−3/2) k^(−3/2) t^(−3/2) e^(−x²/4kt)".
- PDF 525, art. 385: "α''/4kt" (a double-prime-like mark), read α².
- PDF 530, art. 388: "l'exposant de e⁻¹"; PDF 531: "on remplacer h et k", "½g au lieu de s/l",
  "remplaçant √θ.k".
- PDF 532, art. 389: "les valeurs de Y et de θ" (Y for V).
- PDF 534, art. 390: "la chaleur réunie un un seul point"; art. 391: "la conducibilité X" (X for K);
  in "V = f/(2√e.√π) · 1/x?" the mark after x is read as a broken comma.
- PDF 533, art. 390: "chapitre I, page 65" is an xref to ch1-art-76 (p. 65 holds art. 76-77).
- PDF 538, art. 393, (α): no sign between the two fractions in the braces (the second numerator is
  −3); the line begins in the left margin of the scan.
- PDF 541, art. 395: "conditious" (turned n). Art. 396 cites "pages 471 et 478" of this chapter: xrefs
  to ch9-art-372 (p. 471, PDF 503) and ch9-art-376 (p. 478, PDF 510; art. 375-376 share the page).
- Labels reused in the chapter (each with its own id): (a) art. 352, 372, 388; (E) art. 361 and 392;
  (e) art. 359 and 392; (α) art. 353 and 393; (A) art. 372 and 388; (i) art. 372, 374 (twice), 377,
  380, 381; (y) art. 377, 379, 381; (j) art. 376, 384.
- PDF 544, art. 397: "(chap. VII, page 441)": p. 441 is in this chapter (PDF 473, art. 354, whose running
  head misprints "CHAPITRE VII."); "page 441" is an xref to ch9-art-354, "chap. VII" kept as text.
- PDF 545, art. 398, (δ): "e^(−β)" (gap where a square might stand) and "F(α + 2β√t" (α, no closing
  parenthesis). "l'Ecole" without accent (PDF 545, 547), kept.
- PDF 546, art. 399: in the third line of the substitutions the inner c prints c'' again (c^iv expected).
- PDF 547, art. 399: "(a, + b, + ∫dx∫dx v,,)" — b, without x in the second line.
- PDF 549, art. 401: "v = e^(−tD²).φx" (with a minus; p. 518 has e^(tD²)); "écrira d^i/dx au lieu de
  D^i" (the power of dx faint, read d^i/dx^i). PDF 550: "v = cos.(x√−D) + W" (φt left out).
- PDF 552, art. 402: "d²v/dt² = −D⁴v = −d⁴/dy⁴ v" (y). PDF 554, art. 403: the third numerator of Dφ
  faint (read d⁶φ).
- PDF 556, art. 404: "v = e^(−m²t) cos. px" — the base has no visible eye (read e) and the exponent
  prints m² (the next display has e^(−mt)). PDF 557: (φ) "cos. px − pα)" with no opening parenthesis.
- PDF 559, art. 405: "u = cos.(q²t) cos.(qx)" (u for v); "rela.ive" (broken t). PDF 561: "DW/dt".
- PDF 562, art. 406, (δ): "u = 1/(2√π) · √t ∫..." (√t as a factor); (δ'): "φ(α + 2μ√t)".
- PDF 564, art. 407: "√t = ∫dp.sin. p²t.cos. pz = B" (an "=" after √t); A and B are named first for
  ∫sin.y² cos.2by and ∫cos.y² cos.2by, then the next page gives A = ∫cos.y².cos.2by, B = ∫sin.y².cos.2by.
- PDF 565, art. 407: "les deux intégrales ∫dy cos.y² cos.2by, et ∫dy sin.y².sin.2by" (sin.2by).
- PDF 566, art. 408: "f(α, y) = 1/2π ∫dα f(α, β) ∫dq ..." (dα for dβ). In (BB) the lower limit of
  the dp integral is broken ("−0"), read −∞.
- PDF 570, art. 411, (e): the middle term d⁴v/dx²dy² prints no coefficient 2 (the (e) of art. 403 has 2).
- PDF 571, art. 411: "(cos. p²t + q²t" — the line runs off the right edge of the scan; ")" supplied
  (UNREADABLE comment). The powers in "d⁴v/dx⁴ = p⁴v, ... = p²q²v, ... = q⁴v" are faint.
- PDF 574, art. 413, (X): "x²/2 · d/dt Ft" (F) in the first line; (T) the power of the last dx faint.
- PDF 575, art. 413: "d⁶/dx⁶ ft" (x for t).
- PDF 576, art. 413: y = (e^(x√2p) + e^(−x√2p)) cos.(x√2p); (ββ) "∫da fa" with italic a, "cos.(2q²t − α)"
  (no bar) but "sin.(2q² t−α)" with a bar over t − α.
- PDF 577, art. 414: "t⁶/(2.3.4.5.6)" after t²/2², t⁴/(2².4²).
- PDF 581, art. 416: "(fig. VIII)" cites no figure of the plates (errata: delete); kept, unlinked.
  "∫da fa sin.(p.α−x)/(α − x)" with italic a; "au point x qui termine une abscisse x" (x twice).
- PDF 585, art. 417: "toutes les valeurs de α étant nulles" (α for fα).
- PDF 586, art. 418: "l'équation (Π) de l'art. 234, pag. 258" (ch. III; XREF comments).
- PDF 588, art. 418: "ligues droites" (turned n), "a l'avantage". PDF 589, art. 419: d^(2i)/dx^(2i) fx
  = ±∫... without the 1/2π of the next formula. PDF 590: "différentiacions", "losque"; "théorême" and
  "théorème" both occur.
- PDF 591, art. 420: "ψ — = — 1/π ∫..." (a stray dash after ψ, read ψ = −).
- PDF 592, art. 421: "φ(x − y√−1," without closing parenthesis.
- PDF 594, art. 422: "l'intégrale de l'équation (e), art. 409" (art. 409 labels its equation (c)) and
  "l'intégrale (BB) de l'équation (b), art. 413" (art. 413 has (ββ) and (a)): labels kept as text,
  the article numbers linked.
- PDF 595, art. 423: "Σ_{−j}^{+j} cos.(jr) = cos.(jr) + sin.(jr) sin.r/sin.vers.r" (j; lower limit faint).
- PDF 600, art. 424: "les nombaes μ_i et μ_j"; PDF 602: folio "370" for 570; "non comprise entre 0 et x"
  (x for X). PDF 603: "contiennent a₂" (subscript read 2, faint).
- PDF 604, art. 424: "b² sin. 2x" in the stacked series; "(Π), page 258" (ch. III).
- PDF 605, art. 425: "dx sin. μ_j 3dx" without parentheses. PDF 607, art. 426: "la ligne ococurbe".
- References into other chapters with page numbers: ch5 art. 290-291 (pag. 348, 349, 350) linked to
  ch5-eq-e / ch5-art-291; ch6 art. 308 (pag. 372-373) and art. 311 (pag. 380) as XREF comments.
- PDF 608, art. 424: "l'article 223, page 238" and "page 242" (ch. III, XREF comments).
- PDF 609, art. 424: "x sin. x = ... + a₃ sin.(μ₃x...." (parenthesis not closed).
- PDF 614, art. 428: "incounues" (turned n); PDF 617: "uu effet" (turned n).
- PDF 617, art. 428: the numbered remarks run 1°-7°, then a paragraph with no number, then 9°-14°:
  no "8°" is printed (comment in the file).
- PDF 617-621 are faint (worn type, PDF 620 especially); letters read at their sensible readings
  (e.g. "séries", "d'arcs", "définies. Nous" on PDF 620) — none changes the sense.
- PDF 626, art. 429: "pandant", "éxtérieur", "encor". PDF 627, art. 430: "conductibilité ou
  conducibilité" (both italic). PDF 632: "parconrant" (turned u). PDF 633: "aequises" (zoomed 500 dpi);
  a speck over "portent" looks like a circumflex, read "portent".
- Running heads misprinted (not transcribed): "CHAPITRE VII." PDF 473, "CHAPITRE VI." PDF 477.
- Folios misprinted (not transcribed): "495" (PDF 491, for 459), "471" (PDF 493, for 461), "370"
  (PDF 602, for 570).

## Faint marks, read at their sensible reading

- PDF 463, art. 346: upper limit of ∫ in "πQ/2 = ∫ dx Fx cos. qx" very faint; read as 1/0.

- PDF 507 (art. 374) is faint throughout: the exponents −x²/4t, −(x−α)²/4t, the limits ±1/0, and the
  accent of "dernière" read at their sensible readings.

- PDF 511 (art. 376) is faint; the exponent of (j), the exponents of π and t, and the constant
  1/(2³√π³) read at their sensible readings. Two displays run off the right edge of the scan after
  "z + 2q√": "t)" supplied, with UNREADABLE comments.

## For the reviewer

- PDF 462, art. 346: the display Fx = dq Q₁ cos. q₂x + dq Q₂ cos. q x + ...: subscripts barely
  printed; the first q seems to carry 2, the second q no subscript (a gap). Transcribed as seen.

- PDF 499, art. 371: the cosine series prints exponents n₁², n₁², n₁³ (subscripts faint ticks, the
  third superscript a 3) and "cos. u₃" in the third term; transcribed as seen. The sine series below
  reads n₁², n₂², n₃² plainly.

- PDF 500, art. 371: in the display after "qui équivaut à", the first three radicals show only "kt"
  under the bar (no minus visible at 600 dpi), the fourth "√(−kt)"; the sentence after speaks of
  (q ± √(−kt))². Transcribed as seen; a minus may have failed to print.

- PDF 513, 515: the label of the reduced equation is read as an italic y, "(y)", not γ (y/γ is open in
  conventions.md). PDF 514: the surface "z = e^(−x²/4y)/√y" is faint; y read the same way.

- PDF 530, art. 388, (c): the last denominator under the radical prints "h x²" (k expected; zoomed
  500 dpi, the glyph has the shape of h). The display for V has no e: the exponent −√(¼ + h/k x²)
  stands alone above the fraction bar.
- PDF 531, art. 388, (d): the exponent prints "√(h x² + ¼)" with h set high and no denominator; the
  second factor "√(1/x + √(4h/h · 1/r² + 1/r))" — the glyphs have the shapes of h and r where k and x
  (and other powers of x) are expected. Transcribed by shape; a reviewer should look at the photograph.
  In (D) the inner radical prints "2H/Kg x" (no square); in (C) the numerator is faint (read x²).
- PDF 529, art. 388, (A): faint; the leading factor read "bf", the exponent's denominator "4kt".

- PDF 533, art. 389, (γ): the second form "θ = C.D.√g/(2^? √H.√K).x": the superscript of the 2 is a
  single faint figure like a 3 (2^(3/2) is what the first form gives); transcribed 2³.
- PDF 533, (γ): the Greek label is read as γ (upright, no descender tail to the left), against the
  italic y of (y) on PDF 513.

## Conventions applied

- conventions.md "0 / o": the origin as a point ("le point o", "l'origine o", "la ligne m' o m") is the
  letter o; a temperature, a limit or a value is 0.
- Roman-numeral primes as `^{\mathrm{iv}}` (as ch1); Fourier's lower primes (v,, φ,,, f,) as
  `_{\prime}`, `_{\prime\prime}`.

## Inline labelled equations

- PDF 458, art. 343: (a) and (b) are set inside the running line, not as displays; kept inline
  with the label as text, so later references to them cannot be xrefs. Likewise (a) and (b) inside
  the line on PDF 502-503 (art. 372) and PDF 506 (art. 374).

## References to other entries

- xrefs to existing ids: ch1-art-65/66/67/75/76, ch2 (chapitre II, section IX = ch2-sec-9, art. 105),
  ch3 (chapitre III, Chap. III), ch5-art-290/291 and ch5-eq-e.
- XREF comments (targets not yet transcribed): ch3 art. 223, 226, 233, 234 and its equation (Π),
  pages 238, 242, 256-258; ch3 Section III; ch4 page 272; ch6 art. 308 (pages 372-373) and art. 311
  (page 380).
- "chap. VII, page 441" (PDF 544): page 441 is in ch. IX itself; linked to ch9-art-354 (see above).

## Not settled / for a person

- The y/γ question (conventions.md, open): labels (y) on PDF 513, 515, 516, 518-520 read as italic y,
  (γ) on PDF 533 and 545 read as γ; the variable of the surface on PDF 514 read as y.
- The formulas of art. 388 on PDF 530-531 ((c), (d)) and the radicals on PDF 500 (see "For the
  reviewer"): transcribed glyph by glyph; a look at the photograph is advised.
- The display on PDF 462 (subscripts barely printed).

## Displays

Each page's displays were counted against the file as the page was written; 418 `md` in all. Equations
printed inside a line (most short formulas in Fourier's text) stay inline.
