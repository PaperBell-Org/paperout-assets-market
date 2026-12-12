# Changelog

Notable changes to the published assets and tooling. Versions are the release tags.

## Unreleased

**Preserve Chinese full stops after figure and table references.** In paragraphs
containing Han characters, keep an explicit `。` at the end of a Pandoc text
token, including `2。` after NBSP normalization and `AI。` after a Latin acronym.
English-only paragraphs and ASCII periods keep their previous behavior.
`filters/cjk_format.lua` → 1.0.3.

**Response letters read pandoc's standard `author:`.** Closes #26. Both letter filters only
read `authors:`, so a note whose frontmatter used `author:` exported a letterhead with no
author line and no warning, on the Word route and the PDF route alike. The manuscript route
already accepted either key, so the same project exported a manuscript with authors and a
letter without them.

`normalize_meta()`, shared by `filters/responseletter.lua` and
`filters/responseletter-docx.lua`, now fills `authors` from `author` when `authors` is
absent, beside its existing `title` → `papertitle` and `target` → `journal` aliases. The
Word route also clears `author` once the letterhead is built, as it already did for
`title` and `date`, so pandoc does not print the names a second time above it.
`filters/responseletter.lua` → 1.0.1, `filters/responseletter-docx.lua` → 1.1.1.

**pandoc-crossref references in a pulled span get the manuscript's numbers.** Closes #30.
`manuscript_include.lua` rewrote `\ref{fig:x}` inside a pulled span but not
pandoc-crossref's own `[@fig:x]`. The letter does not run pandoc-crossref (its numbers come
from the `figure-numbers.json` / `table-numbers.json` sidecars), so those references fell
through to citeproc as unknown citations and printed as `fig:water-use?a`. One reported
letter carried 28 of them.

`[@fig:x]` / `[@tbl:x]` now become `Figure 2` / `Table 1`, `[@fig:a; @fig:b]` becomes
`Figures 2 and 3`, and `[-@fig:x]` gives the bare number. A panel suffix written after
the bracket stays attached, so `[@fig:x]c,d` becomes `Figure 2c,d`. Real citations still go
to citeproc. A label the sidecar does not know is left as written, so the failure stays
visible. `@tbl:x` on its own line in a fence now says that tables cannot be pulled by label,
instead of the generic "unresolved manuscript ref", which reads like a typo.

The `response-letter-docx` sample gained a `[@fig:…]` reference and a `figure-numbers.json`.
Every golden passed unchanged before that, so this path had no coverage.

`filters/manuscript_include.lua` → 1.0.2.

**Citations in an `xlsx-table` block's `notes:` are resolved.** Closes #29. Cell
citations already reached citeproc, but `notes:` was written straight to a LaTeX string by
`pandoc.write`, which runs no citeproc. Every `[@key]` in a note was printed literally as
`{[}@key{]}`. One reported SI document lost five citations this way across three tables.
Notes now go through the same placeholder-and-interleave path as cells, so `[@key]` and
`@key` in a note are numbered with the rest of the document. A note with no citations
renders exactly as before. `filters/xlsx_table.lua` → 1.0.1.

**Mid-paragraph `%% … %%` comments are stripped.** Closes #18. `filters/div.lua` only
removed a comment that filled a whole paragraph, because it checked the paragraph's first
and last word. A note written mid-sentence, as Obsidian users usually write them, was kept
and reached the exported Word or PDF file. That is the Word file sent to co-authors on the
`manuscript-obsidian` route, which its README promises keeps drafting notes out. The filter
now pairs the markers per paragraph, list item or heading, in reading order through any
formatting: tight (`%%note%%`), spaced, spanning a soft line break, opening inside
`**bold**` and closing after it, or several per paragraph. A paragraph that was only a
comment is dropped, as before, and so is a list item that was only a comment; other
empty blocks are left alone. A paragraph with an odd number of `%%` (e.g. `50%%`) is left
as written rather than swallowing the rest of it, and `%%` inside inline code is
untouched. A comment spanning a blank line is still not recognised. The
`manuscript-obsidian` sample gained an inline comment. `filters/div.lua` → 1.1.0.

**`defaults/crossref.yaml` finally takes effect.** Closes #15. Six defaults set
`crossrefYaml: ${USERDATA}/defaults/crossref.yaml` (`paperbell`, `paperbell-windows`, `pdf`,
`undefined`, `manuscript-obsidian`, `nature-latex`; the issue listed five). pandoc expands
`${USERDATA}` only in path keys, never in a `metadata:` value, so pandoc-crossref received the
literal string and silently fell back to its built-ins. The repo's own invariants forbid any
path form pandoc *would* expand there, so the yaml alone could not fix it.

A new `filters/crossref_yaml_path.lua` runs just before pandoc-crossref (before
`crossref-latex.lua` on `nature-latex`) and expands the variable to pandoc's user data
directory. **Visible change:** equation references now print as `(1)`, per
`eqnPrefixTemplate`, instead of pandoc-crossref's default `eq. 1`. Routes that did not
already set `figPrefix` inline now print `Figure 1` instead of `fig. 1`. The
`manuscript-obsidian` and `nature-latex` goldens changed by exactly that one equation
reference each.

**The Word response letter numbers its own figures R1, R2, ….** Closes #27. The PDF
letter renumbers its own floats `R1`, `R2`, … so a figure made for the rebuttal is never
confused with a manuscript figure. The Word route had no equivalent. `responseletter-docx.lua`
now prefixes each captioned figure with `Figure R1:` and each captioned table with
`Table R1:`, numbered in document order. A figure pulled from the manuscript is marked by
`manuscript_include.lua` with its manuscript number (`data-msfig`) and prints `Figure 2:`
without using up an R number, as `\addtocounter{figure}{-1}` does in the PDF. Uncaptioned
floats stay unnumbered. The numbers are caption text, not Word fields, so there are no
cross-reference fields to them. `filters/responseletter-docx.lua` → 1.2.0,
`filters/manuscript_include.lua` → 1.0.3.

