# Notes: Discours préliminaire (entry `discours`, pp. i–xxii, PDF 11–32)

## What was done

- Pass 1: read all 22 page images beside the OCR (`./scan pagetext 11 32`); manifest in
  `manifest.md`. The entry is continuous prose: no divisions, no mathematics, no displays
  (0 on every page), no footnotes, figures or tables.
- Pass 2: `source/entries/discours.ptx`, a `preface` of 47 paragraphs, words checked
  sentence by sentence against the page images, doubtful marks zoomed (zooms in `zoom/`).
  A page comment `<!-- page N (PDF M) -->` (lower-case roman numerals) where each printed
  page begins. Running heads, page numbers and signature marks (a, a., b, b., c, c.) left
  out. No macros added; `main.ptx` not touched.
- Pass 3: `./scan validate` is clean; every reference has its target.

OCR errors corrected from the image (not printer's errors): e.g. "philosophic",
"plusicurs", "Îles", "Fair", "condure", "üons", "Go mètres" (60), "elimats", "j'at",
"obiets", "inatique", "ÿ", "dü", "t@s", "lctude", "l'uilibre", "phénoments", "l'nperfection",
"rmprimé", "lhittéra-lement", "IIT"/"IT" (III), "4nabse des ira-vaux", "Ja", "Mecanique",
"miathé-matique"; dropped circumflexes and apostrophes ("connait", "na pas", "séchappe")
restored where the page shows them.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 20 (p. x): "que jai résolues": no apostrophe, confirmed at 600 dpi (zoom
  `p20-jai2`); should be "j'ai".
- PDF 26–27 (pp. xvi–xvii): p. xvi ends "le com-", p. xvii begins "le complément": "le com"
  is set twice across the page turn. Transcribed as "le com- le complément".
- PDF 28 (p. xviii): "la section II du chapitre III" (small capitals, zoom `p28-chap`).
  In this book the distribution between disjoint masses is Section II of Chapter IV
  ("De la communication de la chaleur entre des masses disjointes", PDF 315). Kept as
  printed, with `<!-- XREF: ch4, Section II (probably ...), ch4-sec-2 -->`; no `xref` was
  made, since the printed label names Chapter III. A reviewer should decide whether the
  link goes to `ch4-sec-2`.
- PDF 30 (p. xx): "Quand aux équations" for "Quant aux" (zoom `p30-quand`).

## Faint or broken marks (kept at the sensible reading, with a comment)

- Commas whose tails are lost, printed like full stops before a lower-case word: PDF 13
  ("chaleur, il suffit"), 14 ("monde, et l'on", zoom `p14-monde`), 15 ("climats, est",
  `p15-climats`), 25 ("univers, et rendre", `p25-univers`), 31 ("céleste, à qui",
  `p31-celeste`). Also PDF 19 "soleil, n'y a-t-il" (no comment; the comma is visible).
- PDF 16: faint comma in "fluide, aussi rare" (`p16-fluide`).
- PDF 17: speck between "elle" and "concourt" (OCR "elle-concourt"): not a hyphen.
- PDF 24: stray mark after "clarté" before the semicolon: not transcribed.
- Ink blots over letters: PDF 19 "très", 20 "en", 21 "équilibre", 22 "exigeait"; the
  words are certain.

## Judgments for the reviewer

- Hyphens at line ends: "très-" compounds kept hyphenated (the entry prints "très-petit",
  "très-peu", "très-inégalement", "très-important" mid-line): "très-rare" (PDF 16),
  "très-composés" (PDF 32). "Non-seulement" (PDF 23, "Non-" at the line end) and
  "nous-mêmes" (PDF 27, "nous-" at the line end) kept hyphenated as compounds; neither
  occurs mid-line in the entry. "au-dessous" (PDF 18, "au-des-/sous"). All other line-end
  hyphens joined.
- Spellings of the time kept: "long-temps", "déja", "encor", "subséquens", "coëfficients",
  "toute entière", "A quel caractère" (capital A without accent, PDF 18), "Ciel" (PDF 31).
- French spaces before ":", ";", "?" are not kept (the sibling entries do the same).
- The Latin quotation of Newton (PDF 12, italic) is `foreign xml:lang="la"` rather than
  `em`, as ch1 does for its epigraph.
- Italic phrases on PDF 14 ("contenir", "de la recevoir, ou de la transmettre",
  "conduire") and PDF 19 ("la température du ciel", "la température de l'espace") are `em`.
- `pubtitle`: "Annales de chimie et de physique" (PDF 29, printed roman), "Société
  d'Arcueil", "Annales de Chimie et de Physique", "Analyse des travaux de l'Académie des
  Sciences" (PDF 30, italic), "Mécanique céleste" (PDF 31, italic), "Connaissance des
  temps" (PDF 31, roman). "le bulletin des Sciences" (PDF 28, 29), printed in roman with a
  lower-case b as a description, is left as plain words; a reviewer may prefer
  `pubtitle`.
- "1°, 2°, 3°" (PDF 26) written `1<degree/>` etc., as PreTeXt's validation asks for the
  degree sign.
- No byline: the survey gives no authors for this entry and the page prints none.

## Renumbered divisions

None.

## Conventions to add

- Ordinal "1°, 2°, 3°" in prose: `1<degree/>`.
- Colons and other high punctuation: no space before them (as ch1 already does).
