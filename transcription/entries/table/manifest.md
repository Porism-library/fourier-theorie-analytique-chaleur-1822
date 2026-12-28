# Manifest: Table des matières contenues dans cet ouvrage (entry `table`)

Printed pages 602-637, PDF 634-669 (PDF = page + 32). Root element `appendix`, id `table`.
Begins at the head of PDF 634 ("TABLE / DES MATIÈRES CONTENUES DANS CET OUVRAGE (*)"), ends with
"FIN DE LA TABLE." on PDF 669. The neighbours (ch9 before, errata after) begin and end on their own pages.

## 1. Front matter

No byline, no date. Title printed in capitals over two lines, with a footnote mark (*); the footnote
(PDF 634) explains the layout: each paragraph covers the articles named above it, and the page at
left is where the first of them begins. Page 602 carries no printed number.

## 2. Divisions

The table follows the book's structure. Its chapter headings become `section`s, its section headings
`subsection`s (printed labels kept in `<!-- Original: ... -->` comments):

| printed | element | xml:id |
|---|---|---|
| CHAPITRE PREMIER. Introduction | section | table-ch1 |
| SECTION PREMIÈRE ... VIII (of ch. I) | subsection | table-ch1-sec-1 ... table-ch1-sec-8 |
| CHAPITRE II. Equation du mouvement de la chaleur | section | table-ch2 |
| SECTION PREMIÈRE ... IX | subsection | table-ch2-sec-1 ... table-ch2-sec-9 |
| CHAPITRE III. Propagation de la chaleur dans un solide rectangulaire infini | section | table-ch3 |
| SECTION PREMIÈRE ... VII | subsection | table-ch3-sec-1 ... table-ch3-sec-7 |
| CHAPITRE IV. Du mouvement linéaire et varié de la chaleur dans une armille | section | table-ch4 |
| SECTION PREMIÈRE, II | subsection | table-ch4-sec-1, table-ch4-sec-2 |
| CHAPITRE V. De la propagation de la chaleur dans une sphère solide | section | table-ch5 |
| SECTION PREMIÈRE, II | subsection | table-ch5-sec-1, table-ch5-sec-2 |
| CHAPITRE VI. Du mouvement de la chaleur dans un cylindre solide | section (no subsections) | table-ch6 |
| CHAPITRE VII. Propagation de la chaleur dans un prisme rectangulaire | section (no subsections) | table-ch7 |
| CHAPITRE VIII. Du mouvement de la chaleur dans un cube solide | section (no subsections) | table-ch8 |
| CHAPITRE IX. De la diffusion de la chaleur | section | table-ch9 |
| SECTION PREMIÈRE ... IV | subsection | table-ch9-sec-1 ... table-ch9-sec-4 |

Inside each: pairs of paragraphs, the centred "ART. n, n, ..." line (article numbers as `xref`s to
`chN-art-n`) and the summary paragraph opening with the page number (an `xref` to the first article
of the group, `text="custom"`), or *Ibid.*

## 3. Numbered items

No theorems, figures or tables. Displays with labels printed in the table (hand `\tag`s):

| label | PDF | xml:id |
|---|---|---|
| (E) (printed "AE)") | 644 | table-eq-E-134 |
| (c), (d) | 665 | table-eq-c-402, table-eq-d-402 |
| (e), (f) | 666 | table-eq-e-403, table-eq-f-403 |
| (B) | 667 | table-eq-B-415 |

One more display has an id without a label: table-eq-250 (PDF 651). All other displays are
unlabelled `md`s.

## 4. Numbering

Book numbering. The appendix's sections and subsections take PreTeXt's numbers; the printed chapter
and section labels are in comments (see notes, "Renumbered divisions").

## 5. Macros and notation

Existing `\tang` is used (tang. nX). No macro added. Function names keep their period
(`\sin.\,x`, `\cos.\,x`), as the chapter files write them; "arc. tang." and "sin. vers." are `\text{}`.

## 6. Bibliography

None.

## 7. Figures and tables

None.

## 8. Render risks

`\left\{\begin{array}{l}...\end{array}\right.` (PDF 651); `\tag` in multi-row displays (PDF 665, 666).

## 9. Unreadable

Faint print, figures supplied as the mathematics forces (each with an UNREADABLE comment):
PDF 641 (exponents of ω² and of the bracket), 643 (sign before by), 647 ("+1" of the exponent
and the minus under the bar), 649 ("iα" at the end of the last display), 667 (minus of −∞).

## 10. Looks wrong in the original (kept as printed)

See notes.md, section "What looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a book of 1822).
