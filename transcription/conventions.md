# Conventions for this book (set by the reviewers)

These are the single choices for every entry of *Orders of Infinity*.  They come from the
review of chapter II.  Each entry follows them; anything an entry must decide differently
is raised in its notes for the reviewer rather than changed silently.

## Glyphs

| In the original | Write | Notes |
| --- | --- | --- |
| ≻, ≺ (greater / less increase) | `\succ`, `\prec` | |
| ≍ (same increase) | `\asymp` | |
| ≍ with a bar through the middle (ratio tends to a limit) | `\asympbar` | book macro in `source/main.ptx`: `\mathrel{{\asymp}\mkern-14mu{-}}` (≍ with a minus laid over it, as printed); every entry uses this one name and definition |
| ∼ | `\sim` | |
| ε (lunate, as printed) | `\epsilon` | |
| ≽, ≼ (curly, with a bar beneath) | `\succcurlyeq`, `\preccurlyeq` | |
| slanted ⩾, ⩽ | `\geqslant`, `\leqslant` | |
| double-bar ≧, ≦ | `\geqq`, `\leqq` | |
| φ (as printed in this book, with a stroke) | `\phi` | one form throughout, even where the survey called it "open, curly" |
| ϖ (pi with a bar, π(x) for primes) | `\varpi` | |
| inline surd without a vinculum: √φ, √(φψ), √x | `\surd\phi`, `\surd(\phi\psi)`, `\surd x` | also in exponents, fractions and displays (e^{√x}, 1/√2, √(2π)); this book prints the small surd without a vinculum everywhere, so never `\sqrt{…}` for it |
| ∛x, ⁿ√x | `{}^3\!\surd x`, `{}^n\!\surd x` | |
| large radical over a fraction | `\sqrt{\left(...\right)}` | adds a vinculum the original lacks; accepted |
| Latin italic a and α | `a`, `\alpha` | Decided by the reviewer: **a = the glyph with the longer tail that looks more italic; α = the other** (rounder, more upright, a short foot). Reference: p. 42 (PDF 56), "f(x+a)/f(x) = e^{lf(x+a)−lf(x)} = e{a f′(x+α)/f(x+α)}, where 0 < α < a"; p. 23 (PDF 37) prints both in "(a, A, α > 0)". Transcribe by the glyph, even where the context seems to want the other letter. A small superscript that cannot be told apart follows the full-size letter for the same quantity nearby (p. 25, PDF 39: f = x^α(lx)^{α₁}… with Of = α + α₁l₁ + …). Rulings by the reviewer (2026-12-20) on glyphs the AI reviews disputed: p. 21 (PDF 35) "however large be α … x^α" and p. 55 (PDF 69) n^{αn}, (n!)^α, Γ(αn+1), (1/α) are all the short-tailed α. Ruled by the reviewer (2026-12-20) after comparing a second scan (HathiTrust, Michigan copy): p. 28 (PDF 42) "α − 2ρ + 2 < β < α" and the p. 39 (PDF 53) table's "x^α", "e^{αx^β}" are α; p. 21 (PDF 35) φ^a and p. 57 (PDF 71) x^a, x^{a²} stay a, with comments (the shapes are not decisive). |

## Markup

- **Unheaded italic statements are `theorem`s.**  Where the text treats an italic
  statement as a theorem, mark it up as a `theorem`, even though PreTeXt then prints a
  "Theorem n.m" heading the original does not have.  An italic result woven into a
  sentence (II. § 7 "More precisely, *if* …"; II. § 8 "To these he may add the theorem …")
  may stay in the sentence, at the transcriber's judgment; either way is acceptable.
- **Small type** has no equivalent in PreTeXt.  Set it as ordinary paragraphs and mark
  each run with a comment `<!-- Small type in the original ... -->`.
- **Clarity over exact typography.**  Where reproducing the printed form exactly would
  make the mathematics harder to read, prefer the clear form, and note it.

- **Small type, where its end is not described** in the opening comment, is closed with
  `<!-- End of small type -->`.
