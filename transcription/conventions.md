# Conventions for this book (set by the reviewers)

These are the single choices for every entry of *Orders of Infinity*.  They come from the
review of chapter II.  Each entry follows them; anything an entry must decide differently
is raised in its notes for the reviewer rather than changed silently.

## Glyphs

| In the original | Write | Notes |
| --- | --- | --- |
| ≻, ≺ (greater / less increase) | `\succ`, `\prec` | |
| ≍ (same increase) | `\asymp` | |
| ≽, ≼ (curly, with a bar beneath) | `\succcurlyeq`, `\preccurlyeq` | |
| slanted ⩾, ⩽ | `\geqslant`, `\leqslant` | |
| double-bar ≧, ≦ | `\geqq`, `\leqq` | |
| φ (as printed in this book, with a stroke) | `\phi` | one form throughout, even where the survey called it "open, curly" |
| ϖ (pi with a bar, π(x) for primes) | `\varpi` | |
| inline surd without a vinculum: √φ, √(φψ), √x | `\surd\phi`, `\surd(\phi\psi)`, `\surd x` | |
| ∛x, ⁿ√x | `{}^3\!\surd x`, `{}^n\!\surd x` | |
| large radical over a fraction | `\sqrt{\left(...\right)}` | adds a vinculum the original lacks; accepted |
| the parameter that looks like a or α | Latin italic `a` | settled on pp. 8 and 16 of chapter II |

## Markup

- **Unheaded italic statements are `theorem`s.**  Where the text treats an italic
  statement as a theorem, mark it up as a `theorem`, even though PreTeXt then prints a
  "Theorem n.m" heading the original does not have.
- **Small type** has no equivalent in PreTeXt.  Set it as ordinary paragraphs and mark
  each run with a comment `<!-- Small type in the original ... -->`.
- **Clarity over exact typography.**  Where reproducing the printed form exactly would
  make the mathematics harder to read, prefer the clear form, and note it.

## Misprints and scan damage

- A letter that the scan has damaged (an e whose bar has not printed, read as c) is a
  failure of the scan, not a misprint: transcribe the intended word ("equation", not
  "cquation"; "et seq.", not "et scq.").  Keep as printed only what is a real misprint in
  the type, and list it in the notes.
