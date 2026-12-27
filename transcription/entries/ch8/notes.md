# Notes: ch8, Chapitre VIII. Du mouvement de la chaleur dans un cube solide

Printed pages 411-424, PDF 443-456. Articles 333-341. Transcribed with the scan-to-pretext skill
(skill 019af3b), one entry, by claude-opus-5-5.

## What was done

- Pass 1: read the OCR (`./scan pagetext 443 456`) and every page image; manifest in
  `manifest.md`. No sections, no figures, no footnotes, no theorem-like blocks.
- Pass 2: `source/entries/ch8.ptx`. The words come from the OCR, checked against the page images.
  Every formula was read from zooms (300-800 dpi for the dense displays on PDF 445-447 and 451).
  Each article is a `section` with an empty title, `ch8-art-N`. A comment marks the start of
  each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target. The file has
  27 `md` displays, the number counted on the pages (443: 1, 444: 2, 445: 3, 446: 3, 447: 4,
  448: 6, 449: 1, 451: 3, 452: 1, 453: 2, 455: 1). I did not build HTML or PDF.
- No macros added to `main.ptx`, and no figures cropped (the chapter has none).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| article 333 | 8.1 | `ch8-art-333` |
| article 334 | 8.2 | `ch8-art-334` |
| article 335 | 8.3 | `ch8-art-335` |
| article 336 | 8.4 | `ch8-art-336` |
| article 337 | 8.5 | `ch8-art-337` |
| article 338 | 8.6 | `ch8-art-338` |
| article 339 | 8.7 | `ch8-art-339` |
| article 340 | 8.8 | `ch8-art-340` |
| article 341 | 8.9 | `ch8-art-341` |

(Chapter VIII has no sections, so its articles are `section`s, where ch1 and ch2 put theirs in
`subsection`s.)

## References

- PDF 443, "(section IV du chapitre II, page 119)": page 119 (PDF 151) begins ch2's Section V,
  the cube (`ch2-sec-5`). In ch2, Section IV is the infinite prism. The words "page 119" are
  linked to `ch2-sec-5`, and "section IV" is left as printed, with a comment.
- PDF 444/445, "art. (321)" and PDF 446, "art. (325)": `<!-- XREF: ch7, art. 321 -->` and
  `<!-- XREF: ch7, art. 325 -->`, because ch7 is not transcribed yet. (The construction meant is
  probably the one in ch7, art. 328, fig. 15, but the page prints 321.)
- PDF 455, "sect. VIII du chap. I, art. 100, p. 95": `xref`s to `ch1-sec-8`, `ch1`,
  `ch1-art-100`, `ch1-art-100` (art. 100 begins on p. 95).
- (a) and (b): `xref text="custom"` to `ch8-eq-a` and `ch8-eq-b`.

## Kept as printed (checked on zooms; they look wrong in the original)

- PDF 444: in the first line of the display after "La première des équations (b) donne", the
  coefficient is k/K where the next line has h/K. The factor e^{-mt} stands only on the first
  term, and "cos py" has no period.
- PDF 445, the triple series of art. 335: in the first line the second and third coefficients are
  a with no subscript, and the page leaves no trace of one. In the third line the first exponent
  is −kn₁³t: the superscript is a 3, compared at 800 dpi with the 2 of the first line. The last
  exponent of the third line is −kn²t, with no subscript.
- PDF 446: in the long display, ½ stands only in the first denominator (n₂a(…), n₃a(…) have no
  ½). In the next display the second term reads "cos. n x₂", with the subscript under x.
- PDF 447: every denominator ends with a second a (n₁aμ₁a). In the third factor, the second
  exponent has n with no subscript.
- PDF 448: the surface conditions print k/K, k/K, h/K (the first two have k). The next line has
  h/K throughout.
- PDF 449: in the first-term display, the third cosine is "cos. n z", with no subscript.
- PDF 450: "la fraction e^{-3kn₁²}" has no t.
- PDF 451: "ε tang. ε = ha/V", where the denominator is a V (650 dpi, no upright stem of a K). In
  "μ est égale à ½(1 − sin.2ε/2ε)" the sign is minus, though the other formulas for μ have plus.
  "+ etc" without a period ends the ∛V display.
