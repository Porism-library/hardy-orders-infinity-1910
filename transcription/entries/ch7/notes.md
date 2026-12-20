# Notes: ch7, VII. Some developments of Du Bois-Reymond's Infinitärcalcül

PDF pages 55-60 (printed 41-46). From the heading "VII." on p. 41 to the end of § 6 at the foot
of p. 46. The end of VI (§ 5 and its footnote on Cauchy and Stolz) at the top of PDF 55 is left out.

## What was done

- Read every page at 300 dpi (`zoom`, which renders at a fixed 300 dpi; 600 dpi was not
  available through the job's commands). Prose and mathematics were both read from the image.
  Zooms are in `zoom/`.
- Wrote `source/entries/ch7.ptx`: six articles as `section`s with empty titles, the three
  italic subheads as `paragraphs`, the italic results (i)-(vi) of § 2 as `proposition`s,
  5 numbered equations, 2 footnotes, page comments for pp. 41-46.
- Added one macro to `source/main.ptx`: `\asympbar`.
- `validate`: clean; every reference has its target.

## Looks wrong in the original (kept as printed)

- PDF 56, § 1: "e^{-Δx} ≺ f ≺ e_{Δx}": the second Δx is printed as a subscript, where the first
  is a superscript. Kept as `e_{\Delta x}`.
- PDF 57, § 2 (v): "and if e^{-δ√(lx)} ≺ e^{δ√(lx)} this limit is unity": no f between the two
  relation signs (compare (vi), "e^{-δ√(lx)} ≺ φ ≺ e^{δ√(lx)}"). Zoomed: nothing is printed
  there. Kept.

## Judgments for the reviewer

1. **The barred ≍** (PDF 55, 56, 57, 60). The chapter prints two forms: plain ≍ (two arcs:
   p. 44 F(η₁) ≍ F(η₂), p. 45 y ≍ x/κ(y), p. 46 f ≍ lx) and a form with a third stroke
   (p. 42 f ≍̄ φ, a ≍̄ f/f′, a ≍̄ 1, u ≍̄ a, (ii) f ≍̄ x; p. 43 (v) both displays, f(ax) ≍̄ f(x),
   "the symbol ≍̄"; p. 46 (vi) u ≍̄ x(llx)³/(lx)⁴). Each was assigned by zoom at 300 dpi.
   I read the extra stroke as a bar between the arcs (the survey: "a variant of ≍ with an extra
   bar", defined I § 2, "ratio tends to a limit"), and built `\asympbar` as smile / bar /
   frown. At 300 dpi the strokes partly run together; please check the glyph against p. 2 and
   check the assignment of each instance.
2. **≼** is printed as a curly ≺ with a bar beneath; written `\preccurlyeq`.
3. **α or a** (PDF 56). In "0 < α < a", in f′(x+α)/f(x+α), in t(x+α)/t(x) in the display after "Again", and in t(x+α)/t(x) ∼ 1
   the letter is clearly the rounder Greek α. In the exponent e^{lf(x+a)−lf(x)} the small
   superscript letter is not clear; I took Latin a. Please check.
4. **"where a ≻ ½"** (PDF 57, last line of § 2). The letter is set like the italic a of the
   exponent (lx)^a just before it, but could be α; the sign looks curly (≻), not >, and is
   set as `\succ`. Both are uncertain at 300 dpi.
5. **φ** is the phi with a vertical stroke through a closed loop; written `\phi`.
6. **The italic subheads.** "The functions f(x+a)/f(x), f(ax)/f(x), etc." stands inside § 1,
   after its first paragraph; "The accuracy of approximations" and "The approximate solution
   of equations" stand before §§ 3 and 4. PreTeXt has no free heading, so each became a
   `paragraphs` holding the rest of its article; the scope of the first (does it also cover
   § 2?) cannot be shown. The titles are printed with a final period, left out.
7. **Results (i)-(vi) of § 2** are italic statements without heading; marked as `proposition`
   (standing rule) with titles (i)-(vi), so the labels stay visible and "by (i)" (p. 43) and
   "by the result (v) of § 2" (p. 45) are `xref text="title"`. PreTeXt prints "Proposition"
   and a number the original lacks. The argument after (v) ("Suppose, e.g. ...") has no
   "Proof" printed and is plain paragraphs.
8. **Small type**: p. 44 from "Let us consider the approximations (2)" to "F = lx" on p. 45;
   p. 45 "Du Bois-Reymond has proved ... e^{Δ(ly)^{1-δ}}"; p. 46 § 5 results (i)-(vi). Marked
   only by comments `<!-- Small type begins/ends -->`. The upright labels (i), (ii) ... in
   these passages stay text at the start of their paragraphs.
9. **References**: "Bibliographical Appendix" and "Appendix II" are `xref`s to appendix-1 and
   appendix-2 with the printed words as custom text (PreTeXt would otherwise print "Appendix A/B").
   "§ 2", "§ 4" inside the chapter are `xref`s (they print "Section 7.2"). "VI. § 4",
   "IV. §§ 3–4", "II. § 8" are text with `<!-- XREF -->` comments.
10. **Equation numbers** restart in each article in the original; PreTeXt numbers 7.1-7.5.
    The period after "(1)." in § 3 and the comma after "(1)," in § 4, printed after the
    number, are inside the display.
11. A damaged "o" in "the other way round" (PDF 58) is transcribed "other".

## Conventions to add

- Barred ≍: `\asympbar` (macro in main.ptx); ≼/≽ as `\preccurlyeq`/`\succcurlyeq`; ∼ as `\sim`.
- Surd followed by parentheses, √(lx): `\sqrt{(lx)}`, keeping the parentheses; √u: `\sqrt{u}`.
- e{...} for the exponential of a bracketed expression: `e\left\{...\right\}`.
- Italic e.g., i.e., et seq.: `<foreign xml:lang="la">`.
- Small type: comments `<!-- Small type begins -->` / `<!-- Small type ends -->`.
- Italic unnumbered subheads inside a chapter: `paragraphs` with the subhead as title.
- Italic unheaded results labelled (i), (ii), ...: `proposition` titled "(i)".
- Ranges "3—4": `<ndash/>`.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- Macro line replaced by the book macro `\asympbar` (`\mathrel{{\asymp}\mkern-14mu{-}}`, ≍ with a bar laid over it; checked in a xelatex build).
- Small surds written `\surd(...)` instead of `\sqrt{(...)}` (15).
- Results (i)–(vi) of § 2 are `theorem`s titled "(i)"…"(vi)", not `proposition`s (book rule: unheaded italic statements are theorems); ids are now `ch7-theorem-2-i` … and the manifest follows.
- Small-type comments use the book's wording: `<!-- Small type in the original: from here ... -->` and `<!-- End of small type -->`.
- a/α by Zach's rule (now in `transcription/conventions.md`): a = the glyph with the longer tail that looks more italic, α = the other; checked at 600–1000 dpi against p. 42 (PDF 56) and p. 23 (PDF 37). p. 43 (PDF 57): f = e^{(lx)^a}, where a ≻ ½ → f = e^{(lx)^α}, where α ≻ ½. The display on p. 42 (f(x+a)/f(x) = e^{lf(x+a)−lf(x)} = e{a f′(x+α)/f(x+α)}, 0 < α < a) already read as the reviewer reads it. The sign in "α ≻ ½" is unchanged (`\succ`).
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: II. § 8, IV. §§ 3–4, VI. § 4. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 57: "where α ≻ ½" is now "where α > ½". The print has the ordinary greater-than sign.

## After the second AI review (19 December)

Claude and Codex reviewed the entry again after the first round of fixes. These are the fixes from that review, each checked on the scan.

- PDF 55: the subhead keeps the abbreviation's point: "… etc.".
- PDF 60: the reference to Appendix II is a plain `<xref ref="appendix-2"/>`. I missed it in the first round.
- PDF 57: ‘approximate form’ is `sq`.
