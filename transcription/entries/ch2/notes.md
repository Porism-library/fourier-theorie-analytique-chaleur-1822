# Notes: ch2, Chapitre II. Équations du mouvement de la chaleur (printed pp. 99-158, PDF 131-190)

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers), the survey, `transcription/conventions.md`,
  the ch1 notes and review (for the book's practice: articles as `subsection` with empty title and
  id `ch2-art-N`, `1<degree/>` for 1°, `<nbsp/>` before ":", Roman-numeral block titles).
- Pass 1: `manifest.md` (divisions, numbered items, figures, table).
- Pass 2: every page read from `./scan pagetext` checked against the 150-dpi page image line by line;
  every formula read from the image and from 280-900-dpi zooms (`zoom/`). Written in
  `source/entries/ch2.ptx` with a `<!-- page N (PDF M) -->` comment at each of the 60 printed pages.
- Figures 3-6 cropped from Plate I (PDF 673) with `./scan crop` (assets `ch2-figure-3` ... `-6`),
  each placed after the paragraph that cites it, empty caption (the plate prints only "Fig. N"),
  with a description. The table of dimensions (PDF 189) is a `table` with a `tabular`.
- Pass 3: `./scan validate` clean; every reference has its target. Displays counted page by page
  against the scan: 75 `md` (90 `mrow`), the same as on the pages. No HTML/PDF build (left to the
  worker and reviewer).

## Structure

- Chapter `ch2` > 9 sections (`ch2-sec-1` ... `ch2-sec-9`) > 62 articles `ch2-art-101` ... `ch2-art-162`.
- Section membership, checked on the images (the survey's table was right on sections, but not on
  the article ranges): I 101-110, II 111-117, III 118-120, IV 121-125, V 126-131, VI 132-145,
  VII 146-154, VIII 155-156, IX 157-162. Art. 154 begins at the foot of PDF 179 (Section VII);
  Section VIII begins with 155 (PDF 181), Section IX with 157 (PDF 184). Article numbers are printed
  consecutively; the OCR's "65", "199", "108", "101", "mn." are misreadings of 123, 133, 158, 161, 153.
- Section headings "SECTION PREMIÈRE." ... are in `Original` comments; the italic subtitle is the
  `title` (final period dropped). Section VI's title keeps the capital of "Chaleur" as printed.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Section première | 2.1 | `ch2-sec-1` |
| Section II | 2.2 | `ch2-sec-2` |
| Section III | 2.3 | `ch2-sec-3` |
| Section IV | 2.4 | `ch2-sec-4` |
| Section V | 2.5 | `ch2-sec-5` |
| Section VI | 2.6 | `ch2-sec-6` |
| Section VII | 2.7 | `ch2-sec-7` |
| Section VIII | 2.8 | `ch2-sec-8` |
| Section IX | 2.9 | `ch2-sec-9` |

Articles: printed number N is `ch2-art-N` throughout (no repeated or missing numbers).

## Theorem-like blocks (Section VI) — reviewer please check the choices

- Théorème I-IV: `theorem` with title "I" ... "IV" (`ch2-theorem-1` ... `-4`); Corollaire I, II:
  `corollary` titled "I", "II"; the two untitled "COROLLAIRE." (art. 138, 141): untitled `corollary`;
  "LEMME." (art. 136): `lemma`. The argument after each statement, with no "Démonstration" printed,
  is plain paragraphs.
- Where the statement ends: Théorème I ends before "v désigne la température ..." (roman); Théorème II
  and the Lemme are the italic paragraph; Théorème III is set in roman, its first paragraph taken as
  the statement; Théorème IV is the roman first sentence plus the italic paragraph and its display
  (PDF 166-167). Corollaire I, II and the corollaries of 138 and 141 are printed in roman with some
  passages in italics: the whole article (138, 141) or the paragraph before "En effet" (134) is the
  block, and the italic passages are `em`. PreTeXt sets the blocks in italics, so the em passages come
  out upright: the original's contrast is kept, inverted.
