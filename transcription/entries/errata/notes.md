# Notes: errata (Errata), pp. [638]–639, PDF 670–671

## What was done
- Read both pages against `./scan pagetext 670 671`. Zoomed every correction line (300 dpi), and every small symbol, superscript and doubtful word at 600 dpi (zooms in `zoom/`).
- Wrote `source/entries/errata.ptx`: one `<p>` per correction, page comments `page [638] (PDF 670)` and `page 639 (PDF 671)`. No macros added, no figures, no displays (neither page sets a formula on its own line).
- Page references are `xref`s with `text="custom"` to the article in which the cited page falls, found from the page comments of the chapter files (PDF = page + 32). Article numbers the errata print are also `xref`s. Words quoted from the text being corrected (*art.* 220, *fig.* 15, *fig.* 28, (fig. VIII)) are left as words, not links.
- `./scan validate`: clean; every reference has its target.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)
- PDF 670, P. 105 line: "au au lieu de", "au" doubled.
- PDF 670, "Dernière lig. du même art.": *et divisant le produit pas* λ². "pas" confirmed at 600 dpi; should be "par".
- PDF 670, "P. 434, à la fin de l'art. 351": confirmed "351" on a zoom. But page 434 holds the end of art. 349 (whose last formula, πv/2 = e^{−ht}∫dq.cos qx/(1+q²), is where a factor e^{−q²Kt} would go), and art. 351 begins on p. 435. Probably for art. 349. I linked "P. 434" to ch9-art-349 and "art. 351" to ch9-art-351 as printed. **Reviewer: check.**
- PDF 670, "Et art. 351, lig. 10: au lieu de Fx, lire −Fr": the last letter is clearly r at 600 dpi; probably for −Fx (ch9 l. 409, "a pour valeur Fx").

## Faint marks read at their sensible reading (comments in the file)
- PDF 670, exponent in e^{−q²Kt}: the 2 is small and faint.
- PDF 671, q^{2n}: the 2 is broken (looks like "?"); p. 467 of the text prints q^{2n}.
- PDF 671, P. 514: the first fraction's bar is broken; exponents t³ and t⁶ faint.
- PDF 671, P. 515: "lire v" followed by a faint low mark, read as v_′ (the lower prime ch9 uses on p. 515, l. 3: "∫dx∫dx v_′"). No comma written after it. **Reviewer: check** — the alternative is a plain "v," with a comma, which would make the correction say nothing.
- PDF 671, P. 518: the first fraction d²/dx² has no visible bar (worn); the dot before φ is faint. Both dots written `\cdot`, as ch9 writes d²/dx²·φ.
- PDF 671, "facilement": the f is worn and looks like a t (OCR "tacilement").

## Judgments
- Italic "lire" (P. 95, 105, 111, 174, and "Et lig. 6 de l'art. 222") is `<em>`; the other lines print "lire" in roman.
- "Page" in small capitals at the start (PDF 670) is written "Page".
- No space before the colons, as the other entries write them.
- P. 343: `n\,o\,n` and `o` with the letter o, following ch5's text ("l'origine o", "n o n").
- P. 392: the sign "+" is written `<m>+</m>`.
- α on P. 105 read as Greek alpha by its shape (convention x/α).
- P. 237 (lig. 2) linked to art. 221 (page 237 opens in art. 221, art. 222 begins lower on it); P. 435 to art. 350; P. 549 to art. 416; P. 589 to art. 428. These come from line positions in the chapter files, not from the errata.

## Renumbered divisions
None.

## Conventions to add
- An errata line's page reference is linked to the article in which the page falls (with `text="custom"`), its printed words kept.
