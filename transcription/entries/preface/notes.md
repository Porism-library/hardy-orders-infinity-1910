# Notes: Preface (PDF 11, printed [v])

## What I did
I transcribed the whole of the one-page Preface into `source/entries/preface.ptx`. I took the prose from the OCR and checked it line by line against zooms of the page. I made these OCR corrections:
- "Infinitércalcil"/"Infinitdrcalciil" → *Infinitärcalcül*
- "coucise" → "concise" (the page prints "concise")
- "m1. § 2" → "III. § 2"

There are no macros, figures or mathematics. `./scan validate` is clean, and every reference has its target.

## What looks wrong in the original (kept as printed)
- **PDF 11, paragraph 2, line 4:** "repugnant garb **iu** which". The page prints a turned n, which I confirmed at 600 dpi (zoom `iu.png`). I kept "iu" as printed.

## Judgments for the reviewer
- **PDF 11, "Appendix III":** I set this as `<xref ref="appendix-3"/>`, following rule 4. PreTeXt prints the appendix with its own label, probably "Appendix C" rather than "III". This is a difference of numbering only. A comment `<!-- Original: Appendix III -->` follows it.
- **PDF 11, "the theorem of III. § 2":** the numeral is printed in small capitals. It points inside entry ch3, so I left it as text, with non-breaking spaces and `<!-- XREF: Chapter III, section 2 (entry ch3) -->`. Once ch3 exists, it can become an xref to that section.
- **PDF 11, drop cap "THE":** set as "The".
- **PDF 11, *Infinitärcalcül* (twice):** printed in italic. I set it as `<foreign xml:lang="de"><em>…</em></foreign>`.
- **PDF 11, signature "G. H. H." (set to the right) and "Trinity College, / April, 1910." (lower left, small capitals and italic "April"):** each is a plain `p`. The right alignment, the small capitals and the line break are not reproduced. I kept the italic "April" with `em`.
- The hyphenations at line ends ("mathe-matician", "Du Bois-/Reymond") are joined: "mathematician", "Bois-Reymond".

## Conventions to add
- A citation of a chapter section printed with a small-capital roman numeral ("III. § 2") is written in ordinary capitals, with non-breaking spaces around "§".
- A preface's signature and its place and date are plain paragraphs.

## Checked against `transcription/conventions.md` (19 December)

This entry was written before the book conventions reached `main`. Checked against them afterwards:

- No changes needed.
- Cross-references, by the reviewer's rule (`conventions.md`): every reference to another chapter's article is now an `xref` to its `xml:id`, and PreTeXt prints its own number for it. Changed here: III. § 2. They resolve once those entries are merged; the full trial merge resolves every one.

## After the AI review (19 December)

Claude and Codex reviewed the entry as first transcribed; these are the fixes from their findings that I checked on the scan.

- PDF 11: "garb iu which" → "garb in which" (broken n).
