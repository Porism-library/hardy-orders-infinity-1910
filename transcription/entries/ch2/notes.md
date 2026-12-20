# Notes: chapter II, Scales of infinity in general

Job `hardy-orders-infinity-1910/ch2`; skill pdf-to-pretext c704db4.
Printed pages 7-16, PDF pages 21-30.

## What was done

- Pass 1: read the page images of PDF 21-30 beside the Tesseract text layer
  (`transcription/original.txt`); wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx`.  Prose from the OCR checked line by line against
  the page images.  Every formula read from the image, zoomed to 300 dpi
  (`transcription/entries/ch2/zoom/`).  Cropped the three figures into
  `assets/ch2-figure-1` to `-3` (`.pdf` and `.svg`), and wrote a list of them in
  `assets/ch2-figures.txt`.  (That small text file exists because `assets/` did not exist
  and could be created only by writing a file allowed inside it.  It can be deleted.)
- Pass 3: `validate` is clean, and every reference has its target.  Nothing was added to
  `source/main.ptx`: no macros were needed.

## Contents of the entry

10 sections (§§ 1-10), 6 theorems, 3 numbered equations, 3 figures, 10 footnotes, 2
numbered lists of three italic propositions, and page comments for pp. 7-16.

## Judgments a reviewer should check

1. **Small type** (PDF 22, 23, 24-25, 25, 26-27, 29, 29-30).  PreTeXt has no smaller
   type, so these passages are ordinary paragraphs, each run marked by a comment
   `<!-- Small type in the original ... -->`.  The runs are: the paragraph "These scales
   are enumerable scales" (p. 8); the remark on straight lines and the paragraph "The proof
   which precedes" (p. 9); all of §§ 3 and 4 (pp. 10-11); the paragraph "If φ > φ̄" (p.
   11); § 6 from "In the first place" to its end (pp. 12-13); § 8 from "The reader will
   find it instructive" to its end (p. 15); § 9 (i)-(iii) (pp. 15-16).  For § 9 the
   head line "9. Let us consider..." looks like normal type and (i)-(iii) look smaller;
   check this on PDF 29.
2. **Unheaded italic statements as `theorem`** (PDF 24, 25-26, 26).  Poincaré's theorem
   (§ 4), the descending-scale theorem (end of § 5) and Hadamard's three theorems (§ 6)
   are printed as italic statements with no head.  They are `theorem`s, so PreTeXt adds
   "Theorem 2.n", which the original does not print.  The text calls them theorems.
3. **"Theorem of Paul du Bois-Reymond."** (PDF 22): `theorem` with `creator` "Paul du
   Bois-Reymond", so the build prints "Theorem 2.1 (Paul du Bois-Reymond)".
4. **§ 8's propositions 1.-3.** (PDF 28, and in small type on PDF 29) are an `ol` with
   the marker "1.", italic words in `em`, the formulas outside `em`.  The text refers to
   them as "theorem 2" and "the first theorem".  I chose a list over `theorem` blocks to
   keep their printed numbers.  The proofs "(1)", "(2)" are plain paragraphs.
5. **The italic sentence on p. 14** (PDF 28), "if f ≻ φ (F), and F̄ = FF₁, where F₁ is any
   increasing function, then will f ≻ φ (F̄)": italic words in `em` inside the paragraph,
   with the two formulas displayed as printed.
6. **Italic a or α** (PDF 22, 30): the parameter in "(x^a), where a is any positive
   number", "φ^a", "φₙ^a φₙ₊₁^{1−a}" (p. 8) and "φ^{1+a} (a > 0)", "x^{2+a}" (p. 16).
   At 300 dpi the glyph has a round bowl and a tail and is close to α.  I read it as the
   italic a, the same as "a" in "Let a be any number" (p. 14).  The OCR also reads a.
   **Decided by the reviewer, by the glyph:** α.  P. 23 (PDF 37) prints both letters side
   by side in "(a, A, α > 0)": the Latin italic a is a round bowl with a stem (as in the
   italic word "rates" there), α is heavier and hooked at the top left.  The letter on
   pp. 8 and 16 is the hooked form, so it is now `\alpha`.  The a of "Let a be any
   number" and a₁, a₂, … (p. 14) is the round form with a stem, and stays Latin a.
7. **Footnote mark inside a display** (PDF 24): the † follows the display
   "f(x) = Σ(x/n)ⁿ ∼ √(2πx/e) e^{x/e} †." The `fn` stands right after the `md`, in the
   same paragraph.  The period is inside the display.
8. **Radicals.** Inline surds without a vinculum, √φ, √(φₙφₙ₊₁), √x, are written
   `\surd`.  ∛x and ⁿ√x are `{}^3\!\surd x` and `{}^n\!\surd x`.  The large radical
   √((2πx)/e) on p. 10 is `\sqrt{\left(...\right)}`, which adds a vinculum the original
   does not have (a typographic difference).
9. **Relation glyphs.** Slanted ⩾ (pp. 8, 12) is `\geqslant`.  Double-bar ≧ and ≦ (pp. 9,
   11, 14, 15) are `\geqq` and `\leqq`.  ≼ and ≽ on p. 16 are `\preccurlyeq` and
   `\succcurlyeq`.  "Same increase" is `\asymp`.  φ is `\phi`, the closed phi with a
   stroke that the page prints.  The survey calls it "open, curly", but the glyph on these
   pages is the stroked form.  Other entries may choose otherwise; the book should agree
   on one.
10. **Cross-references.**  "§ 2 (i)", "§ 5", "§ 7", "§ 8 (1)", "§ 8 (2)", "§§ 1–6" are
    `§ <xref text="local"/>` plus the printed part label.  "Fig. 2/3/4" are `xref`s to the
    figures, which print as "Figure 2.n".  "(2)" on p. 13 is an `xref` to the equation.
    The reference in the footnote on p. 8 to "VII. § 2 (vi)" (small capitals "vii." in
    the original, set here as "VII.") is written as printed, with
    `<!-- XREF: chapter VII (ch7), § 2 (vi) -->`.
11. **Figure captions.**  The originals have only "FIG. 2." etc., which PreTeXt supplies,
    so the `caption`s are empty and the crops leave the label out.  Fig. 2 and 3 stand
    beside small-type paragraphs in the original; they are placed after those paragraphs.
    Fig. 4 stands beside the small-type paragraphs of § 6; it is placed after the
    paragraph that cites it.  The label of P_{n,p+1} in Fig. 4 is cut off at its right
    edge in the print itself.
12. **"(a)" and "(b)"** in § 2 (i) are printed with italic letters, kept with `em`.  The
    final "n" of (b) prints heavier than its neighbours.  I took this as inking, not bold.

## What looked wrong in the original

- PDF 25 (p. 11): "solving the cquation".  The letter has no bar and reads c.
  **Decided by the reviewer:** a failure of the scan, not a misprint; corrected to
  "equation".
- PDF 26 (p. 12), footnote *: "et scq.", the same e-without-bar.
  **Decided by the reviewer:** corrected to "et seq.", as on PDF 28.
- PDF 27 (p. 13): "so do both the ordinate or the abscissa": kept as printed
  (reviewer agreed).

## Could not settle

Nothing is marked UNREADABLE.  Item 6 above (a or α) was the least sure reading; the reviewer
settled it as α, by the glyph.

## Review of chapter II

The reviewer kept judgments 1-5, 7, 8, 10, 11 and 12 as they are, settled 6 (α, by the glyph),
and asked that the glyph choices of 9 be one choice for the whole book.  Those choices are
now in `transcription/conventions.md`.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 28–29, § 8: the two sets of numbered italic statements 1.–3. are now `theorem`s (`ch2-theorem-8-1`…`-3`, `ch2-theorem-8-small-1`…`-3`), with their printed numbers in Original comments. "the requirement of theorem 2" is now an xref to `ch2-theorem-8-2`.
- The two other italic results inside sentences (§ 7 "More precisely, *if* f ≻ φ (F) …", and § 8 "To these he may add the theorem … that f ≻ φ *involves* …") stay as text. They are woven into the sentence, and cutting them out would rewrite Hardy's prose.
- The eight `§ <xref text="local"/>` references are plain xrefs now, under the renumbering rule.
- *rôle*, *rôles* are now `foreign xml:lang="fr"`.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- PDF 28–29: the six § 8 theorems are titled "1", "2", "3", their printed labels, as the conventions ask for labelled unheaded results.
- PDF 22 and 24: *i.e.* (three places, inside the italic theorems) is `foreign xml:lang="la"`.
