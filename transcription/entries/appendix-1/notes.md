# Notes: Appendix I, General bibliography (PDF 61-62, printed 47-48)

## What was done

- Read the OCR (`./scan pagetext 61 62`) and the two page images, then checked every line
  against 256-dpi zooms (zoom/p61a, p61b, p61c, p62a).
- Wrote `source/entries/appendix-1.ptx`: page comments for p. 47 (PDF 61) and p. 48 (PDF 62),
  an introductory paragraph with an unmarked list of the nine Du Bois-Reymond memoirs, and a
  "See also" paragraph with an unmarked list of the other eleven entries.
- No macros added to `main.ptx`. No figures. No xml:ids added beyond the appendix's own.
- `./scan validate`: clean; every reference has its target.

## Word-coverage check (second pass)

The automatic check reported low prose coverage on PDF 62 (32%). Re-checked the OCR and a
fresh zoom (zoom/p62top): Appendix I takes only the first six lines of PDF 62 (Pincherle and
the three Borel entries, ending "croissance."). The rest of the page is the heading and
opening of Appendix II (and its footnote), which belongs to the `appendix-2` job and is
left out under rule 1. Every word of Appendix I on PDF 61 and PDF 62 is in the
transcription; nothing was missing, so the content is unchanged.

## OCR errors corrected (read on the image)

Small-capital names ("Du Bots-REYmMonp", "Prinasaem", "Hapamarp", "Prncnerte", "Boret");
"S." read as "8." in many page references; "infinitiére/infinitire/infinitére" for
"infinitäre"; "Auflésung"; "iiber" for "über"; "Infinitarcalciils" for "Infinitärcalcüls";
"Bd. 18" for "Bd. 13" (Notiz über Convergenz von Integralen, PDF 61); "8. 868" for "S. 363";
"Hath. Annalen"; "Miinchener"; "caractéres"; "&" for "à"; "Aleune" for "Alcune";
"Lecons/Legons" for "Leçons"; "entiéres".

## Looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 61: "derivées" (no accent on the first e).
- PDF 61: "Ueber Integration und Differentiation infinitären Relationen".
- PDF 62: "d' infinito" with a space after the apostrophe.

## Judgments for the reviewer

1. **Structure** (PDF 61-62). The bibliography is prose-like, unlabelled, and not cited by key
   anywhere, so it is two `ul marker=""` lists inside `p`s rather than `references`/`biblio`
   (which would add numbers and PreTeXt's own field order). The original's layout (first-line
   indent for the Du Bois-Reymond titles, hanging indent for the "See also" entries) is
   typography and not reproduced.
2. **Repeated-author rule** (PDF 61, three Pringsheim entries; PDF 62, two Borel entries): the
   long rule (about two ems) is written `<mdash/><mdash/>`, with a comment naming the author.
3. **Page ranges** "pp. 111—122", "pp. 1—50" (PDF 62): printed with a long dash; written
   with `<ndash/>`, the standard range dash.
4. **Space before a colon** ("tract are :", "Satz :", "Pringsheim :", "Pincherle :",
   "Borel :", PDF 61-62): period typography, not kept.
5. **Small capitals** for author names (PDF 61-62): transcribed in ordinary case.
6. **Italics**: journal names and Borel's book titles as `pubtitle`; "Anhang:" as `em`;
   "ibid." as `foreign xml:lang="la"`. The paper titles are roman in the original and are
   left unmarked (not `foreign`, which would italicise them).
7. **Formula** (PDF 61): `\lim f'(x) = \lim f(x)/x`, as printed (solidus form).

## Conventions to add

- Repeated-author rule in bibliographies: `<mdash/><mdash/>`.
- Page ranges printed with a long dash: `<ndash/>`.
- Space before ":" (and ";", "?") in English text: dropped as typography.
- Journal and book titles in bibliographic references: `pubtitle`; "ibid.": `foreign xml:lang="la"`.
