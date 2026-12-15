# Changelog

## 1.2.0

15 December 2026.

- Code, tables and figures stay on the text edge. They used to bleed 5rem into both margins from 62rem, which added a second left edge, and between about 992 and 1044 px (or wider with the review sidebar open) the margin was narrower than the bleed, so a block started off the page and the page scrolled sideways. Only a block marked `md-bleed` leaves the column now, and never by more than the margin that is there.
- Vertical space follows the heading order. A body `h1` (a part) has 4 lines above it instead of 1, and its first `h2` follows at 1 line instead of 2. A rule takes 1 line either side instead of 2, and a heading straight after it 1 line, so a rule between sections no longer leaves a five-line gap. The browser's own margins below headings and paragraphs no longer leak through: a heading is followed by its text at the designed half line (it was 0.74), and a code block after a paragraph has the full line a table has (it was 0.62).
- Code lines and table rows are three quarters of a text line, so the text after a block lands back on its register. Code blocks are padded by half a line.
- In Patina's notes layout (a wide window and a document with footnotes) paragraphs were a line and a half apart instead of one, because grid items keep the browser's margins uncollapsed; they are one line apart now. A run-in heading (`md-runin`) and its paragraph take one line above, as paragraphs do, instead of the browser's 1em. An alert or quotation directly after a heading sits half a line below it, not the 1em of its first paragraph.
- Commenting in the review edition is rewritten. Select a passage and start typing: the passage is underlined, the line carries on into the comments column, and the comment is written on that line, level with the passage. No button over the text and no **Save comment**: every keystroke is saved, **Esc** or a click elsewhere closes, **Cancel** throws the comment away with **Undo**. Typing straight after a selection no longer scrolls the page.
- On phones, tablets and narrow windows a comment field docks at the foot of the screen with a line from the passage down to it. The keyboard appears only on a tap into the field, and the page scrolls only when the passage would be covered.
- Comments are kept in the browser as they are written, for that exact file, so a closed tab loses nothing; a file only read keeps nothing. **Save a copy** still makes the file one sends back.
- Merged comments are checked more strictly: a selector, body, name or date of the wrong type is ignored, in the browser and in `scripts/annotations.mjs`, instead of stopping the comment layer.
- Your own comments open for editing on a click; a colleague's only come forward, with **Edit** among its actions. **Delete** has Undo instead of a confirmation, and works on a single reply. A name entered later goes to your anonymous comments.
- Commented passages are marked with drawn lines instead of the CSS Custom Highlight API, so the marks show in every current browser.
- `scripts/review-test.js` drives the review edition in Chromium: 50 checks over http and `file://`, on a wide screen and at phone size.

## 1.1.2

14 October 2026.

- `make install` ends with a report instead of the copy commands: where the files went, which Pandoc runs them and whether it was built with HTTP support (probed offline), other Pandoc copies on the `PATH`, whether `mmdc` draws diagrams, and a test render of a review edition with the installed files, which fails the install if the comment layer would not run. `V=1` prints the commands. `scripts/install-report.sh`; the smoke workflow runs it on Linux.
- `make install` writes `satzspiegel-gfm-local.yaml` too; the closing line had always promised a `-local` variant of each defaults file.

## 1.1.1

14 October 2026.

- Review editions rendered with Pandoc 3.12 from the local defaults (`-d satzspiegel-review-local`, and every `make review`) opened without the comment layer. Pandoc 3.12 embeds a local script as a percent-encoded `data:` URL and leaves `#` unencoded, so the browser cut the script at its one `#` and stopped on a syntax error. The script no longer contains a `#`, and `make check` now decodes the embedded script the way a browser does and fails unless it is complete (`scripts/embedded-script.py`), which also accepts the `application/javascript` type Pandoc 3.12 writes for fetched scripts.

## 1.1.0

17 September 2026.

