Load this file at workflow step 6 (Review the dimensions).

# Markup and Sphinx starter-pack conventions

Judge the page by its own format. Many Canonical projects are built on the Sphinx
starter pack (<https://github.com/canonical/sphinx-docs-starter-pack>); its conventions
apply only where the project's `conf.py` and siblings show the project follows them.
A construct whose extension `conf.py` does not enable is a finding; a convention whose
extension is absent is not owed.

## MyST Markdown (`.md`)

`[must-fix]`:

- Every code fence and colon fence is closed, with a matching fence length.
- A directive is written as MyST (```` ```{note} ```` or `:::{note}`); a bare rST
  directive (`.. note::`) in a `.md` file renders as literal text, unless it sits in an
  `{eval-rst}` block.
- A role is written `` {ref}`label` ``; rST role syntax (`` :ref:`label` ``) renders as
  literal text.
- `:::` colon fences are used only when the `colon_fence` MyST extension is enabled
  (`myst_enable_extensions` in `conf.py`).
- One H1 per page, and the heading ladder never skips a level.

`[should-fix]`:

- ATX headings (`#`), never setext (`===` / `---` underlines); the starter pack's
  pymarkdown config enforces `heading-style: atx`.
- Blank lines around headings, fences and lists; a heading starts at the left margin
  and has a space after its `#`s.
- No trailing `.`, `,` or `;` at the end of a heading.
- One table style per page (pipe tables, or `{list-table}` for complex cells), and
  tables are never used for layout.
- Labels for cross-references are `(label-name)=` directly above a heading, in lower
  case with hyphens, matching the siblings' prefix convention.
- A code block declares its language (` ```bash `, ` ```yaml `) for highlighting.
- Commands with no output shown are not prefixed with `$` (pymarkdown
  `commands-show-output`).
- No empty links (`[]()` or `[text]()`).

## reStructuredText (`.rst`)

`[must-fix]`:

- Every heading underline (and overline, when used) is at least as long as the title
  text, and the page uses one consistent adornment ladder matching its siblings.
- Directive bodies are indented consistently (three spaces by convention), with a blank
  line between the directive's options and its body.
- No MyST syntax (```` ``` ````, `:::`, `{ref}`, `(label)=`) anywhere: it renders as
  literal text.
- Inline markup is closed and separated by whitespace or punctuation (`` ``code`` ``,
  `*emphasis*`, `` `link <url>`_ ``).
- Labels are `.. _label-name:` followed by a blank line and then the heading.

`[should-fix]`:

- `code-block` (or the project's equivalent) with a language, not a bare `::` literal
  block, for code the reader copies.
- Anonymous links (`` `text <url>`__ ``) for one-off external links, so duplicate link
  text does not produce "Duplicate explicit target name" warnings.
- Lists and tables separated from surrounding paragraphs by blank lines.

## Sphinx and starter-pack conventions (both formats)

- **Cross-references**: link other pages in the docs set with `{ref}`/`:ref:` to a
  label, or `{doc}`/`:doc:` to a path, not a hard-coded URL to the published site.
  `[should-fix]`.
- **Toctree**: the page is in a toctree, or is marked `orphan` (MyST front matter
  `orphan: true`; rST `:orphan:` as the first line). An unlisted, unmarked page is
  `[should-fix]`: Sphinx warns, and readers cannot navigate to it.
- **Terminal blocks**: where the project enables `sphinx_terminal`, commands with
  output use the `terminal` directive, which separates input from output and keeps the
  command copyable. Where the extension is absent this is not owed.
- **Includes**: `{include}` / `.. include::` and `literalinclude` paths resolve from the
  page's own directory (or the docs root for an absolute path starting with `/`).
- **Project-defined roles and substitutions**: roles such as `vale-ignore` and
  `woke-ignore` (the starter pack defines them in `conf.py`) and intersphinx
  `external+…` roles are fine when the project defines them. Text inside them is
  skipped by the style, spelling and inclusive-language checks.
- **Front matter**: MyST pages may set `myst:` `html_meta` with a `description`; when
  the siblings all carry one and this page does not, it is a `[nit]`.
- **Spelling exceptions**: a technical term the spelling check rejects belongs in the
  project's custom word list, not wrapped page by page; suggest the word list.