**`cjk_format` treats a Chinese paragraph as Chinese again.** Closes #17. #14 turned on
"space after Latin punctuation" only for strings containing a Han character. Pandoc splits
strings at spaces, so in `中文说明 Hello,world here.` the English part is its own string with
no Han, and the rule stopped firing in exactly the case it exists for. Han context is now
decided per paragraph. A heading, table cell, footnote and metadata value each count
separately. Mixed paragraphs get `Hello, world` again, and all-English paragraphs pass
through untouched, including their emails, DOIs and bare domains. Inside Chinese text,
dotted names (`example.org`, `config.yaml`, `U.S.`, `Fig.1`) and times (`10:30`) are no
longer split. An email glued to Han is now spaced from it (`邮箱ada@example.org是` →
`邮箱 ada@example.org 是`) without touching the address. `）。` after a DOI and `。` after a
link stay full-width. A full-width comma in all-English text still becomes `, ` (the
space the full-width glyph carried is kept); half-width punctuation in all-English text is
left as typed. The `demo-obsidian` sample now has a mixed CJK/Latin paragraph, so a golden
covers this filter for the first time. `filters/cjk_format.lua` → 1.0.2.

**The cover letter no longer ships someone's identity, and compiles again.** Closes #12.

- A letter whose frontmatter set `AuthorEmail` failed to compile with `TeX capacity
  exceeded [input stack size]`, and so did the recipe's own sample. Pandoc auto-linked the
  bare address, and moderncv's `\email` wrapped that link in a second `\href`. The nested
  `\href` sent hyperref into unbounded recursion. `cover_letter.lua` now passes the address
  as plain text.
- The blank placeholders are renamed from `MPI-GEA_logo.pdf` / `Song_signature.png` to
  `letterhead.pdf` / `signature.png`.
- `defaults/cover_letter.yaml` ships `Your Institution`-style placeholders instead of a
  real institution, address, phone number and ORCID.
- New `reviewers.example.csv` shows the columns `reviewers: true` reads.
- A missing logo, signature or `reviewers.csv` is now skipped with a LaTeX warning instead
  of aborting XeLaTeX.
- The asset directory is passed to LaTeX with forward slashes, so on Windows
  (`C:\Users\…`) the template no longer reads `\Users` as an undefined command.
- The READMEs give the vault path (`PaperBell/pandoc/templates/cover_letter/`), recommended
  formats and sizes, how to point `LogoPath` / `SignaturePath` at your own files, and warn
  that reinstalling the bundle currently overwrites the shipped files. Protecting
  user-replaced files needs the plugin: PaperBell-Org/longform-maintaining#48.

`filters/cover_letter.lua` → 1.0.1, `templates/cover_letter.latex` → 1.1.0; recipe and
bundle `cover_letter` → 1.1.0.

**Real recipe previews.** Refs #25. All nine `preview.png` files were the same 70-byte
placeholder. The new `scripts/mk-previews.mjs` (`npm run mk:previews [<id>…]`) renders a
recipe's sample and saves page 1 as an 800 px PNG. It is run by hand, not in CI, because
the result depends on the local TeX install and fonts. Six recipes now have a real preview:
`beamer`, `cover_letter`, `nature-latex`, `paperbell`, `pdf` and `response-letter`. The
three Word recipes need LibreOffice to render, and `paperbell-windows` needs the Windows
CJK fonts; their READMEs say so. Previews are not part of any bundle, so no version moves.

**Tooling: Word masters no longer depend on the installed pandoc.** Closes #24 and #16.
`templates/manuscript-reference.docx` and `templates/response-letter-reference.docx` are now
patched from pandoc 3.10.1's `reference.docx`, vendored at `scripts/reference-base/`, rather
than from whichever pandoc is on `PATH`. Their `--check` needs no pandoc and cannot turn
every open PR red on a pandoc bump. Moving to a newer base is an explicit commit via
`npm run vendor:pandoc-reference`.

- The two generators share their CLI, comparison and `styles.xml` patching through
  `scripts/lib/docx.mjs`.
- Every patch fails loudly if it misses.
- `--check` names every differing part, including count and order.
- Unknown arguments are rejected (`--help` no longer writes), and a corrupt master can be
  regenerated in place.
- `readZip` checks CRCs.
- New tests cover the zip round-trip, the generator CLI, and each master's font, size,
  spacing, margins and text colours.

CI:
- The PR scope gate runs in its own quick workflow, so adding a label no longer re-runs the
  full suite.
- Runs are grouped per PR and cancel superseded ones.
- `check-versions` runs on PRs and also covers `catalog/assets.yaml`.
- The `core-change` label is matched exactly (`not-core-change` no longer passes).

No shipped asset changed; both masters are byte-identical.

**xlsx tables without Excel column widths no longer run off the page.** Closes #28. With no
`align:`, `widths:` or Excel column widths, `filters/xlsx_table.lua` fell back to plain
`l`/`r` columns, which never wrap, so any table with prose cells overflowed the right
margin.

The filter now estimates each column's typeset width from what the cell shows:
`$K_{c,\mathrm{mid}}$ (–)` counts as about 9 characters rather than 24, and citations and
CJK are accounted for. It keeps `l`/`r` only when the widest row fits. Otherwise it
switches to the proportional wrapping `p{}` columns of the Excel-width path:
- each column's length is damped by ^0.6;
- no column is narrower than its longest word;
- each column gets a fixed allowance;
- the fractions sum to the line width.

Numeric columns stay flush right. Tables with Excel widths, `widths:` or `align:` are
unchanged. In a probe document, overfull boxes dropped from 5 (worst 683 pt) to 1, and the
remaining one comes from an explicit `widths:` choice.

