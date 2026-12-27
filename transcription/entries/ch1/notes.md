# Notes: ch1, Chapitre premier. Introduction (printed pp. 1-98, PDF 33-130)

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers, numbering, figures, macros), the
  survey, the book's conventions, and the porism XSL (articles as `<entry>-art-<n>` divisions;
  uncertain readings as `fn` with `-reading-` in the id).
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page read from the OCR text checked line by line against the 150-dpi page image;
  every formula read from the image and from 270-600-dpi zooms (`zoom/`). Whole entry written in
  `source/entries/ch1.ptx`, with a `<!-- page N (PDF M) -->` comment at each printed page.
- Figures 1 and 2 cropped from Plate I (PDF 673) with `./scan crop`, placed after the paragraph
  that first cites them, empty captions (the plate prints only "Fig. 1", "Fig. 2"), descriptions.
- Pass 3: `./scan validate` clean, every reference has its target.

## Structure

- Chapter > 8 sections > 105 articles (`subsection`, empty title, `ch1-art-N`).
- The epigraph ("Et ignem regunt numeri. PLATO.") is a `blockquote` with `attribution` in the
  chapter's `introduction`: this PreTeXt's schema refused `epigraph` both directly in the chapter
  and inside `introduction`. The book title printed above it on PDF 33 is not transcribed.
- Section headings "SECTION PREMIÈRE.", "SECTION II." ... are in `Original` comments; the italic
  subtitle is the section's `title` (final period dropped).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Section première | 1.1 | `ch1-sec-1` |
| Section II | 1.2 | `ch1-sec-2` |
| Section III | 1.3 | `ch1-sec-3` |
| Section IV | 1.4 | `ch1-sec-4` |
| Section V | 1.5 | `ch1-sec-5` |
| Section VI | 1.6 | `ch1-sec-6` |
| Section VII | 1.7 | `ch1-sec-7` |
| Section VIII | 1.8 | `ch1-sec-8` |

Articles: printed number N is `ch1-art-N` (shown as "§ N" by the porism stylesheets when
`porism.section-number="printed"`), except the repeated labels below.

**Article numbering as printed (reviewer please note):**
- No article 64: 63 (PDF 76) is followed by 65 (PDF 78).
- After 90 (PDF 110) the numbers printed are 84 (PDF 113), 85 (PDF 115), 86 (PDF 116),
  87 (PDF 118), then 95 (PDF 120), 96, 97, 98, 99, 100 (PDF 127), and 100 again (PDF 129).
  Each zoomed and confirmed. The second 84-87 and the second 100 have the ids
  `ch1-art-84-2`, `ch1-art-85-2`, `ch1-art-86-2`, `ch1-art-87-2`, `ch1-art-100-2`. Because those
  ids are not all digits after `-art-`, the stylesheet shows PreTeXt's number for them, not
  "§ 84"; a later entry (e.g. the analytic table) that cites "art. 84"-"87" or "100" must be
  checked against the page to choose between the two.

## Cross-references made

- "article 68" (PDF 87) → `ch1-art-68`; "art. 78" (PDF 96) → `ch1-art-78`; "article 72"
  (PDF 100) → `ch1-art-72`; "article précédent" (PDF 110) → `ch1-art-89`; "article 70" (PDF 121)
  → `ch1-art-70`; "article précédent" (PDF 128) → `ch1-art-99`; "(a)" (PDF 116) → `ch1-eq-a`;
  "fig. 1", "fig. 2" → `ch1-figure-1`, `ch1-figure-2`; "chapitre suivant" (PDF 130) → `ch2`.
- No references to items inside other entries.

## Uncertain readings that change the mathematics (Porism notes in the text, and for the reviewer)

1. **PDF 97, art. 76**: `V = Ae^{+x√(2h/kl)} + Be^{+x√(2h/kl)}`. The first sign is a "+" with a
   broken vertical stroke (600-dpi zoom `zoom/p97-sign.png`); the argument needs "−". Transcribed
   "+", note `ch1-reading-1`. The capital V is as printed.
2. **PDF 107, art. 87**: in the numerator of the long display, the letter after β is an ω with no
   bar (`zoom/p107-varpi4.png`), where the text and the denominator print π (the second heated
   surface). Transcribed ω, note `ch1-reading-2`.

## Glyph judgments (reviewer please check)

- PDF 79-81, 83-84, 89-90, 93-95: the temperature v is printed in a hooked italic form that looks
  like ν (`zoom/p80-v.png`); read as v, since the text defines it as the temperature v. Elsewhere
  (e.g. PDF 74, 115-129) the ordinary italic v.