- Art. 140 (PDF 165): the unheaded proposition "Si dans un solide ... de l'instant." (italic to
  "abaisses;", then roman) is a `proposition` (`ch2-proposition-140`) per the standing rule.
- Art. 135 (definition of the conductivity K) has no heading and is roman: plain paragraph.

## Hand-labelled displays

(b) art. 105 `ch2-eq-b` (PDF 134, set on the text line, label at right, printed "(b.)" kept as
`\tag{b.}`); (c) art. 113 `ch2-eq-c` (PDF 140); (d) art. 128 `ch2-eq-d` (PDF 154; upright "d" in the
label); (a) art. 132 `ch2-eq-a-132` (PDF 156); (A) art. 142 `ch2-eq-A` (PDF 168); (B) art. 147
`ch2-eq-B` (PDF 173); (B) again art. 153 `ch2-eq-B-153` (PDF 179); (a), (b), (c) art. 155
`ch2-eq-a-155`, `-b-155`, `-c-155` (PDF 181-182); (a) art. 156 `ch2-eq-a-156` (PDF 183).
References "(A)", "A et B", "(B)", "(a)" ... are `xref text="custom"` to the nearest preceding display
of that label; "cette équation (B)" in art. 154 points to the (B) of art. 153. "(E)" in art. 161 names
a generic equation and is not displayed: kept as text.

## Cross-references made

- Inside ch2: art. 114, 118, 119, 127, 135, 140, 141, 142, 105 (`ch2-art-N`); théorème III
  (`ch2-theorem-3`); fig. 3-6 (`ch2-figure-3` ... `-6`).
- Into ch1 (its file holds the targets): article 73 (PDF 147) → `ch1-art-73`; art. 98 (PDF 148)
  → `ch1-art-98`; art. 36 (PDF 185) → `ch1-art-36`; "première section du chap. I, art. 11"
  (PDF 186) → `ch1-sec-1`, `ch1`, `ch1-art-11`; art. 68 (PDF 187) → `ch1-art-68`; art. 72 (PDF 188)
  → `ch1-art-72`; art. 76 (PDF 190) → `ch1-art-76`.
- Note: art. 156 (PDF 184) says the sphere equation is "celle de l'art. 114"; in the article
  numbering it is displayed as (c) at the end of art. 113 (PDF 140) and discussed from art. 114.
  Linked to `ch2-art-114` as printed.

## Uncertain readings / supplied marks (reviewer please check)

1. **PDF 136, art. 107**: in `(v₁ + v₃)/v₂ = α^λ + α^{-λ}` the two exponents λ did not print (the page
   shows "α + α⁻", 800-dpi zoom `zoom/p136-c.png`). Supplied from the same expression printed twice
   just below; `UNREADABLE` comment kept.
2. **PDF 161, art. 137**: in `v' = A − a(x+α) − b(y+β) − cz` the vinculum over x+α did not print (the
   group is set high like an exponent, `zoom/p161-a.png`); written `a\overline{x+\alpha}` like the
   line above. Comment in the source.
3. **PDF 167**: the first display (statement of Théorème IV) is very faintly printed; the exponents 2
   are barely visible. Read as the same equation as (A).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 134, 137: lower-case s for the section S ("le volume s dx", "C D s dx", "s/l (log. α^λ)²");
  PDF 190: the quotation of equation (b) prints `hl/(C.D s)` with lower-case s and **no v** after it.
- PDF 141: `φ(X,t). = 0` (a point before "=").
- PDF 143: `K dV/dx + 4V = 0` with an old-style **4** where art. 115 has hV (`zoom/p143-b.png`).
- PDF 145: "exprimeé".
- PDF 154: "le rectangle dx dy, tracé sur un plan perpendiculaire aux x" (the formula has dy dz).
- PDF 156: the point with coordinates x, y, z is called "m" (it is the middle point M); the third
  point is also "m".
- PDF 157: the a of the second "aα" is an upright roman a (set as italic a).
- PDF 162: "C K" with a capital C, then "c K"; "b k" with a lower-case k.
- PDF 164: `−k c ω dt` with lower-case k; PDF 165: "les valeurs des constantes a, b, c" for four
  quantities (A omitted).
