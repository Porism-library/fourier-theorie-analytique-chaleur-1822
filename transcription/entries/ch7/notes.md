# Notes: ch7, Chapitre VII. Propagation de la chaleur dans un prisme rectangulaire (printed pp. 395-410, PDF 427-442)

## What was done

- Read the skill (SKILL.md, scans, pitfalls), the survey, `transcription/conventions.md`, and the ch1/ch2
  notes and review, to follow the book's practice: articles as divisions with an empty title and id
  `ch7-art-N`, `1<degree/>` for 1°, `<nbsp/>` before ":", sections renumbered (none here).
- Pass 1: `manifest.md`.
- Pass 2: the OCR text of each page checked line by line against the 150-dpi page image. Every formula
  read from 280-600-dpi zooms (`zoom/`). The whole entry is in `source/entries/ch7.ptx`, with a
  `<!-- page N (PDF M) -->` comment at each of the 16 printed pages. The errata (PDF 670-671) list nothing
  for pp. 395-410.
- Fig. 15 cropped from Plate II (PDF 675) with `./scan crop 675 53 456 235 113 15` →
  `assets/ch7-figure-15.pdf/.svg`. It sits after the paragraph of art. 328 that cites it, with an empty caption
  (the plate prints only "Fig. 15") and a description. The plate is extremely faint.
- One macro added to `source/main.ptx`: `\newcommand{\tang}{\operatorname{tang}}`.
- Pass 3: `./scan validate`: clean, and every reference has its target. I counted the displays page by page
  against the scan, and each page has as many in the file: PDF 427: 1, 428: 2, 429: 3, 430: 4, 431: 3,
  432: 4, 437: 1, 438: 1, 440: 4, 441: 4, 442: 1 (28 `md`); PDF 433-436 and 439 have none. No HTML or PDF
  build (left to the worker and the reviewer).

## Structure

- Chapter `ch7`, no sections, 13 articles as `section` with `<title/>`:
  321, 322, 323, "241", 325, 326, 327, 328, 329, 330, 331, 332, "332" again.
- **Article numbering as printed (reviewer please check):**
  - PDF 430 prints **241.** where the sequence wants 324 (zoomed). Kept as printed: id `ch7-art-241`,
    `<!-- Original: 241. (as printed: the sequence wants 324) -->`. The analytic table may cite this article
    as 324. Its link should then go to `ch7-art-241`.
  - PDF 441 prints **332.** a second time, where the sequence wants 333 (the first 332 is on PDF 439). The
    second has id `ch7-art-332-2`, following ch1's practice for repeated numbers. Because that id is not all
    digits, the stylesheet will show PreTeXt's number for it. A citation of "333" elsewhere (e.g. in the table)
    means this article.

## Renumbered divisions

None. The chapter has no sections. Articles keep their printed numbers in their ids, apart from the
two exceptions above.

## Cross-references made

- "section IV du chapitre II" (PDF 427, twice) → `ch2-sec-4`; "page 119" (PDF 427) → `ch2-art-125`
  (the equation d²v/dx² + d²v/dy² + d²v/dz² = 0 is in art. 125, which begins on p. 119);
  "article 125" (PDF 428) → `ch2-art-125`.
- "article 76, page 65" (PDF 438) → both to `ch1-art-76` (it begins on p. 65).
- "(E)" / "E" (PDF 433 twice, 435 twice) → `ch7-eq-E` (hand tag `\tag{E}` on the last line of the display).
- "fig. 15" (PDF 435) → `ch7-figure-15`.
- Outside the transcribed files: "section II du chapitre III, page 175" (PDF 430) →
  `<!-- XREF: ch3, section II, page 175 (PDF 207), ... -->` (ch3 is not transcribed yet; the article on that page
  should be linked when it is).

## Unreadable / supplied

- PDF 442, last display, fourth line: the base under the radical (7²) is almost gone. 7² is supplied, as the
  factor 1/7 and the pattern of the series require, and an UNREADABLE comment is kept.

## Uncertain readings that may change the mathematics (for the reviewer)

1. **PDF 441**, "ou m (m sin. ml / cos. ml) = h/h": the right-hand side shows h over h, and the bar is not
   visible at 600 dpi (`zoom/p441f.png`). The denominator has the shape of h, not of the k in the
   "= h/k" two lines below. Transcribed `\frac{h}{h}`, with a comment. It is most likely a misprint for h/k.