- PDF 89: "he(a−b)/(he+k)": both e's are worn to the shape of c (`zoom/p89-he.png`); read e
  (the next page names the known quantities h, k, e). Comment in source.
- PDF 120: "deux autres ν et ν'": small upright letters, below x-height like the μ, μ' of the same
  passage (`zoom/p120-nu.png`): read ν (Greek).
- PDF 118, 119, 120, 124, 125: italic w (temperature of μ), clearly a w, not ω (`zoom/p118-w.png`).
  The conventions say no italic w was seen; here it occurs.
- PDF 125: the last term of `w = v' + ... + (dv'/dz) z` is an italic z, not ζ (`zoom/p125-w.png`).
- PDF 112: the subscript of n in the last line of the system is faint; read j as in the line
  above.
- PDF 113: the right end of a line has faded: "HS (b −" and a trace; "m)" supplied
  (UNREADABLE comment).
- PDF 128: the t of `e^{-gt}` in the last display is printed small and worn like an apostrophe;
  read t.
- PDF 76: γ″ has a faint second prime; read γ″.
- PDF 69, 112: superscript "iv" (`a^{\mathrm{iv}}`, `m^{\mathrm{iv}}`, `n^{\mathrm{iv}}`), small roman
  letters (`zoom/p69-aiv2.png`).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 41: "la surperficie".
- PDF 42: "l'équateur..On" (a doubled period, likely a speck): transcribed one period.
- PDF 61: "corps échauffés sons arrêtés" ("sons" for "sont").
- PDF 71: "L'emplo du calcul" (final i missing).
- PDF 62: "des points forts éloignés".
- PDF 76: "gα, gβ, gγ, dδ" (dδ for gδ).
- PDF 79: "les ordonnées de la droite AB, qui joint les extrémités α et β" (AB where αβ is meant;
  PDF 81 prints "ligne droite αβ").
- PDF 81: "la quantité de chaleur envoyé".
- PDF 84: `u − u' = ((b−a)/e)(z − z')`, without the primes of the second solid.
- PDF 91: "dont la valeur est K (a − β)", without the divisor e.
- PDF 89-91: the internal conductivity is printed k (lower case) in art. 71, K elsewhere.
- PDF 103-104: capital S in `σ/S · ge/K` and in the numerator of the final display of art. 84,
  where the other lines have s; lower-case k in `ge/k` of the definition of P (PDF 104).
- PDF 105: "on trouve m − n = α" (for α − n).
- PDF 107: in art. 87, `1/h` in the numerator and `1/k` in the denominator; P uses K, k'.
- PDF 109: `h(n−a) = (k/e)(m−n)` with lower-case k.
- PDF 112: `(KS/e)(n_i − n_{i+1})` and `HS(n_i − n_{i+1})`; text uses primes m′, n′, ... where the
  equations use subscripts.
- PDF 113: "surface fixe entretenue à la température b" (twice), where a is meant.
- PDF 124: the list of coefficients reads `v', dv'/dz, dv'/dy, dv'/dz` (dz for dx in the first).
- PDF 124: `v = f(x,y,z,t)` with lower-case f, after `F(x,y,z,t)`.
- PDF 127: cube side ½π; PDF 128-129: integration limits ±¼π.
- Article numbering (see above).

## Faint marks kept at their sensible reading (no question raised)

- PDF 63 "plüs", "mêmé", PDF 64 "seulé": specks over letters; read plus, même, seule.
- PDF 123 "n'ètie": worn "n'être".

## Conventions to add

- Ordinal numerals 1°, 2°, 3° (superscript o) in text: `1<degree/>` (PreTeXt has no superscript in
  text; a typed ° draws a validation warning).
- The digits 0 and 1 naming temperatures in prose ("la température 0", "désignée par 1") are plain
  text; in formulas `0`, `1`.
- Superscript small roman numerals on letters (a^iv): `a^{\mathrm{iv}}`.
- Vinculum over a difference (σ α−m g): `\overline{\alpha - m}`.
- The epigraph of a chapter: `blockquote` with `attribution` inside `introduction` (the schema
  refuses `epigraph`).
- Spelling kept: "vîtesse", "vîte" (with circumflex), "coëfficient"/"coëfficiens", "quarré"/"carré"
  (both occur), "déja", "élémens" (PDF 33) beside "éléments", "ensorte".
- French space before ":" kept as `<nbsp/>`; spaces before ";" and "," dropped.

## Not done here

No HTML or PDF build (left to the worker and reviewer). Figures not redrawn.
