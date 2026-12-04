Load this file at workflow step 4 (Detect and run the local checkers).

# Local checkers: the fixed list

These five checkers are the **only** commands this skill may run beyond read-only
inspection. Nothing else runs: no `make install`, `make html`, `make pa11y`, `make run`,
`pip`, `npm`, `snap`, `apt`, `vale sync`, any `--fix` or `fix` mode, or a command
assembled from other flags. When a checker is not available exactly as described here,
it is not run, and the review says why.

Throughout, `D` is the docs root (the directory holding `conf.py`), `P` is the page's
path relative to `D`, `PAGE` is its absolute path, and `R` is the repository root
(`git -C "$D" rev-parse --show-toplevel`, or `D` when that fails).

## Detection (read-only)

Run only these, and only to decide availability:

```bash
ls "$D"/Makefile* 2>/dev/null
grep -nE '^(vale|spelling|linkcheck|woke|lint-md)[[:space:]]*:' "$D"/Makefile* 2>/dev/null
grep -n 'CHECK_PATH' "$D"/Makefile* 2>/dev/null
grep -nE 'sphinxcontrib\.spelling' "$D/conf.py"
command -v vale woke sphinx-build pymarkdownlnt markdownlint-cli2 markdownlint make
ls "$D"/.venv/bin/{vale,sphinx-build,pymarkdownlnt} 2>/dev/null
```

And `Glob` for config files, in `D`, `D/_dev`, `D/.sphinx` and `R`:

- Vale: `.vale.ini`, `vale.ini`
- pymarkdown: `.pymarkdown.json`, `.pymarkdown.yaml`
- markdownlint: `.markdownlint.json`, `.markdownlint.jsonc`, `.markdownlint.yaml`,
  `.markdownlint.yml`, `.markdownlint-cli2.jsonc`, `.markdownlint-cli2.yaml`
- woke: `.woke.yaml`, `.woke.yml`, `.wokeignore`

A binary under `D/.venv/bin/` counts as installed; the command then uses that path.

## Choosing the one command per checker

For each checker, pick the **first** form that is available, and show only that one
command in the question:

1. **The project's Makefile target**, when the Makefile defines it: it is the project's
   own definition of the check. Add `CHECK_PATH="$P"` only when the Makefile references
   `CHECK_PATH`; without it the target checks the whole doc set, and the question says
   so.
2. **The direct command**, when the binary is installed and the config it needs exists.

