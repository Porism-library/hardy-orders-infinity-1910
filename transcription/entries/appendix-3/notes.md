# Notes: Appendix III, Some numerical illustrations

Printed pages 58-62, PDF pages 72-76.  File: `source/entries/appendix-3.ptx`.

## What was done

- Pass 1: read the five pages and the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading "APPENDIX III. / SOME NUMERICAL
  ILLUSTRATIONS." (p. 58) to the last display on p. 62.  The printer's imprint at the
  foot of p. 62 ("CAMBRIDGE: PRINTED BY JOHN CLAY, ...") and the running heads ("SOME
  NUMERICAL RESULTS") are left out.  Every table cell, exponent and formula was read
  from zooms at 300-1000 dpi, not from the OCR (which garbles nearly all of them).
- Pass 3: `./scan validate` clean; every reference has its target.  No HTML/PDF build
  (left to the worker and reviewer).
- No macros added; no figures (no crops).

## Structure

- The opening paragraph is the appendix's `introduction`; the seven numbered parts
  (1.-7.) are `section`s, with `<!-- Original: N. -->` before each.  PreTeXt will number
  them as sections of a lettered appendix (e.g. C.1-C.7), not 1-7: a numbering difference.
- Section titles: the printed final periods dropped (PreTeXt's practice); "etc." kept in
  titles 1 and 2.  The italic titles' mathematics is in `m`.
- The tables have no number or caption of their own: bare `tabular`s.  Rules drawn as
  outer and column rules plus a rule under the header, approximately as printed.
- Table 4's header is set as three header rows: "Number of terms required to calculate
  the sum correctly to" spanning the four columns; then 2 | 10 | 100 | 1000; then
  "decimal places" spanning.  In the original "2" sits at the level of the first line
  and "decimal places" between the rules under 10 and 100.  Reviewer: check the layout.
- The footnote * on "decimal places" (p. 60) is a `tn` (table note), since PreTeXt
  refuses `fn` inside `tabular`; it prints as a lettered note below the table rather
  than as a starred footnote.
- The lists of series (1)-(16) (p. 60) and (1)-(6) (p. 61) are `ol marker="(1)"` with
  3 and 2 columns; the original's three-per-row layout with (16) centred on its own
  row is approximated.  Each item is `\displaystyle` so that the Σ has its limits above
  and below as printed.  References "(7)", "(8)", "(11)" on p. 61 are `xref`s to the
  items, with the printed text as custom text.
- "Appendix II" (p. 58) is an `xref` to `appendix-2` with custom text "Appendix II", so
  that PreTeXt's lettering of appendices does not change the words.
- § 6 (i)-(v): the labels kept as text at the start of the paragraphs, as printed; the
  two "If ..." paragraphs after (v) are separate paragraphs as printed.

## Conventions to add

(These are the choices this entry made; those the book adopts are now in `transcription/conventions.md`.)

1. **Decimal point.**  The book prints the raised decimal point (2·718, ·9).  Written as
   an ordinary point (2.718, .9), in text and in mathematics, following the rule of the
   plain, standard rendering; `\cdot` would read as multiplication.  Leading points
   without a zero (".9", ".43") kept without the zero.
2. **Thousands separators** in mathematics as `{,}` (`3{,}814{,}260`); in text and plain
   table cells as a plain comma.
3. **Factorial** "n !", "2 !", "19 !" printed with a thin space: written `n!`.
4. **Multiplication dot** in "3 . 5^3" (Machin's formula, p. 61), printed as a spaced low
   dot: written `\cdot`.
5. **Empty table cells** printed as a rule (——): `<mdash/>`.
6. Negative numbers in tables in `m` (`-0.182`) for a true minus sign.

## Looks wrong in the original (kept as printed; each confirmed on the zoomed image)

- p. 59 (PDF 73), table 2: the second column is headed "ex" (italic e and x on the
  baseline, the same size), where e^x or e_1 x is meant.  Kept as `ex`.
- p. 59 (PDF 73), table 3, n = 8: n^n printed "16,827,216" (8^8 = 16,777,216).
- p. 59 (PDF 73), table 3, n = 8: n^{n^n} printed 10^{15,151,345}; the computed exponent
  is about 15,151,336.  Kept.
- p. 59 (PDF 73), table 3, n = 100: 100! printed 9·346 × 10^157 (true 9·333 × 10^157).
- p. 61 (PDF 75): "the number of terms be found it necessary to use" ("be" for "he"),
  confirmed at 600 dpi.
- p. 61 (PDF 75), table 5, series 4, column 10^6: the exponent prints as
  10^{·43×10^0}; 10^{·43×10^6} is expected (the harmonic series).  At 1000 dpi the
  last superscript is an oval like 0, perhaps a damaged 6.  Kept as 0, with a comment
  in the source.  **Reviewer: please look.**
- p. 61 (PDF 75), divergent series (6): ends "+ 1/(4 log 4 log log 4)." with no "+ ...",
  unlike (1)-(5).  Kept.
- p. 62 (PDF 76), § 6 (v): "tben" for "then" (broken h, printed as b), confirmed at
  600 dpi; kept "tben".

## Damaged type read as the letter intended (reviewer check)

- p. 61 (PDF 75), divergent series (1): the second numerator's "1" has lost its flag
  (looks like "l") and "log" in the second denominator prints like "lug".  Transcribed
  "1" and "log": damaged sorts, not other letters.
- p. 62 (PDF 76), § 6 (ii): "The" with a faint e (OCR "Tho"); at 1000 dpi it reads "The".

## Other judgments

- p. 62 (PDF 76): "α Centauri": Greek alpha (`\alpha`), clear on the image.
- Italic "at first", "i.e.", "ibid." (p. 61) as `em`; "Proc. Roy. Soc." as `pubtitle`;
  the citations kept as printed text (no bibliography).
- Table 5, row 6: "60 *to* 70" with italic "to" (`em`), as printed.
- p. 60 footnote: the closing period is inside the single quotes, as printed
  ("... 10^{-m}.'").

## Unreadable

None.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- √2, √3 written `\surd 2`, `\surd 3` (2).
- Italic i.e., ibid. changed from `em` to `<foreign xml:lang="la">` (2).

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 72: the reference to Appendix II is a plain `<xref ref="appendix-2"/>` (PreTeXt prints Appendix B).
- PDF 75 "the number of terms be found" and PDF 76 "tben for x = 100": at 1000 dpi both show a closed b, so they are real misprints (for "he" and "then"). They are kept as printed, with misprint comments.