**` ```xlsx-table ` now works on the Word routes.** Closes #22. `xlsx_table.lua` only emitted
raw LaTeX, which the docx writer silently drops, so the filter could not go on any Word
chain. On non-LaTeX outputs it now builds a native table:
- `caption:` becomes the caption;
- `label: tbl:x` lets pandoc-crossref number and reference it;
- column widths come from `widths:`, the sheet's Excel widths or the content;
- cells, caption and `notes:` are read as markdown, so citations reach citeproc;
- notes sit under the table in a new `Table Note` style, and tables-at-end moves the two
  together;
- a response letter quoting a manuscript table shows the manuscript's number
  ("Table S9: …") and does not take an R number.

LaTeX, beamer and nature-latex output is byte-identical. The filter is now on
`response-letter-docx`, `manuscript-obsidian` and `demo-obsidian`. Given `widths:` that add
up to more than the line are scaled back to fit, so Word's relative widths never exceed
100%. The `manuscript-obsidian` and `paperbell` samples now each pull a workbook with long
prose cells, so goldens cover the native Word table (numbered, cited note) and the wrapping
`p{}` path. The manuscript and
response-letter Word masters gain the `Table Note` style (10 pt / 9 pt).

`filters/xlsx_table.lua` → 1.1.0, `filters/responseletter-docx.lua` → 1.2.1,
`templates/manuscript-reference.docx` → 1.2.0, `templates/response-letter-reference.docx`
→ 1.1.0.

Recipes `response-letter` → 1.0.5, `response-letter-docx` → 1.3.0, `paperbell` → 1.0.4,
`paperbell-windows` → 1.0.4, `nature-latex` → 3.0.5, `manuscript-obsidian` → 1.4.0,
`demo-obsidian` → 1.1.0, `pdf` → 1.0.2, `cover_letter` → 1.1.0; bundles `response-letter`
→ 1.0.7, `response-letter-docx` → 1.3.0, `paperbell` → 1.0.5, `paperbell-windows` → 1.0.5,
`nature-latex` → 3.0.5, `manuscript-obsidian` → 1.4.0, `demo-obsidian` → 1.1.0, `pdf` →
1.0.3, `cover_letter` → 1.1.0, `full` → 1.0.20.

## 1.2.1 — 2026-10-07

**Raw-LaTeX tables are collected at the end too.** Reported from a real export: the
tables stayed in the body while the figures moved.

`filters/xlsx_table.lua` turns an ```` ```xlsx-table ```` block into a `\begin{table}`
**RawBlock**, and `figures-at-end.lua` only recognises Pandoc's native `Table` and a `Div`
carrying `table`/`tbl:`. So a manuscript with both kinds got both treatments — pipe tables
relocated, xlsx tables left in the text, which is exactly what the real manuscript showed
(its `\begin{table}[!ht]` at line 818 against `\section{Figures}` at 1258).

The writer now also collects raw-LaTeX `table`/`table*`/`longtable` blocks into the Tables
section, adding the heading itself when there are no native tables to have created one.
Only blocks that are *entirely* one table environment are moved, so a raw block mixing
other content is left alone. `tables-at-end: false` still leaves everything in place.

The sample gained a raw-LaTeX table, because every golden passed unchanged after the fix —
the behaviour had no coverage at all.

`writers/latex-submission.lua` → 1.5.0, recipe and bundle → 3.0.1, `full` → 1.0.11.

## 1.2.0 — 2026-10-07

**The reference list is now written into `main.tex`.** The submission package compiles
with two `xelatex` passes and nothing else — no `.bib`, no `.bst`, no BibTeX step.
Springer Nature's own template asks for exactly this when submitting to a Nature Portfolio
journal through eJP, and it was previously item 1 on this recipe's Known gaps list, to be
done by hand after a local compile.

A Lua writer cannot run BibTeX — and should not; the repo's security scan exists to stop
filters executing external commands. So the list is rendered by Pandoc's citeproc through
`csl/nature.csl`, the CSL style Nature publishes, and wrapped as `\bibitem` entries.
`link-bibliography` has to be off, or citeproc turns every title into a DOI hyperlink.

It is close to `sn-nature.bst`, not byte-identical: the `.bst` omits DOIs for plain
`@article` entries where CSL prints them, book punctuation differs slightly, and
`\bibinfo{}`/`\bibcommenthead` are absent. The README now lists those differences instead
of claiming equivalence — an earlier draft of this entry said "same fields, same order,
same punctuation", which was an over-generalisation from a single compared entry.

**Reference numbering follows first citation**, which took a fix: `sn-nature.bst` has no
`SORT` command, so it numbers from `\citation` order in the `.aux`, while citeproc run on
a reference-only probe document has no citation order to sort by and fell back to bib-file
order. A manuscript citing `@alpha` before `@zebra` got `[2]` and `[1]`. The writer now
sorts the entries into first-citation order (reusing the key order it already collects for
the missing-key warning) before rendering.

- `embed-bibliography: false` goes back to `\bibliography{references}` plus the `.bst`,
  for anyone who needs the `.bst` output byte for byte or is sending to a journal that
  wants the classic BibTeX route.
- Selecting an `sn-refstyle` other than `sn-nature` turns embedding off by itself and says
  so, since `csl/` only carries `apa`/`nature`/`pnas` — rendering a Vancouver-styled
  manuscript's bibliography in Nature style would be worse than an extra BibTeX run.
- `references.bib` still ships (useful to hand a co-author), but nothing in the build
  reads it. The `.bst` is no longer packed when embedding, since it would be dead weight.

Also caught in review: `csl/nature.csl` was a new runtime dependency that nothing
declared, so `pack-bundle` left it out — anyone installing the `nature-latex` bundle got a
writer whose default feature could never find its style file, visible only as one stderr
line before it fell back to BibTeX. It is now in the recipe's `extraFiles`, and the writer
probes for it the way it already probes for the `.cls` and `.bst`.

`writers/latex-submission.lua` → 1.4.0, recipe and bundle → **3.0.0** (the zip loses a
file and the compile command changes — same reason 2.0.0 was a major), `full` → 1.0.10.

## 1.1.1 — 2026-09-20

**Float sections now land after the reference list, in Springer Nature's required order.**
Reported from a real export: the bibliography came out split in half.

`figures-at-end.lua` collects floats at the end of the *body*, which is still before
`\bibliography{}`. Two things went wrong with that, both reproduced on the sample:

- the emitted order was Figures → Tables → References, where SN wants
  `… References · Acknowledgements … → Tables → Figure Legends/Captions`;
- figures are LaTeX floats, so they drifted into the reference list — Figure 2 landed
  between `[1]` and `[2]`, with Figure 3 after the bibliography entirely.