A checker with neither is unavailable; name the missing piece ("no `vale` target and no
`vale` binary").

## C-1 Vale (Canonical style rules)

- Make: `make -C "$D" vale CHECK_PATH="$P"`
- Direct: `vale --config="<vale config>" --output=line "$PAGE"`
- Side effects, make form: the first run creates `D/.venv` and installs the docs
  requirements with pip (network). When the Vale config is missing, it clones
  `canonical/documentation-style-guide` into `D/_dev` (network, writes files). It writes
  filter files under `D/_dev/styles/`, and temporarily appends the project word list to
  the Vale vocabulary `accept.txt`, restoring it at the end; an interrupted run can
  leave the vocabulary modified.
- Side effects, direct form: none; it reads only. If Vale reports that its styles are
  missing, the run failed: report `(not run — Vale styles not installed)` and never run
  `vale sync`.
- Note: the starter pack's `make vale` shows `error`-level alerts only, excluding
  spelling and repeated words; the direct form shows every level the config enables.
- Output: `path:line:col:rule:message` (direct) or Vale's table (make). Map each alert
  to the rulebook id named by its rule (for example `Canonical.007-Headings-sentence-case`
  → CS-05). Priority from its level: `error` → `[must-fix]`, `warning` → `[should-fix]`,
  `suggestion` → `[nit]`. Origin marker: `(vale: <rule>)`.

## C-2 Spelling

- Make: `make -C "$D" spelling CHECK_PATH="$P"`
- Direct (only when `conf.py` enables `sphinxcontrib.spelling`):
  `T=$(mktemp -d) && sphinx-build -b spelling -q "$D" "$T"; find "$T" -name '*.spelling' -exec cat {} +; rm -rf "$T"`
- Side effects, make form: as C-1's make form (in the current starter pack, `make
  spelling` is Vale filtered to `Canonical.000-US-spellcheck`). Older starter packs
  define it differently; the target is still the project's own check.
- Side effects, direct form: builds the whole doc set into a temporary directory and
  deletes it; nothing in the project is written. It can take minutes.
- Output: each misspelled word with its line. Dismiss words in the project vocabulary,
  product names and identifiers. A real misspelling is CS-01 `[must-fix]`; a correctly
  spelled technical term the checker rejects is dismissed with the suggestion to add it
  to the project word list, which the review may mention once beside the tally.
  Origin marker: `(spelling)`.

## C-3 Link check

- Make: `make -C "$D" linkcheck`
- Direct: `T=$(mktemp -d) && sphinx-build -b linkcheck -q "$D" "$T"; cat "$T/output.txt"; rm -rf "$T"`
- Side effects, both forms: checks every external link in the **whole doc set** over
  the network, which can take minutes and send many requests. Make form: may create
  `D/.venv` and install with pip as C-1, and writes `D/_build/`. Direct form: writes
  only to a temporary directory, then deletes it.
- Output: keep only lines for this page (each line starts with the source path
  relative to `D`, which is `P`, then `:<line>:`). `[broken]` → LR-7 `[must-fix]`. `[redirected …]` → LR-7 `[nit]`, suggesting
  the final URL. Timeouts, `429` and other rate-limit or transient errors are dismissed
  as "inconclusive; check by hand". Origin marker: `(linkcheck)`.

## C-4 Inclusive language (woke)

- Make: `make -C "$D" woke CHECK_PATH="$P"`
- Direct: `woke "$PAGE"` (woke reads `.woke.yaml` and `.wokeignore` from the working
  directory; run it from `R`).
- Side effects, make form: as C-1's make form (in the current starter pack, `make woke`
  is Vale filtered to `Canonical.400-Enforce-inclusive-terms`). Direct form: none.
- Output: each term with its line → IL-1 `[must-fix]`, dismissing the exemptions listed
  under IL-1 in `references/canonical-style.md`. Origin marker: `(woke)`.

## C-5 Markdown lint (MyST pages only)

Not offered for a `.rst` page. Without a project config the generic rules misfire on
MyST, so the direct forms require one.

- Make: `make -C "$D" lint-md CHECK_PATH="$P"`
- Direct, pymarkdown: `pymarkdownlnt --config "<pymarkdown config>" scan "$PAGE"`
- Direct, markdownlint: `markdownlint-cli2 "$PAGE"`, or `markdownlint "$PAGE"` when only
  the older CLI is installed.
- Side effects, make form: may create `D/.venv` and pip-install `pymarkdownlnt`
  (network). Direct forms: none; they read only.
- Output: `path:line:col: rule-id: message`. `no-alt-text` / `MD045` → AX-1
  `[must-fix]`. `heading-style` / `MD003`, `no-trailing-punctuation` / `MD026`,
  `blanks-around-*` / `MD022`, `MD031`, `MD032`, `commands-show-output` / `MD014`,
  `no-empty-links` / `MD042` and any other rule → markup `[should-fix]`. An alert on a
  MyST construct (a directive fence, a role, a `(label)=` target, front matter) is
  dismissed as a false positive. Origin marker: `(pymarkdown: <rule>)` or
  `(markdownlint: <rule>)`.

## Running

- Run each approved command from the directory shown, with no pager, capturing stdout
  and stderr together.
- A non-zero exit that comes with alerts is a normal result. A non-zero exit with no
  alerts and an error (missing tool, missing config, network failure, build error) means
  the checker did not run: report `(not run — <reason>)` with the error in a fenced code
  block, and do not try another form.
- Keep only results for the reviewed page. Never act on results for other pages beyond
  noting their count when the command checked the whole doc set.