- PDF 169: "extétérieure" (exté-/térieure across the line).
- PDF 170 and PDF 183: in `dv/dt = K/C.D (d²v/dz² + d²v/dy² + d²v/dz²)` the first denominator is
  **dz²** (where dx² is meant), confirmed at 850 dpi (`zoom/p170-b.png`, `zoom/p183-e.png`).
- PDF 172: "δx, δy, dz" (dz for δz); lower-case k in −k (w−v)/α ω dt here and in art. 149, 152-153,
  where art. 146 (PDF 171) has K.
- PDF 174: the second term of δv/δε has denominator dx (for dy); "placée au point m" for p;
  "théorème III" then "même théorême" (both spellings occur).
- PDF 177: "arètes".
- PDF 177: in the area of the trapezoid, `½dy(dz/dx dx + dz/dx dx + dz/dy dy)` (as printed).
- PDF 181 (a) and PDF 183 (a): unbalanced brackets as printed (a brace closed by ")}" on PDF 181; a
  parenthesis after "C.D." closed by a brace on PDF 183), set with `\Bigl`/`\Bigr`; the closing
  bracket of each label "(a" is cut off at the page edge (written `\tag{a}`).
- PDF 183: `dv/dx = dv/dr · dr/dv` (dr/dv for dr/dx), confirmed at 800 dpi.
- PDF 186: "les coëfficient c, h, et k" (singular).

## Faint marks kept at their sensible reading (no question raised)

- PDF 133: the exponent of the first dx² in −KS d²v/dx² dx dt is a speck.
- PDF 137: the 2 of the first ω² is faint.
- PDF 139: a dot after the denominator dx inside d(x² dv/dx): left out.
- PDF 148: the z of "dz dy" (twice) is blotted, overprinted: read z.
- PDF 169: "générale." before "puisqu'elles": a comma whose tail did not print, read as a comma.
- PDF 181-182, 188, 190: faint exponents 2, 3 (z² + y² = r², 1 = (dr/dz)² + r d²r/dz², r², c/m³,
  d²v/dx²) read at their evident values.

## Glyph judgments

- γ (PDF 156-157: x+α, y+β, z+γ and cγ): the conventions ask that each y/γ be flagged. These are
  upright, smaller than y, and pair with α, β as increments of x, y, z: read γ. The coordinates y on
  the same pages are italic y.
- w (temperatures of μ, m, ν on PDF 156-157, 161, 164-165, 171-174): italic w hooked like the
  book's italic v, as the conventions describe; ω (round, upright) for the small surface or circle.
- PDF 171-172: the point ν (small upright Greek nu) and the distance α (small upright alpha).
- PDF 164-165: ξ, η, ζ (η is a small "n" with a descender).
- PDF 166, 174, 178: ε (small upright epsilon, below x-height), `\varepsilon`; PDF 166 "point fixe o"
  is the letter o (a point label).
- PDF 141, 143, 150, 169-171: φ, `\varphi`.

## Conventions to add

- Section titles of chapter II follow ch1: "SECTION PREMIÈRE." etc. in `Original` comments, the
  italic subtitle as `title`.
- Theorem-like blocks printed in roman type with some passages in italics: the block holds the
  passage, the italic passages are `em` (PreTeXt then shows them upright inside the italic block).
- Hand labels with a period inside the brackets ("(b.)") kept as `\tag{b.}`.
- Repeated labels within one chapter ((a), (b), (B) occur more than once): ids carry the article
  number (`ch2-eq-a-155`), references go to the nearest preceding display of that label.
- Vinculum (a overline over x − α) as `a\overline{x-\alpha}`, as ch1 does.
- Unbalanced printed brackets kept with `\Bigl`/`\Bigr`.
- Dot leaders in table stubs ("Exposant de dimension de.. ....") as `<ellipsis/>`.

## Not done here

No HTML or PDF build (left to the worker and reviewer). Figures not redrawn: Plate I is so faint
in this scan that Figs. 3 and 5 are almost blank in the crops; their descriptions say what the
text tells and what can be seen.