`writers/latex-submission.lua` (→ 1.3.0) now lifts both sections into `include-after`,
which the template emits after `\bibliography{}`, swaps them into Tables-then-Figures
order, and pins each figure with `[H]` so it cannot drift back. `templates/nature-latex.latex`
(→ 1.2.0) loads `float` for that. Tables are `longtable`, not floats, so they never needed
pinning. `figures-at-end: false` still leaves everything in place in the text.

## 1.1.0 — 2026-09-20

**`nature-latex` now defaults to the typeset form** — single-spaced, no line numbers,
figures and tables collected at the end. That is what the journal prints, so it is what
you want to look at before uploading. Previously the default was the review form and
getting the typeset one meant knowing three separate frontmatter keys.

**This changes what an existing note exports.** To send a manuscript out for review, set
the two keys that were the old default:

```yaml
referee: true     # double line spacing
lineno: true      # line numbers
```

`referee` is new — it used to be welded on with no way off short of taking over
`sn-options` entirely. Both are now independent switches, so you can have line numbers
without double spacing or the other way round.

- **New `filters/nature-latex-layout.lua`** (1.0.0) fills in `figures-at-end` /
  `tables-at-end`, and `writers/latex-submission.lua` (→ 1.2.0) no longer forces
  `referee,lineno` into the documentclass options. The layout defaults are a filter, not
  a defaults `metadata:` entry, for the reason that block already documents twice: it
  outranks the document's frontmatter, so anything written there can never be turned off.
  `lineno_default.lua` leaves this chain — it exists to force `lineno: true`, which is now
  the opposite of the default.

Also verified for the first time that `figures-at-end.lua` works on LaTeX output at all:
it was written for the Word route, and the recipe shipped listing it without that ever
being checked. It does — floats land under `\section{Figures}` / `\section{Tables}` and
cross-references still resolve to them.

Recipe and bundle → 2.0.0 (the default output changed), `full` → 1.0.8.

## 1.0.11 — 2026-09-20

**`nature-latex` handles bilingual Chinese author names, and compiles with XeLaTeX.**
Found by exporting a real manuscript: `\sur{宋爽}` made pdfLaTeX fail with
`Unicode character 宋 not set up for use with LaTeX`. Two separate bugs behind it.

- **`writers/latex-submission.lua` → 1.1.0.** `split_name` cut on the last space, so
  `Shuang Song 宋爽` became `\fnm{Shuang Song} \sur{宋爽}`. That *looks* right on the
  page, which is why it was easy to miss, but Springer Nature reads `\fnm`/`\sur` as
  given-name/surname metadata, so the split was semantically wrong. The CJK part now
  rides with the surname — `\fnm{Shuang} \sur{Song 宋爽}` — a wholly-CJK name is not
  split, and the test is on CJK code points rather than "non-ASCII", so `Jürgen Renn`
  still splits normally.

- **`templates/nature-latex.latex` → 1.1.0** gains a CJK font fallback chain, the 7th
  documented change from Pandoc's default template. `defaults/nature-latex.yaml` now sets
  `CJKmainfont: Songti SC`, but a submission zip is compiled on other people's machines —
  co-authors', the journal's — where that font does not exist, and a missing font is a
  hard XeLaTeX error. The template tries the author's choice, then `Noto Serif CJK SC`,
  `Source Han Serif SC`, `Songti SC` and `SimSun`, falling back to the author's name last
  so the error points at the real cause.

  Setting `CJKmainfont` does **not** force XeLaTeX on anyone: the block sits inside
  `\ifXeTeX`, and an English-only manuscript still compiles with `pdflatex` — verified.

Review of that change then turned up four more, all verified by running the real chains:

- **`%S+` was never safe for UTF-8.** Lua's `%s` treats `0xA0` as whitespace — the only
  high byte it does — and `0xA0` is the trailing byte of plenty of Han characters
  (丠 U+4E20 is `E4 B8 A0`). Word splitting now uses an explicit ASCII whitespace class,
  so those names stop losing a byte. This predates the CJK work; `split_name` used
  `%s+` from the start.
- **The range table missed CJK Extension B** (`20000–2A6DF`), which is exactly where rare
  given-name characters live — the case the feature exists for. Now aligned with
  `filters/cjk_format.lua`'s `is_han`, plus Hangul, with a comment in the new copy
  pointing at the other two so the next widening is a grep away.
- **The split now warns when it is guessing.** `Maria del Carmen García López`,
  `World Health Organization` and `宋爽 Shuang Song` are all mis-split by any last-space
  rule and no code-point table can fix them, so they say so and name `fnm:`/`sur:` as the
  escape hatch. `Bob A. Jones` and `Robert W. Middeke-Conlin` stay quiet — a warning
  that fires on ordinary names gets ignored.
- **`CJKmainfont` moved out of the defaults' `metadata:` block and into the writer**,
  conditioned on the document actually containing CJK. Three things were wrong with the
  defaults placement: the note could not override it (that block outranks frontmatter —
  the same file says so 19 lines above, which is why `sn-refstyle` is deliberately not
  there), so the README's "set it in your note" was false; the template's LuaTeX branch
  had no fallback and now fired for *every* user, hard-failing under `lualatex` on a font
  an English-only manuscript never needed; and a missing-font probe costs ~1.9 s and is
  not cached, so English-only users on a machine with no CJK font paid ~11 s to fail.

The probe chain also shrank from five candidates to three. `Source Han Serif SC` is
Adobe's name for the fonts Google ships as `Noto Serif CJK SC`, which is probed first, and
the chain repeated `Songti SC` — which is already the default. At ~1.9 s per miss across
three XeLaTeX passes, each removed candidate is ~5.8 s off a build that has to walk past
it. The LuaTeX branch got the same chain.

Both samples now carry the cases: `nature-latex`'s has a bilingual author, a
`Jürgen Müller` and an author with both name spellings; `manuscript-obsidian`'s has the
same bilingual author, pinning that the Word route keeps it whole. Documented in the
recipe README and in `catalog/manuscript-frontmatter.md`. `full` → 1.0.7.

## 1.0.10 — 2026-09-20

New recipe **`nature-latex`** (Nature-LaTeX): a manuscript exports to a Springer Nature
LaTeX *submission package* — a zip holding `main.tex` on the official `sn-jnl` class, a
`references.bib` containing only the entries the manuscript actually cites, each figure as
its own file, the class, and the `.bst` for the selected reference style. It closes the
gap left by the existing routes, which produce a PDF or a Word file and throw the LaTeX
source away.

