# Notes: Table des matières contenues dans cet ouvrage (entry `table`)

PDF 634-669, printed pages [602]-637. File: `source/entries/table.ptx`. `./scan validate`: clean,
every reference has its target. No HTML or PDF was built (that is for the worker and the reviewer).

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, the survey,
  and the chapter files' article ids.
- OCR text of all 36 pages, every page image read, and zooms (300-600 dpi) of every formula, every
  faint passage, and each doubtful article or page number (`transcription/entries/table/zoom/`).
  The OCR of the "ART." lines and of all mathematics was useless; these were read from the images.
- Structure: the table's chapters are `section`s, its sections `subsection`s. Each group of articles
  is two paragraphs: the centred "Art. ..." line, each number an `xref` (`text="custom"`) to the
  article in the chapter files; and the summary, which opens with the page number from the left-hand
  column, an `xref` to the first article of the group (it is the page where that article begins, as
  the table's own footnote says). "Ibid." in that column is `<em>Ibid.</em>` with no link. The column
  head "Pages", repeated at the top of every page, is not transcribed. A comment at the head of the
  file says all this.
- The footnote on the title (PDF 634) hangs on the first words of the table ("Article 1."), since
  PreTeXt allows no footnote in a title; recorded in a comment.
- Page comments for every printed page, 602 ([602]) to 637.
- Displays: every formula set on its own line is an `md`; counted page by page against the scan
  (PDF 639: 1, 640: 1, 641: 1, 642: 2, 643: 1, 644: 2, 646: 4, 647: 1, 648: 2, 649: 4, 650: 4,
  651: 5, 657: 4, 660: 2, 661: 2, 662: 2, 663: 4, 665: 1 (two labelled equations on one line), 666: 2,
  667: 3, 668: 3). The two labelled equations on one line of PDF 665 ((c), (d)) and the two lines of
  PDF 666 ((e), (f)) are each a display of two `mrow`s with a hand `\tag` per row.
- Internal references: "l'équation générale (E)" (PDF 645), "section III / section II de ce chapitre",
  "(f) de l'article précédent", "(d)", "(c) de l'article 402", "(e)", "(B)" are `xref`s to the
  table's own displays and subsections. Cross-entry references are direct `xref`s to ids already in
  the chapter files (articles 100, 234, 241, 347, 348, 361, 397, 402; ch3-eq-Pi-234; ch9-eq-E-361
  for "(E), page 449").

## Links to articles the body numbers irregularly

- Ch. I (PDF 639-641): the table's 91, 92, 93, 94 link to the body's articles printed 84, 85, 86, 87
  a second time (ids ch1-art-84-2 ... ch1-art-87-2). The table's 100 (p. 95, faint, read 95) links to
  ch1-art-100; the body's second article 100 (ch1-art-100-2, p. 97) is named by no group.
- Ch. I, "Art. 61, 62, 63, 64" (PDF 638): the body has no article 64; "64" is unlinked.
- Ch. VII (PDF 658-659): the table's 324 links to ch7-art-241 (the body prints 241); the table prints
  332 twice, as the body does; the second links to ch7-art-332-2 (p. 409).

## Renumbered divisions

All of the table's divisions take PreTeXt's appendix numbering; no division of the table is cited
elsewhere in the book.

| printed | PreTeXt | xml:id |
|---|---|---|
| Chapitre premier ... Chapitre IX | sections 1-9 of the appendix | table-ch1 ... table-ch9 |
| Section première, II, ... of each chapter | subsections n.1, n.2, ... | table-chN-sec-M |

## What looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 636: no full stop after "plusieurs parties" before "Cet effet".
- PDF 639: title of ch. I, section V, "dens un prisme" (for dans).
- PDF 639: "une surface b" (italic b, at 600 dpi), where the same surface is called σ four lines below.
- PDF 642: "cordonnées" (for coordonnées).
- PDF 643: title of ch. II, section VI, "dans l'intérieur des solide" (for solides).
- PDF 643: "dont la température est o" (an upright o), probably for v.
- PDF 649: theorem of art. 219-221: left member "π/2" without φx; the third integral ends "sin. iα"
  (probably sin. 3α).
- PDF 650: series of art. 222: "sin. x, sin. 4x, sin. 7x, sin. 9x" against coefficients 2/1.3,
  4/3.5, 6/5.7, 8/7.9 (which call for 2x, 4x, 6x, 8x).
- PDF 650: theorem of art. 224: the integrand ends "cos. iα ψ", ψ without its argument.
- PDF 652: ch. IV opens with "ARTICLE I." (for 238) and "ART. 245, 243, 244" (probably 242): both
  misprinted numbers are left unlinked; the page numbers 266 and 272 link to articles 238 and 242
  (article 242 begins on p. 272 in the body).
- PDF 654: "l'équation dv/dx = d²v/dx²" (probably dv/dt).
- PDF 655: "ART. ... 286, 237, 288" (237 for 287; unlinked).
- PDF 661: "vers la ganche" (for gauche).
- PDF 665: equation (c), "d²v/dv²" (probably dy²).
- PDF 666: equation (e) has d²v/dx² in its second term and dz².dy² in its third; (f) has dx⁴ in its
  second term among dz², dz⁶, dz⁸.
- PDF 668: "la variable principale v" (probably x).
- Groups repeat or skip articles, as printed: 114 (PDF 642), 226 (PDF 650) and 383 (PDF 663-664)
  each stand in two groups; 297 (PDF 656) and 345-347 (PDF 660) stand in none.
- Page 523 is printed for two successive groups (art. 403 and 404, PDF 665-666).
- Page numbers were transcribed as printed and checked against the body only where a link depended
  on it (art. 100, 242, 332); e.g. "152" for art. 157 (PDF 645), where the survey puts section IX at
  p. 153, was not checked further.

## Readings a reviewer should check (they change the mathematics)

- PDF 644: the label of the general equation prints "AE)" (opening bracket broken, a mark like A
  before E, at 600 dpi). Read (E), as the next page cites "l'équation générale (E)"; the body
  labels it (A) (art. 142).
- PDF 641 (very faint print): exponents of ω² and of the bracket in h/K = S/l (log ω / λ log e)²
  supplied from the body (art. 110). The separators in "= q. ω² − qω + 1 = 0. et" are read as full
  stops.
- PDF 643: no sign shows between "ax" and "by" in v = A − ax − by − cz; minus supplied (body art. 132).
- PDF 647 (very faint): in π/4 = Σ (−1)^{i+1}/(2i−1) cos.(2i−1.x), the "+1" of the exponent and the
  minus under the bar do not show; supplied (the previous page prints (−1)^{i+1}).
- PDF 649: the end of the last display, "sin. iα", prints as one broken glyph; read iα.
- PDF 662: the label of the equation of art. 234 is printed as a small π, "(π)"; kept, linked to the
  body's (Π) (ch3-eq-Pi-234).
- PDF 667: the lower limit of Σ prints "i = ∞" with a gap; minus supplied.
- PDF 646: the exponent of e in v = Σ a_i e^{−(2i−1)x} cos.(2i−1.y) is faint; read x.

## Faint marks kept at their sensible reading (no question for a person)

- PDF 637: the mark after 42 in "40, 41, 42. 43" looks like a full stop; read as a comma.
- PDF 641: the marks between 106 ... 110 are mixed (comma, semicolon, full stop); read as commas.
- PDF 642: a speck after "= 0;" left out.
- PDF 647: full stop after 180 in "179, 180. 181"; read as a comma.
- PDF 644: the exponents in (m² + n² + p²)^{1/2} are faint; read 2, 2, 2 and 1/2.
- PDF 641, 647: page numbers 95 and 177 faint.
- Unaccented capital E kept in "Equation" (titles of ch. II and its sections), as printed; PDF 644
  prints "Équation" with its accent.

## Conventions to add

- In the analytic table: the page-number column becomes the opening `xref` of each summary paragraph
  (linked to the first article of the group); "Ibid." is `<em>Ibid.</em>` without a link.
- The y/γ rule is unsettled; every y in this entry is a coordinate (x, y, z) and was read as Latin y.
