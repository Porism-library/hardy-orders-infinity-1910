# Notes: chapter VI, Differentiation and integration (PDF 50-55, printed 36-41)

## What was done

- Pass 1: read PDF pages 50-55 against the Tesseract text layer; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch6.ptx`. The prose comes from the text layer, checked
  line by line against 300-dpi zooms (in `zoom/`). All the mathematics was read from the zooms.
  Five articles become `section`s `ch6-art-1` to `ch6-art-5`, titled with their bold run-in titles.
  Page comments are at the start of each printed page.
- Added one macro to `source/main.ptx`: `\asympbar` (see below).
- Pass 3: `validate.sh .` is clean, and every reference has its target. I did not build the book.

## Conventions to add

1. **≍ with a bar between the smile and the frown** ("ratio tends to a limit"; used heavily
   on pp. 37-41). Unicode and LaTeX have no such glyph, so I added the macro
   `\asympbar` = `\mathrel{\underset{\frown}{\overset{\smile}{-}}}`. I could not build here,
   so its rendering in MathJax and xelatex is **unchecked**. The reviewer should look at it
   in both outputs and settle the book-wide form.
2. Plain ≍ (smile over frown) is `\asymp`. ≻ and ≺ are `\succ` and `\prec`. ≽ (p. 39, PDF 53)
   is `\succcurlyeq`. ≧ (p. 36) is `\geqq`, and the slanted ⩾ (p. 36) is `\geq`.
3. φ is printed as the stroked phi on these pages, so I wrote `\phi`, not `\varphi`.
   The survey calls it "open, curly". Zoom p50-a.png shows a closed bowl with a vertical stroke.
4. ε (p. 36) is the lunate form, `\epsilon`.
5. **Small type** is marked only by comments (`<!-- Small type in the original ... -->` /
   `<!-- End of small type -->`). The text itself is left as ordinary paragraphs.
6. Cross-references to other chapters are written as printed, e.g. "I. § 4" with
   `<!-- XREF: ... -->`. The small capitals of the chapter numeral are not marked.
   References within the chapter ("§ 1", "§§ 1—4") are `xref`s.
7. Iterated logarithms and exponentials are written in plain math italics: `lx`, `llx`,
   `l_2 f`, `l_k f`, `e_2 x`, `e_k x`.

## Judgments for the reviewer

- **§ 3, items 1. and 2.** (p. 38, PDF 52): italic statements with no heading, so they are
  marked up as `theorem` (standing rule). PreTeXt prints "Theorem" headings that the
  original lacks. In item 1 the word "where" is upright in the original; inside the theorem
  it comes out italic.
- **"To this we may add: *if both …*"** (p. 37, PDF 51): left as a paragraph with `em`, not
  a theorem block, because it runs on from the words "To this we may add".
- **§ 2's opening sentence** (p. 37, PDF 51): its partly italic clause is `em` in the paragraph.
- **Proofs**: no "Proof" is printed, so the arguments are plain paragraphs.
- **"Examples."** (p. 40, PDF 54): the italic run-in word is kept as `<em>Examples.</em>`
  in the paragraph, not made an `example` block. The block would print "Example" and a number.
- **§ 3, propositions 1.-3.** (p. 39, PDF 53): small type, made an `ol` with marker "1.".
  The bracketed paragraph "[Thus we cannot find …]" is placed as a second paragraph of item 2.
- **The table of types** (p. 39, PDF 53): the survey lists it among figures. I transcribed it
  as a `tabular` instead of cropping it, since it is text and mathematics. It has no caption
  or number. A bare `tabular` takes no `xml:id`, so it has none.
- **Quoted statement in § 5** (p. 41, PDF 55): a `blockquote` holding `q` and `em`, since it
  is indented, italic and in single quotes.
- **e^{αx^β} in the table** (p. 39, PDF 53): the first letter of the exponent looks like α,
  which differs from the a of x^a in the column before. It is small even at 300 dpi
  (zoom p53-table.png). **Check whether it is α or a.**
- **Theorem (iii)** (p. 40, PDF 54): the last relation of the chain,
  "x^μ f^{(μ+1)}/t₁ ≍ x^{μ+1} f^{(μ+2)}/t₁", looks like plain ≍ with no bar, unlike the
  others in that line. I wrote `\asymp` (zoom p54-iii2.png). **Check.**
- **Proof (iii)** (p. 40, PDF 54) has "If t ≍ 1/x", with no bar, where Theorem (iii) has
  the barred sign. It is also unbarred in "f^{(μ)} ≍ f₁". Both kept as printed.
- **v in § 3, item 2** (p. 38, PDF 52): I read it as Latin italic v, not Greek ν.
- **Worn type.** Some n's (and one h) have broken arches and look like u (or b), and one e
  looks like c. I took these for damaged letters, not misprints, and wrote the intended letter.
  **The reviewer may prefer to keep them as they appear:**
  - p. 37 (PDF 51): "relatiou" (relation), "case iu which" (in), "constant of iutegration"
    (integration). The last looks most like a clean u (zoom p51-iut.png).
  - p. 38 (PDF 52): "for au infinity" (an), "in this case", "we sball" (shall),
    "increasing functiou" (function), "we bave" (have).
  - p. 41 (PDF 55): "corrcspond" (correspond).

## What looks wrong in the original (kept as printed)

- p. 37 (PDF 51): "Thus if f = 1 + e^{-x}, f′ = 1/x, we have f ≻ φ, f′ ≺ φ′". The sense
  wants φ = 1/x. The zoom (p51-fprime.png) shows an f with a prime, so I kept "f′".
- p. 40 (PDF 54), Examples (i): "t = 1/√x" for f = e^{√x}, and "t = (log x)/x" for
  f = e^{(log x)²}, each without its factor 2. Kept, since the types are only up to ≍.
- p. 39 (PDF 53), table: the type of e^{αx^β} is given as x^{β-1}, and of e₂x as "ex".
  The constant factors are dropped, as with ≍. Kept.

## Unreadable

Nothing.

## Files

`source/entries/ch6.ptx`, the macro line in `source/main.ptx`,
`transcription/entries/ch6/{manifest.md,notes.md,zoom/*.png}`. No figures, so no `assets/ch6-*`.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- `\asympbar` redefined as the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build); the uses are unchanged.
- Small surds written `\surd` instead of `\sqrt{...}` (6: √2, √x).
- The slanted ⩾ in "x ⩾ x₁" (p. 36) is `\geqslant`, not `\geq`.
- a/α by Zach's rule (now in `transcription/conventions.md`): a = the glyph with the longer tail that looks more italic, α = the other; checked at 600–1000 dpi against p. 42 (PDF 56) and p. 23 (PDF 37). p. 39 (PDF 53): the table's e^{αx^β} → e^{ax^β} (reviewer's reading); in the bracketed paragraph, 1/x^a (a > 1) → 1/x^α (α > 1) and f^a, f^{1+a} (a > 0) → f^α, f^{1+α} (α > 0), the full-size letter in the brackets being the round α.
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: I. § 4 (2), III. §§ 2, 4. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 54, theorem (iii): the last relation in the chain is the barred ≍ (`\asympbar`), like the others. It was `\asymp`.
- PDF 52–53: `<ie/>` and `<eg/>` are now `foreign xml:lang="la"`. PDF 52: the defined term *type* is now `term`.
- PDF 54–55: "*Examples.*" is now a `paragraphs` titled Examples, holding (i)–(iv).
- The two theorems of § 3 already keep their printed labels 1. and 2. in Original comments.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- The two § 3 theorems are titled "1" and "2", their printed labels (conventions: labelled unheaded results are titled).
- PDF 55: the § 5 quotation is `sq` (single marks).