- **Pure assets, no plugin change.** The whole package is produced by a single Pandoc
  invocation. Pandoc 3's custom writers can return binary output (`ByteStringWriter`) and
  `pandoc.zip` builds the archive — the same module `filters/xlsx_table.lua` already uses.
  Entries are written with a fixed 1980-01-01 timestamp, so the zip is byte-reproducible
  and can carry a golden fingerprint.

- **New `writers/` asset directory**, and `writers/latex-submission.lua` (1.0.0) in it — a
  custom **writer**, not a filter. It goes in the defaults' `to:` key and must never appear
  in `filters:`; the file header says so at length, because putting it in `filters:` fails
  silently. `index.json` gives it `type: "writer"`, and `build-index`, `pack-bundle`,
  `parse-defaults`, `scan-security` and the CI luacheck step all learned the directory —
  a writer executes on the user's machine exactly like a filter, and `includeAll` would
  otherwise have dropped it from the `full` bundle without a word.

- **Every manuscript route now reads one frontmatter schema**, written down in
  `catalog/manuscript-frontmatter.md`. `nature-latex` was added reading Springer Nature's
  `fnm:`/`sur:` and `orgdiv:`/`orgname:` fields, which `filters/manuscript-docx.lua`
  (→ 1.2.0) did not know: the same note produced a full author block in the LaTeX zip and
  a **missing** one in Word, with a bare affiliation number left behind — a half-broken
  export nothing would have caught. The Word filter now reads both spellings (`name:`
  wins) and joins a structured affiliation into one comma-separated line in a fixed field
  order. `manuscript-obsidian`'s sample gained a structured author and a structured
  affiliation so a route that drops one spelling can no longer pass CI; its golden moves
  for that reason.

- **Only the cited references.** `pandoc.utils.references()` already returns exactly the
  cited plus `nocite` entries, so no key filtering is needed. The bibliography is written
  through Pandoc's **biblatex** writer and then has `date = {2021-05-14}` rewritten to
  `year = {2021}`: the BibTeX writer would have been the obvious choice but it drops `doi`,
  and `sn-nature.bst` uses it. Citation keys that resolve to nothing are reported on
  stderr — in a BibTeX chain a bad key does not render as `[?]`, it silently vanishes.

- **New `filters/crossref-latex.lua`** (1.0.0), and cross-references stay live because of
  it. `pandoc-crossref` decides how to behave from the target format Pandoc passes it as
  `argv[1]`, which for a custom writer is the writer's *path* — so it never recognises
  LaTeX and degrades: it bakes `Figure 1: ` into captions (which `\caption` then repeats),
  freezes `[@fig:x]` into the literal text `Figure 1`, and fakes equation numbers with
  `\qquad{(1)}` while putting `\label` outside the equation, where `\ref` picks up the
  wrong counter. No metadata key overrides this (`-M format`, `crossrefFormat` and
  `outputFormat` were all tested). The shim runs crossref through
  `pandoc.utils.run_json_filter(doc, 'pandoc-crossref', {'latex'})`, pinning that argument,
  and crossref then emits correct `\caption{}`, `\ref{}` and `equation` environments
  natively. Use it in place of the bare `pandoc-crossref` token on any chain whose `to:`
  is a Lua writer.

- **`scripts/build-index.mjs` learns an explicit `systemDeps` in `recipe.yaml`.** System
  dependencies are normally derived from a bare filter token, which is what tells the
  plugin to prompt for the `pandoc-crossref` install. Invoking it through the shim removes
  that token, so the prompt would have silently disappeared; the recipe now declares the
  dependency and the two sets are merged. Unknown names fail the build rather than
  producing a prompt for a binary that does not exist.

- **New `templates/nature-latex.latex`** (1.0.0), derived from Pandoc's default LaTeX
  template with all six partials **inlined**. Inlining is not tidiness: partials resolve
  against the data-dir's `templates/` first, and this repo already ships a
  `templates/fonts.latex` that predates Pandoc splitting out `font-settings.latex` — left
  as partial calls, the font setup would be loaded twice. Six changes from the default, each
  annotated in place; the important ones are that `natbib` and `\bibliographystyle` are
  removed (`sn-jnl.cls` loads and sets them itself, so a second load is an option clash)
  and the title block is replaced with SN's `\author*`/`\affil*`/`\abstract`/`\keywords`.

- **Vendored `templates/nature/`** — `sn-jnl.cls` plus all nine `.bst` files, LPPL 1.3c,
  redistributed unmodified (see NOTICE). `.gitattributes` marks them `-text`: upstream ships
  CR-only line endings and non-UTF-8 bytes, and normalizing them corrupts the class. Each
  export packs only the class and the one `.bst` in use. The option-to-style mapping is a
  lookup table, not string concatenation — `sn-apa` asks for `sn-apacite`, and `sn-aps` asks
  for `sn-APS` while the shipped file is `sn-aps.bst`, so the export writes it into the zip
  under the name the class asks for.

- **`scripts/lib/parse-defaults.mjs`** now derives a requirement from `to:` when it looks
  like a path. Without it the writer named in `to:` is in no recipe's `requires`, so
  `pack-bundle` leaves it out of the bundle and the plugin never installs it — the recipe
  would arrive broken with every other dependency resolved. A bare `to: docx` is still just
  a format name.

- **`scripts/build-recipe.mjs`** gains a zip branch. It used to route anything that was not
  `docx` through a fresh `-t latex` run, which for this recipe bypasses the writer entirely
  and would have left the zip layout, figure packaging, bibliography extraction and `.bst`
  selection completely untested. The new branch runs the real export and fingerprints the
  sorted entry list plus a hash of each entry's content — entry content, not zip bytes, for
  the reason `scripts/lib/docx.mjs` already documents about deflate.

## 1.0.9 — 2026-09-08

The Word response letter (`response-letter-docx`) now tells the reviewer's words, the
authors' reply and the revised manuscript apart, and pulls manuscript quotes live from
the manuscript. Closes #19 and #21.

