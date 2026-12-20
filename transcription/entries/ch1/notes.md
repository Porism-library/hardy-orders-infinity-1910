# Notes: chapter I, Introduction (printed pp. 1-7, PDF 15-21)

Skill: pdf-to-pretext c704db4. Model: claude-opus-5-5.

## What was done

- Pass 1: read PDF pages 15-21 with the OCR text (`transcription/original.txt`) beside
  them; manifest in `manifest.md`.
- Pass 2: `source/entries/ch1.ptx`. Prose from the OCR checked line by line against the
  page images. All mathematics read from the image, with 300-dpi zooms of every dense
  place (`zoom/`). Articles §§ 1-5 are `section`s with empty titles (`ch1-art-1` ...
  `ch1-art-5`). Page comments at every printed page. Three footnotes, one figure.
- Fig. 1 cropped by hand from PDF 17 to `assets/ch1-figure-1.{pdf,svg}` (box 214 123 101
  154 points; drawing only, the caption "Fig. 1." is left out of the crop). The crop was
  checked by eye: nothing cut off, no neighbouring text. The `assets/` directory did not
  exist, so I wrote a placeholder `assets/ch1-figure-1.svg` first, and the crop then
  replaced it.
- One macro added to `source/main.ptx`:
  `\newcommand{\asymplim}{\mathrel{\genfrac{}{}{0.4pt}{1}{\smile}{\frown}}}`.
- Pass 3: `validate.sh .` is clean, and every reference has its target. Not built (left
  to the worker and the reviewer).

## Unreadable

Nothing.

## What looks wrong in the original

- p. 1 (PDF 15), last lines of § 1: "and tbat x/(log x)". The h has lost its arch and
  reads b.  **Decided by the reviewer** (book convention, `transcription/conventions.md`):
  a damaged letter, not a misprint; corrected to "that".
- p. 6 (PDF 20), line 5: "in equalities which (like the third above)". There is a clear
  space between the words, though "inequalities" is meant. Kept as printed (reviewer agreed).

## Judgments for the reviewer

1. **The ≍ with a bar** (ratio tends to a limit; pp. 2, 3, 4, 7 = PDF 16, 17, 18, 21).
   Unicode and LaTeX have no such sign, so I built it as `\asymplim`: a smile over a rule
   over a frown, made with `\genfrac`. **It has not been seen rendered.** Check it in the
   HTML and PDF builds, and make sure it cannot be confused with `\asymp`. If it renders
   badly, change the macro and nothing else; the macro is meant for the whole book
   (chapter II and later entries use the same sign).
2. **Curly ≻ / ≺ with a bar beneath** (pp. 3, 4, 6). Set as `\succcurlyeq` /
   `\preccurlyeq`. In the print the bar is straight and parallel to the lower stroke,
   where in ≽ it follows the curve. This is a difference of typography.
3. **φ** is set as `\phi`, which matches the print's closed, stroked phi. The survey calls
   it "open, curly", but the images show the stroked form. **ε** (p. 6, 7) is lunate:
   `\epsilon`.
4. **√(...)**, a radical followed by parentheses (p. 3 and p. 7), is set as `\surd(...)`,
   which keeps the printed form, not `\sqrt{}`. The "√(x)" in "√(x+a) − √(x)" (p. 7) does
   have parentheses in the print, and I kept them.
5. **p. 7 (PDF 21), the relation n! = n^{n^{1+ε}} = n^{n(1+ε)}**. In the second exponent
   the "1" looks like a capital I, probably a 1 whose flag is broken. I set it as 1. Please
   check it on the image.
6. **Small type**: the paragraph "Suppose, for example, ..." with Fig. 1 beside it (p. 3)
   and the closing list of relations "In order to become familiar ..." (p. 7) are set in
   smaller type. I kept them as plain paragraphs, with a comment, rather than add a block
   that would print a word ("Remark") the book does not print.
7. **"(V. § 3)"** (p. 3): printed "v. § 3" in small capitals, which I set as "V. § 3",
   with an XREF comment pointing to chapter V, § 3. "§ 2" (p. 3) and "§ 3" (p. 4) inside
   this chapter are `xref`s, so PreTeXt prints them as "Section 1.2" and "Section 1.3".
8. **Numbering**: the book's publication file numbers the articles 1.1-1.5 and the figure
   Figure 1.1. The printed numbers (1.-5., Fig. 1) are in comments. Fig. 1's caption is
   empty, because the print has no caption text beyond "Fig. 1.".
9. **Fig. 1** is set after the small-type paragraph it stands beside, at 35% width (crop
   101 pt / text block about 290 pt).
10. **The list of theorems on p. 4** is one `md` with left-aligned rows (`\amp` at the start
    of each), "If" and "then" in `\text`. The spacing is approximate.
11. **The list of relations on p. 7** is one centred `md` with one `mrow` per printed line.
    The spacing within a line is approximate.
12. **Single quotation marks** in the text are `q` throughout. Where the print has the
    punctuation inside the quotes ("'large,'", "'nearly equal to a,'", "'calculus of
    infinities.'"), it stays inside.
13. The chapter's end: I stopped after the integrals on p. 7, immediately before the
    heading "II. Scales of infinity in general." The running head of p. 7 already reads
    SCALES OF INFINITY IN GENERAL. It was left out, as all running heads were.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- `\asymplim` renamed to the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build), used in all 12 places; the macro line in `source/main.ptx` is the book's.
- Italic e.g., i.e., et seq. changed from `em` to `<foreign xml:lang="la">` (8).
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: V. § 3. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 17, Fig. 1 description: the staircase f never falls. P3 → P4 rises gently; the old text said "down to P4".
- PDF 16: the defined term *increase* is now `term`, not `em`.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- PDF 17: the small type runs from "Suppose, for example" to the end of § 2, so it includes "Later on …". The comment now says so, in the conventions' form, and `<!-- End of small type -->` closes it.
- PDF 21: the small-type comment is now in the conventions' form.
- Quotations are `sq`, since the book's quotation marks are single (new convention).