- Diagrams at render time. A fenced `mermaid` block is drawn by mermaid-cli through the Pandoc project's diagram filter (pandoc-ext/diagram 1.2.0, shipped unmodified as `pandoc/filters/satzspiegel-diagram.lua`, MIT, checksum verified in `make check`) and written into the page as an SVG data URI inside `figure.md-diagram`. No script is added to the page, a linked page needs no extra file, and a review edition keeps the diagram's labels out of its text index. The diagram takes the theme's paper, ink, rule and spot, with system faces. Without `mmdc` the block stays a code block and Pandoc says once how to install it. Results are cached in `~/.cache/pandoc-diagram-filter`. A diagram keeps its drawn size and scrolls inside its figure when wider than the column, so labels are never shrunk below reading size.
- Figures take the block spacing every other block has; `.md figure { margin-block: 0 }` sat in a later cascade layer and had been cancelling it.
- The `repo` variable puts a link to a GitHub repository and GitHub's star button into the running head; meant for web pages, not for documents you send, because the button loads a script from `buttons.github.io`.
- Pages rendered by the Makefile link their stylesheets with a content hash in the query, so a fresh page never pairs with a cached older stylesheet.
- The README is shorter and in the first person, shows the review edition in a screenshot, and carries the install commands for macOS, Linux and Windows.
- The Pages workflow grants permissions per job; the build, which installs npm packages, cannot deploy.

## 1.0.0

First public release. Two themes, Patina (default) and Archive, over one component layer, with self-hosted OFL typefaces and Pandoc integration (template, defaults files, Lua filter).

The review edition (`pandoc -d satzspiegel-review`): a self-contained file whose readers can comment on passages, reply, save a copy with the comments inside as W3C Web Annotations, and merge returned copies. `scripts/annotations.mjs` reads the comments back on the command line.

Decisions adopted from the design plates:

- Numbered code lines are blocks with an inline-block counter, so a line may hold any number of syntax tokens.
- Comments in code are muted ink, not faint ink; every text colour is at least 4.5 : 1.
- Syntax highlighting is one forme: keyword in ink by weight, string and number in muted ink, name in the spot.
- Code blocks sit between two rules; no four-sided box.
- Diff lines tint the full row; added lines take the spot.
- Alerts are single-forme by default; the five tones are opt-in with `md--tinted-alerts`.
- Compact tables fit their content and stay on the text edge instead of stretching short columns across the page.
- Legal numbering counters are right-aligned so the period stays in one column past nine.
- `.md--indent` offers the book paragraph model (first-line indent, no space) as an opt-in class.
- The section pause is a short centred hairline in Patina and a full hairline in Archive; neither text face carries an ornament glyph, and a fallback dingbat is worse than a rule.
- Faint ink was raised in both palettes so list markers pass contrast.
- Class maps cover Pandoc (skylighting), Prism, highlight.js and Shiki's css-variables theme.
- GitHub Pages is built by a workflow from `make site`; the template links the typefaces only when told where they are.
- Hardening: the annotation payload escapes every `<`; merged items are validated; the font fetcher verifies host, status and WOFF2 signature and writes `fonts/SHA256SUMS`; `make check` and `make verify-fonts`; CI pins its action by commit and Pandoc by checksum; `make uninstall` refuses to run with empty paths; `install.ps1` for Windows.
- The README is written as a landing page, problem first, with the review loop as a diagram; the reference material moved to `docs/usage.md`. `readme-review.html` ships as the README's own review edition.
- `fonts.css` is linked by the template rather than imported by the stylesheet, so `-V nofonts` (or the `satzspiegel-review-light` defaults) produces a self-contained file of about 90 KB in system fonts instead of 1.1 MB.
- Every page ends with a faint colophon linking to the repository; `-V nocolophon` removes it.
- IBM Plex Mono is served as `Satzspiegel Mono`, because a subset is a Modified Version under the OFL and may not carry the Reserved Font Name "Plex".