- **New `templates/response-letter-reference.docx`** (1.0.0), generated by
  `scripts/mk-response-letter-reference.mjs` on the same convention as the manuscript
  master (`--check` wired into CI, compared by zip entry content). Its look is derived
  from the PDF route's `templates/responseletter.sty`, which is the house style people
  already read: Times New Roman 11 pt single-spaced body, `1F3A5F` on headings and
  labels only, and the three roles separated by **type style, label and box rather
  than colour** — italic `Reviewer Comment` with a hanging `RC:` label, upright
  `Author Response` with an `AR:` label, and a `Manuscript Quote` shaded `FCFCFD` and
  framed `8A949E` under a filled title bar. That survives greyscale printing and
  journal systems that strip colour. Continuation styles keep unlabelled paragraphs
  aligned; `RC Label`, `AR Label` and `Manuscript Locator` are character styles, so
  the filter never sets a font or a colour.

- **`filters/responseletter-docx.lua` → 1.1.0.** It used to emit `pandoc.BlockQuote`
  for a reviewer comment *and* for a manuscript quote, so both landed as `BlockText` —
  in Word, the same indented block, with nothing to tell the two apart. Every block now
  names a style from the master. The manuscript box gets the PDF's locator bar
  (`Manuscript · Page 5, Line 158–160`, `· Figure 2`, or a named page), built from the
  same `page` / `sline` / `eline` / `fig` / `src` keys the PDF uses, and it also
  handles the `Div{.manuscript}` that `manuscript_include.lua` produces.

- **The letter now has a letterhead**, emitted from metadata the way `\makeletterhead`
  does: kicker (derived from `type`, or `lettertitle`), paper title, authors, journal
  with the accent head rule as its bottom border, and the RC/AR/manuscript legend.
  `title`, `abstract` and `date` are cleared afterwards — with no letterhead and
  `standalone: true`, pandoc's stock template was printing the *manuscript's* abstract
  at the top of the response letter.