- **Unheaded italic results labelled (i), (ii), …** are `theorem`s titled "(i)", "(ii)", …
  (the theorem rule above).
- **Italic unnumbered subheads** inside a section are `paragraphs` with the subhead as title.
- **Latin abbreviations** printed in italic (e.g., i.e., et seq., l.c., ibid.) are
  `<foreign xml:lang="la">`; other foreign phrases are `foreign` with their own language
  (`fr`, `de`).  Titles of books and journals are `pubtitle`; defined terms are `term`.
- **Quotation marks.**  The book's quotation marks are single, so a quotation is `sq`;
  `q` (double marks) is only for a quotation printed inside another one.
- **Labelled unheaded results** printed with a number ("1.", "2.", …) are titled with the
  number without its point ("1", "2", …), like the "(i)", "(ii)" titles.
- **Cross-references (reviewer's rule).**  PreTeXt numbers divisions its own way, so a
  reference must never keep the printed number of a division PreTeXt renumbers.  Every
  reference to a division, anywhere in the book, is an `xref` to its `xml:id`, and PreTeXt
  prints the number it gave it ("II. § 3" → `<xref ref="ch2-art-3"/>`, printed "Section
  2.3"; "IV. §§ 3–4" → `<xref first="ch4-art-3" last="ch4-art-4"/>`; "IV. §§ 2, 5" →
  `<xref ref="ch4-art-2, ch4-art-5"/>`).  Only if the target is not transcribed yet does
  the printed text stay, with `<!-- XREF: … -->` naming the target's `xml:id`.  An xref to
  another entry resolves once that entry is merged.
  Hardy's renumbered divisions:

  | Printed | PreTeXt | `xml:id` |
  | --- | --- | --- |
  | Chapters I–VII | Chapters 1–7 | `ch1` … `ch7` |
  | Chapter k, § n | Section k.n | `chk-art-n` (chapter VII: `ch7-section-n`) |
  | Chapter VII, § 2 (i)–(vi) | Theorems 7.1–7.6 (theorems are numbered within the chapter), titled "(i)"–"(vi)" | `ch7-theorem-2-i` … `ch7-theorem-2-vi` |
  | Appendices I, II, III | Appendices A, B, C | `appendix-1`, `appendix-2`, `appendix-3` |
  | Appendix II, A–E | Sections B.1–B.5 | `appendix-2-section-convergence-divergence`, `-asymptotic-formulae`, `-prime-numbers`, `-integral-functions`, `-power-series` |

  No entry refers to Appendix II's lettered parts.
- **Page references to the original** ("see p. 13 above") keep the printed words as the
  text of an `xref` to what they mean, with `text="custom"` so PreTeXt adds nothing:
  `<xref ref="ch2-fn-p13" text="custom">p. 13</xref>`.  The target gets an `xml:id` with
  its entry's prefix if it has none.  If the target is in an entry not yet transcribed,
  the printed words stay with `<!-- XREF: page N (PDF M), what it points to -->`.
- **Iterated logarithms and exponentials** are plain math italics: `lx`, `llx`, `l_2 f`,
  `l_k x`, `e_2 x`, `e_k x`.
- **Numbers.**  The raised decimal point (2·718, ·9) is written as an ordinary point (2.718,
  .9; a leading point stays without a zero), since `\cdot` would read as multiplication.
  Thousands separators are `{,}` in mathematics and a plain comma in text.  A factorial
  printed "n !" is `n!`.  Ranges ("3—4") are `<ndash/>`; a rule standing for an empty table
  cell is `<mdash/>`.
- **Footnote marks after a formula** go after the punctuation that follows it
  (`<m>…</m>;<fn>…</fn>`), even where the print sets the mark first, so that the mark cannot
  be read as an exponent.
- **Signatures** (the preface's name, place and date) are plain paragraphs.

## Misprints and scan damage

- A letter that the scan has damaged (an e whose bar has not printed, read as c) is a
  failure of the scan, not a misprint: transcribe the intended word ("equation", not
  "cquation"; "et seq.", not "et scq.").  A real misprint in the type is another matter: see
  "Corrected misprints" below.

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