- PDF 452: "∛v" has a small v, where the mean temperature is V.
- PDF 453: "e^{-3h/a}" (twice) has no t. The page prints "franction" for "fraction" (zoomed).
  The last exponent prints kπ/a² with no square on π (800 dpi).
- PDF 455: "que nx devienne nulle" is kept as printed.
- PDF 444: "le côté est désigné par a", although a is used as the half-side later. Kept, as printed.
- Spellings of the time, as printed: "résoud" (449), "differentiant" without the accent (449),
  "différent" for "diffèrent" (450), "rapport a" without the grave accent (450, comment),
  "Proposons nous" (452), "assujétir" (454), "quarrés" and "carré" (454).

## Judgments for a reviewer

1. **Subscript i or 1** (PDF 446, 448). The subscript in "cos. n,x" (446), in "μ, la quantité
   ½(1 + sin. 2n,a / 2n,a)" (446), and in "la valeur de μ, est ½(1 + sin. 2n,a/2n,a)" (448) is a
   small stroke. In one place on each page it has a dot (the numerator on 446, the denominator on
   448). So I read i throughout (`n_i`, `\mu_i`): a general index, which fits the definition, and
   the text itself speaks of "l'indice i" on PDF 451. If a reviewer reads the old-style 1 instead,
   change `_i` to `_1` in these five places.
2. **The exponents of the 2∛V display, PDF 451.** Read at 800 dpi:
   - first term: e^{−k ε₁/a² t}, a single mark after ε, read as the subscript 1, with no square;
   - second term: e^{−k ε₂/a² t}, likewise;
   - third term: e^{−k ε₂²/a² t ε₃}, a mid-height 2 with a raised mark above it (read as the
     square), and a small ε₃ after t, apparently displaced type.

   The mathematics wants ε_i²/a² t in each exponent. The page prints a single mark where a
   subscript and a square are both needed, so the first two may be meant as squares. Please check
   them on the scan. The third term's numerator "sin. 2ε" has no subscript, as printed.
3. **Missing subscripts** (PDF 445, 447, 449): kept as printed (no subscript) wherever the page
   shows none, even where the gap suggests a lost sort. Only the PDF 455 blot is supplied.
4. **PDF 455, exponent of v = e^{−3K/C.D ·}**: an ink blot stands where t should be. I supplied t,
   with an UNREADABLE comment, because the next sentence says "quel que soit le temps t".
5. **Stray apostrophes before k** (PDF 447 in "= 'k d²Y/dy²" and "= 'k d²X/dx²", PDF 448 in
   "du/dt = 'k" and in each exponent of φ(x,t)): marks with no meaning, not transcribed, with
   comments.
6. **PDF 448, "n₁; n₂, n₃"**: the first comma looks like a semicolon (a speck). Read as a comma,
   with a comment.
7. **PDF 450, "comme les termes"**: the tightly set line looks like "ccmme les ternes" (worn
   letters). Read as the words, with a comment.
8. **PDF 445, "employée"**: the accent on the second e is not visible. Kept as "employée", with a
   comment.
9. **The circumference c** (PDF 455) is set in roman type in ½c and ¼c, and in italic in
   "c étant". It is written `c` throughout.
10. **Greek letters**: ε (small, below x-height, two stacked curves) and μ are certain on every
    page. No y/γ or x/α question arises in this chapter: x, y, z are always coordinates.

## Conventions to add

- Ordinals "1°", "2°" (PDF 454) are written `1<degree/>`. Validation warns against the Unicode
  degree sign in text.
- `\text{tang.}` for the tangent and `\text{etc.}` inside formulas (no precedent in ch1 or ch2).
- Chapters with no sections (VI-VIII): articles are `section`s with `<title/>`, `chN-art-M`.
- Lines set as displays that hold words ("ou ∓ n tang. nx + …", "… est égale à …", "… ces
  valeurs sont … et …") are `md` with `\text{…}`.