- **` ```manuscript ` blocks resolve.** `defaults/response-letter-docx.yaml` gains
  `manuscript_include.lua` (first, as the PDF chain documents) and
  `manuscript_cite.lua`. A fence containing `@model-spec` used to print the literal string
  `@model-spec`; it now pulls the current text out of the manuscript scene, with its
  citations resolved into the letter's own bibliography. `reference-section-title` adds
  the `References` heading the route was missing — which in turn pins the filter order:
  `citeproc` has to run *after* the letter filter, because the header it inserts for
  that title would otherwise read as "the author wrote their own section headings" and
  suppress every derived `Reviewer #N` heading. Caught by rendering the sample, not by
  the golden, and now written down next to the chain.

  `xlsx_table.lua` is deliberately **not** added: it only builds LaTeX `RawBlock`s,
  which the docx writer drops, so adding it would delete ` ```xlsx-table ` tables
  instead of rendering them. Tracked in #22.

- **A real sample and golden.** The old sample was a reviewer comment and a response
  and nothing else — which is why the collapsed styling went unnoticed. The new one
  carries both roles, a manuscript quote pulled by id from a sibling `source/` scene, a
  hand-written quote with a page/line locator, a citation shared between response and
  manuscript text, a Chinese translation, a `%%` draft note and a
  `{difficulty=… status=…}` marker, so the golden covers both what is rendered and what
  is stripped.

- **Figures, tables and lists inside a callout are no longer dropped.** Both callout
  branches only kept `Para` blocks, and pandoc turns an image that stands alone in a
  paragraph into a `Figure` — so a figure inside a `> [!response]` vanished from the
  Word file without a warning. Non-paragraph blocks now pass through in document
  order; draft-only aids are still stripped. Found by adding the letter-local figure
  the spec asked for to the sample, which now covers it.

- The recipe README documents the whole style sheet, how to write each callout, how to
  quote the manuscript by id, and the three known gaps (xlsx tables, `R1`/`R2` figure
  numbering, draft mode being PDF-only). Its `RC Label` / `AR Label` character styles
  deliberately carry no font size: the same styles label 11 pt body paragraphs and the
  9 pt legend line, so they have to inherit the size of the line they sit on.

- **`filters/manuscript_include.lua` → 1.0.1.** Its figure-renumbering step emits
  `RawBlock('latex', …)`, which the docx writer drops silently. Now that the filter is
  on a Word chain too, that path is guarded by `FORMAT:match('latex')` so it is
  visibly LaTeX-only rather than a no-op someone might assume works. Pulled-in figures
  still render in Word; they just do not carry the manuscript's own numbering (#22).

- Versions: `templates/response-letter-reference.docx` 1.0.0 (new),
  `filters/responseletter-docx.lua` 1.1.0, `filters/manuscript_include.lua` 1.0.1,
  recipe and bundle `response-letter-docx` 1.1.0, bundle `response-letter` 1.0.2
  (it ships `manuscript_include.lua`), bundle `full` 1.0.4.

## 1.0.8 — 2026-09-08

Typography pass on the Word manuscript route, plus the recipe README now states what
the master actually applies rather than leaving it to be read out of the .docx.

- **`templates/manuscript-reference.docx` → 1.1.0.** Body text is now **justified**
  (`Normal` was left-aligned; `Body Text`, `First Paragraph`, `Compact`, the headings
  and `Abstract` inherit it). The **title is centred**. Figure and table captions drop
  from 11 pt to **10.5 pt**, half a point below the 12 pt body and the same size the
  master already uses for affiliations. The title block (`Author`, `Affiliation`,
  `Corresponding`, `Keywords`) stays left-aligned, and so does `Bibliography` — a
  justified reference list opens gaps around long DOIs. As always the file is
  regenerated by `scripts/mk-manuscript-reference.mjs`, so the reviewable change is
  the patch list in that script.

- **`filters/lineno-docx.lua` → 1.0.2.** Line numbers run **continuously across
  pages** (`w:restart="continuous"`) instead of restarting at 1 on every page, so a
  co-author's "line 137" points at one place in the whole file. The `w:start`
  attribute is now omitted rather than set: renderers disagree about it (LibreOffice
  treats it as an offset, so `w:start="1"` numbered the first line 2), and Word's own
  line-numbering dialog writes no attribute when numbering starts at 1. Verified in a
  render: page 1 ends at line 23, page 2 starts at 24.

- **`catalog/recipes/manuscript-obsidian/README.md`** gains a "What formatting you
  get" section: paper size, margins, body font and spacing, alignment, line-number
  behaviour, and a per-style table for the title block, headings, figures, tables and
  references. Since the filters only tag blocks with style names, that table *is* the
  layout.

- **Display name is now `Manuscript (DOCX)` / `手稿 (DOCX)`** (was `Manuscript
  (Word)`). The recipe **id stays `manuscript-obsidian`**, so existing installs,
  notes that name the preset in `_longform.template`, and the
  `manuscript-obsidian.zip` download URL are all unaffected.

- `scripts/build-index.mjs` skips Word/LibreOffice owner files (`~$foo.docx`), and
  `.gitignore` covers them. They appear beside a `.docx` that is open in an editor,
  and validation used to fail with "asset templates/~$nuscript-reference.docx has no
  description" on any machine where a maintainer had the master open.

- Versions: `templates/manuscript-reference.docx` 1.1.0, `filters/lineno-docx.lua`
  1.0.2, recipe `manuscript-obsidian` 1.2.0, bundles `manuscript-obsidian` 1.2.0 /
  `demo-obsidian` 1.0.2 (it ships `lineno-docx.lua`) / `full` 1.0.3.

## 1.0.7 — 2026-09-08

The Word manuscript route (`manuscript-obsidian`) was shipped at `tier: core` but was
really a copy of the `demo-obsidian` demo route: it borrowed the demo's Chinese-thesis
Word master, never used any of that master's named styles, and its build sample was
byte-identical to the demo's — so no golden ever exercised the one filter that made it
different. This release finishes it.

- **New `templates/manuscript-reference.docx`** (1.0.0) — an English-journal submission
  master: Times New Roman 12 pt, double-spaced, left-aligned, no first-line indent,
  1-inch margins, three-line tables, and named styles for the whole title block
  (`Title`, `Author`, `Affiliation`, `Corresponding`, `Abstract Title`, `Abstract`,
  `Keywords`). It is **generated**, not hand-saved: `scripts/mk-manuscript-reference.mjs`
  derives it from pandoc's own default reference doc plus a set of reviewable XML
  patches, and `--check` (wired into CI) asserts the committed file still holds what
  that source produces — comparing zip entry content rather than bytes, since deflate
  output is not stable across zlib builds. `templates/demo-reference.docx` is unchanged and
  `demo-obsidian` keeps using it.

- **`filters/manuscript-docx.lua` → 1.1.0.** Fixes a crash: the guard on
  `meta.abstract.t == "MetaBlocks"` is dead on pandoc 3.x (Lua receives a `Blocks` list
  with no `.t`), so any note with a block-scalar `abstract: |` died with
  `object has no __toinline metamethod`. Metadata is now dispatched on
  `pandoc.utils.type`. Every emitted block is wrapped in a `custom-style` div naming a
  style in the reference doc, instead of a bare `Header(1)` and `custom-style: Normal`
  — so layout is now entirely the master's job. Also joins multi-affiliation authors
  properly (`affiliation: [1, 2]` rendered as `12`), joins several corresponding
  authors onto one `* Correspondence:` line instead of repeating a starred line each,
  and no longer prints a `Correspondence:` line for a `corresponding:` value that is
  not an address. It also stopped dropping content for the looser frontmatter shapes
  people actually write: `authors: [Ada, Alan]` as plain strings used to render an
  author line of just `", "`, `affiliations: [Dept A, Dept B]` produced empty
  paragraphs, a scalar `keywords: water governance` came out as
  `Keywords: water;  ; governance`, and a note carrying only pandoc's standard
  `author:` lost its byline entirely (the key was cleared but never rendered).

- **`filters/cjk_format.lua` → 1.0.1.** Rule (e) ("space after Latin punctuation") had
  no CJK-context guard, so in all-Latin text it rewrote `song@gea.mpg.de` →
  `song@gea. mpg. de` and `doi:10.1038/x` → `doi: 10.1038/x`. Every English manuscript
  exported through the docx route shipped broken corresponding-author emails. The rule
  now applies only to strings that actually contain a Han character, and emails, URLs
  and DOIs are skipped outright. Mixed CJK/Latin typesetting is unchanged.

- **`defaults/manuscript-obsidian.yaml`** — points at the new master; adds `div.lua` and
  `block_ids.lua` (hidden divs, `%% … %%` drafting notes and trailing `^blockid`s used
  to print verbatim into the file you send a co-author); adds `lineno_default.lua` so
  line numbers are on by default and still switchable with `lineno: false`, matching the
  PDF route and the description the recipe already advertised; extends `from:` with
  `mark`, `tex_math_single_backslash` and `autolink_bare_uris` to match the PDF route;
  adds `reference-section-title: References` so the Word bibliography gets a heading
  like the PDF route's; and spells the cross-reference prefixes as lists
  (`[Figure, Figures]` / `[Table, Tables]`) so `[@fig:a; @fig:b]` renders "Figures 1, 2"
  instead of "Figure 1, 2". `figures-at-end` stays opt-in.

  Note on `crossrefYaml`: pandoc expands `${USERDATA}` only in path-typed keys
  (`template`, `reference-doc`, `filters`, `csl`), not in `metadata:` values, so
  `crossrefYaml: ${USERDATA}/defaults/crossref.yaml` never resolves and pandoc-crossref
  silently falls back to its built-ins — on this route and on the PDF routes alike. The
  prefixes above are what actually takes effect; equation references stay at
  pandoc-crossref's default `eq. 1`, matching the PDF route's current behaviour
  (`eqnPrefixTemplate` only does variable substitution when read from crossref's own
  YAML file, so it cannot be set through metadata). Tracked separately.

- **`filters/lineno-docx.lua` → 1.0.1.** The section it injects for line numbering is
  the document's *first* `sectPr`, so it governs the body and the reference doc's own
  `sectPr` only governs the empty trailing section — and OOXML section properties do
  not inherit backwards. It carried only `lnNumType`, so a line-numbered export threw
  away the master's paper size and margins and let Word re-page the manuscript by its
  local default (A4 plus Chinese-locale margins on a Chinese Word). That branch was
  nearly unreachable before, but this release turns line numbers on by default, which
  would have made it the normal case and quietly broken the "1-inch margins" this
  recipe promises. The injected section now carries `pgSz`/`pgMar`, taken from the new
  `docxPage` metadata in each docx route's defaults (values mirror that route's
  master), and line numbering starts at 1 rather than 0. `demo-obsidian` gets the same
  metadata, so `lineno: true` there keeps `demo-reference.docx`'s 3 cm margins.

- **`scripts/build-recipe.mjs`** — pass `--resource-path <sampleDir>`. Pandoc resolved
  sample images against the repo root, so a figure beside `sample/input.md` degraded to
  alt text with only a warning and exit 0; no recipe golden could cover figures. All
  nine existing goldens are byte-identical with the flag.

- **New `manuscript-obsidian` sample and golden.** Covers authors, multi-affiliation
  superscripts, corresponding email, block-scalar abstract, keywords, a citation (inline
  CSL-JSON, no bib file needed), two numbered figures with a real PNG and a plural
  cross-reference, a captioned table, an equation, `==highlight==`, and the email/DOI and
  Obsidian-syntax cases above. The
  golden moved deliberately; `demo-obsidian`'s did not.

- `package.json` gains `check:versions`; `validate.yml` gains the master `--check` step.

- **Releases now publish an unversioned alias for every bundle** (`full.zip` beside
  `full-1.0.2.zip`). The README has always told users to paste
  `…/releases/latest/download/full.zip` into the plugin, and that file never existed —
  the assets were only ever `<id>-<version>.zip`, so anyone who worked around it by
  pinning the versioned URL would have started getting 404s the moment a bundle version
  moved, which is exactly what this release does to `full`, `manuscript-obsidian` and
  `demo-obsidian`. `index.json` keeps pointing at the versioned name, which is what the
  `sha256` is pinned to.

## 1.0.6 — 2026-08-03

- Tooling: bump the CI toolchain to **pandoc 3.10.1 + pandoc-crossref 0.3.25** (was 3.8.2 /
  0.3.22b) so validation runs the pandoc version users actually run — 3.8.2 emits the older
  empty `\LTcaptype{}` for uncaptioned tables and could not reproduce the `No counter 'none'
  defined` class of bug fixed in 1.0.5. All recipe goldens were regenerated with the new pair
  and are byte-identical to the previous ones (no sample exercises the differing construct).
  **No published asset changed** — every asset/bundle keeps its version; this release tag is
  purely a publish snapshot.

## 1.0.5 — 2026-08-02

- Fix `! LaTeX Error: No counter 'none' defined.` when exporting a document whose **first
  table has no caption**. Pandoc ≥ 3.9 wraps uncaptioned tables in `\def\LTcaptype{none}`,
  which references a `none` counter that pandoc's *own* default template provides but our
  custom templates did not. Added `\newcounter{none}` next to the `longtable` load in every
  shipped template that loads it — `paperbell.latex`, `eisvogel.latex`, `scribe.tex`,
  `cover_letter.latex`, `cover_letter_template.latex`, `responseletter.sty` — each bumped to
  `1.0.1`, along with the bundles that carry them (`paperbell`, `paperbell-windows`, `pdf`,
  `cover_letter`, `response-letter`, `full`). Backward compatible: older pandoc emits
  `\LTcaptype{}` and never touches the counter. (Captioned tables never reproduced this,
  which is why it shipped unnoticed.)
- **Who this reaches:** the plugin only offers updates for assets it recorded in
  `installed.json`. Users who installed via the legacy "paste a zip URL" path or a vault
  sync have the files on disk but are **not** tracked, so they will not be offered this fix —
  they must (re)install from the marketplace once. For a correctness fix, that is most users.

## 1.0.4 — 2026-07-08

- Docs-only publish snapshot: added the bilingual (EN + ZH) contributor guide to the README.
  No asset content changed; all assets stayed at their own versions.

## 1.0.3 — 2026-07-08

- Per-asset independent versioning: every asset/recipe/bundle carries its **own** semver
  `version` (in `catalog/assets.yaml` and the manifests), decoupled from the release tag.
  Assets reset to their true `1.0.0` (content unchanged since 1.0.0); the release tag is
  now just a publish snapshot. Fixes all assets reporting the repo version. `check-versions`
  now asserts semver validity instead of matching the tag.

## 1.0.2 — 2026-07-08

- Add `cslStyles` to `index.json` — curated citation styles resolved on demand from the
  official [CSL project](https://github.com/citation-style-language/styles) (CC BY-SA
  3.0); `apa`/`nature`/`pnas` are also bundled offline. CSL content is no longer
  maintained in-repo beyond those offline defaults (`catalog/csl-styles.yaml`).

## 1.0.1 — 2026-07-08

- Document every asset: bilingual (EN + ZH) `title`/`description` for all 49 leaf assets
  (`catalog/assets.yaml`) and the recipes, injected into `index.json`; `validate` now
  fails if any asset is undocumented.

## 1.0.0 — 2026-07-08

Initial release.

### Assets
- 9 user-facing recipes: `paperbell`, `paperbell-windows`, `pdf`, `cover_letter`,
  `response-letter`, `response-letter-docx`, `demo-obsidian`, `manuscript-obsidian`,
  `beamer`.
- 32 Lua filters, 12 LaTeX/Word templates, 4 CSL styles, a shared `crossref` include,
  and `preamble.sty`.
- `full` bundle (legacy all-in-one) plus one bundle per recipe.

### Tooling
- `build-index` / `pack-bundle` / `validate` with a shared `lib/`; each recipe's
  `requires` closure is auto-derived from its `defaults/*.yaml`.
- Quality control: static security scan, PR-scope gate, and golden-fingerprint
  regression (`build-recipe`).
- CI: `validate` (PR smoke), `build-test` (nightly full render), `release` (tag).
- MIT license for the project's own assets; `NOTICE` preserves vendored licenses
  (Eisvogel BSD-3, CSL CC BY-SA 3.0, latex-div Public Domain, moderncv LPPL).