2. **PDF 437**, the display of art. 330: the radicand of the exponent is faint (`zoom/p437c.png`). Read
   `2n^2`, as in the inline fractions just above (2n₁²), with a comment.
3. **PDF 429**, the big display: several subscripts of n in the right half are worn (`zoom/p429e.png`). They
   are read by the pattern (n₂y, n₁z / n₂y, n₂z / n₂y, n₃z), with a comment.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 427: the second boundary condition prints dv/dy where the condition is for z (`lorsque z = l`).
- PDF 429: "cos. n y" without subscript in the first term of the big display.
- PDF 429: "quelque valeur que onl' puisse donner" (for "que l'on").
- PDF 429: "Or en faisant l = 0" (x is meant).
- PDF 429: the second of "les deux équations" is written in y (b₁ cos. n₁y + ...), not in z.
- PDF 430: article number "241." (for 324).
- PDF 430: "n tang. nl = h/k" (hl/k elsewhere).
- PDF 431: "d'où l'on tire sin. nl/(2nl + sin. 2nl) = ¼ a"; and "∫₀ˡ cos. ny dy = ½a(...) = (1/n) sin. nl"
  as printed.
- PDF 432: in the ε form of the series, each numerator is "cos. ε/l" without y, and the second denominator
  is "2ε₁ + sin. 2ε₂".
- PDF 433: "l'équation précédente E" without parentheses (elsewhere "(E)").
- PDF 435: "si l'on retenait l'extrémité A la température 0" (no "à").
- PDF 436-437: the ratio of temperatures at unit distance is printed e^{−x√(2n₁²)}, with x in the exponent.
- PDF 437: "la première valeur n est incomparablement plus grande que toutes les autres".
- PDF 439: "depuis x = 0 jusqu'à x = l, demi-épaisseur" (z is meant); "depuis x = x jusqu'à x = 1/0".
- PDF 440: ".sin ml" without the abbreviation period in the first display.
- PDF 441: capital K in "K m² sin. ml sin. nl"; the extra factor m in "m (m sin. ml / cos. ml)"; h/h (see above);
  "kn² sin. nl, sin. ml" with a comma; a period, then lower-case "ou".
- PDF 441: article number 332 repeated.
- PDF 441: "on donnera à x et à z des valeurs nulles" (y and z are meant).
- PDF 442: the exponent "−(x/2)·(π/2)" (x/l would be expected); "√(3² + 2²)" in the second line of the
  display (3² + 3² would be expected).

## Faint marks kept at their sensible reading (no question raised)

- PDF 433 "auraît": a speck over the i; read "aurait".
- PDF 434 "celùi": a speck; read "celui".
- PDF 435 "précédənte": a broken e; read "précédente".
- PDF 437 "x. y et z": the mark after x looks like a period; read as a comma.
- PDF 440 "supérieüre ét inférieuré": specks; read "supérieure et inférieure".
- Show-through from the facing page at the right of the last line of art. 329 (PDF 437): not text.

## Glyph judgments

- ε (roots of ε tang. ε = hl/k): the small upright epsilon of the conventions → `\varepsilon`.
- ν (PDF 430-431): small upright Greek letter, clearly distinct from the italic v of the temperature →
  `\nu`.
- ψ (PDF 433-435) → `\psi`. α (PDF 442) → `\alpha`: a small upright alpha with a closed bowl, as the conventions
  describe it.
- No y/γ cases arise: every y in this chapter is the coordinate.
- "4·4" in the left-hand side of (E) (PDF 432): the dot is raised → `4\cdot 4`. Elsewhere the dots of the
  print (".cos.", "m.n", "4.sin.", "4h.a") are kept as periods, since they are on the baseline.

## Conventions to add

- Tangent written "tang." as printed: `\tang.` with the new macro `\tang` = `\operatorname{tang}`; `\sin.`,
  `\cos.` keep their periods (`\cos.\,ny`).
- A word such as "ou" standing at the left of a display line is set as text before the `md`, except inside a
  multi-line display, where it is `\text{ou}`.
- A misnumbered article ("241." for 324) keeps its printed number in its id (`ch7-art-241`), as ch1 does for
  repeated numbers.

## Not done here

No HTML or PDF build (left to the worker and the reviewer). The figure is not redrawn.
