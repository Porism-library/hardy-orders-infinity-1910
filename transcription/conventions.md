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
| Latin italic a and α | `a`, `\alpha` | Decided by the reviewer: **a = the glyph with the longer tail that looks more italic; α = the other** (rounder, more upright, a short foot). Reference: p. 42 (PDF 56), "f(x+a)/f(x) = e^{lf(x+a)−lf(x)} = e{a f′(x+α)/f(x+α)}, where 0 < α < a"; p. 23 (PDF 37) prints both in "(a, A, α > 0)". Transcribe by the glyph, even where the context seems to want the other letter. A small superscript that cannot be told apart follows the full-size letter for the same quantity nearby (p. 25, PDF 39: f = x^α(lx)^{α₁}… with Of = α + α₁l₁ + …). |

## Markup

- **Unheaded italic statements are `theorem`s.**  Where the text treats an italic
  statement as a theorem, mark it up as a `theorem`, even though PreTeXt then prints a
  "Theorem n.m" heading the original does not have.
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
- **Cross-references.**  Within an entry, "§ 3" is an `xref`.  To another chapter, it is
  written as printed ("III. § 2", the small-capital numeral as ordinary capitals) with an
  `<!-- XREF: … -->` comment until cross-entry references are settled.
- **Iterated logarithms and exponentials** are plain math italics: `lx`, `llx`, `l_2 f`,
  `l_k x`, `e_2 x`, `e_k x`.
- **Numbers.**  The raised decimal point (2·718, ·9) is written as an ordinary point (2.718,
  .9; a leading point stays without a zero), since `\cdot` would read as multiplication.
  Thousands separators are `{,}` in mathematics and a plain comma in text.  A factorial
  printed "n !" is `n!`.  Ranges ("3—4") are `<ndash/>`; a rule standing for an empty table
  cell is `<mdash/>`.
- **Signatures** (the preface's name, place and date) are plain paragraphs.

## Misprints and scan damage

- A letter that the scan has damaged (an e whose bar has not printed, read as c) is a
  failure of the scan, not a misprint: transcribe the intended word ("equation", not
  "cquation"; "et seq.", not "et scq.").  Keep as printed only what is a real misprint in
  the type, and list it in the notes.
