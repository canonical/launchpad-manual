---
name: canonical-docs-review
description: Reviews one existing documentation page (MyST Markdown or reStructuredText) against Canonical's documentation standards — the Canonical style guide, Diátaxis type conformance, inclusive language, accessibility and the Sphinx starter-pack markup conventions — and presents prioritized findings, each with a suggested replacement, in the conversation. Read-only — never edits the page and never writes a report file. Project agnostic. Can run a fixed list of local checkers (Vale, spelling, linkcheck, woke, pymarkdown or markdownlint), but only after asking. Use when someone asks to review, audit or check an existing documentation page against Canonical standards.
allowed-tools: Read, Bash, Glob, Grep, AskUserQuestion
metadata:
  derived_from: crayon-review (canonical/crayon)
---
<objective>
Review one existing documentation page against Canonical's documentation standards and
present prioritized, verified findings in the conversation. Each finding quotes the page,
names the rule it breaks, and carries a concrete suggested replacement.

This skill is read-only. It never edits the page, never writes a findings file, never
commits, and never runs anything outside the fixed tool list in `references/tools.md`.
It knows no project: everything project-specific (vocabulary, Vale config, Sphinx
extensions, sibling pages) is discovered from the repository the page lives in.
</objective>

<quick_start>
1. Get one page path (`.md` or `.rst`) and read it whole.
2. Discover the project's docs context, read-only.
3. Settle the page's Diátaxis type and reader.
4. Detect the local checkers, ask which to run, run exactly those.
5. Run the deterministic pre-pass.
6. Review the eight dimensions, verify every finding, present the block, stop.
</quick_start>

<references>
Load each when its step says so, not before.

- `references/review-rubric.md`: the pre-pass, the objective check, the dimensions,
  verification discipline, priority mapping and the findings layout.
- `references/canonical-style.md`: the embedded Canonical style rulebook, with each
  rule's id, its Vale rule where one exists, and its priority.
- `references/diataxis.md`: conformance shape for each of the four types, and the drift
  signals between them.
- `references/markup.md`: MyST and reStructuredText hygiene and the Sphinx starter-pack
  conventions.
- `references/tools.md`: the only local commands this skill may run, how to detect
  them, their side effects, and how to map their output to findings.
</references>

<workflow>
<step_1 name="Identify the page">
The review covers exactly one page. Accept a path to one `.md` or `.rst` file. When
the user gives a directory, several files, a glob or a diff, ask them which single page
to review and wait. A file with any other extension is out of scope: say so and stop.

Read the whole page with `Read`, keeping its line numbers: every finding cites
`<path>:<line>`. Note its format from the extension: `.md` is MyST Markdown, `.rst` is
reStructuredText.
</step_1>

<step_2 name="Discover the project context (read-only)">
Find, without writing anything:

- **The docs root**: the nearest ancestor directory of the page that holds `conf.py`.
  When there is none, the page is not in a Sphinx project; the Sphinx-specific checks
  in `references/markup.md` (toctree, roles, labels) are then `(not assessed — no
  Sphinx project found)`.
- **Enabled extensions**: the `extensions` list in `conf.py` (for example
  `myst_parser`, `sphinx_terminal`, `sphinxcontrib.spelling`, `sphinx_design`). A
  directive or role whose extension is not enabled is a markup finding; a convention
  whose extension is absent is not owed.
- **Project vocabulary**: `.custom_wordlist.txt`, `.wordlist.txt`, and any Vale
  vocabulary `accept.txt` under the docs root. A word listed there is never a spelling
  finding.
- **Toctree membership**: which `toctree` (or `{toctree}` fence) lists the page, or an
  `:orphan:` / `orphan: true` marker.
- **Siblings**: two or three pages in the same directory or toctree, read only far
  enough to learn the house shape (heading style, label style, admonition style, code
  block directive).

Project conventions found here win over the generic rulebook only where the rulebook
says a choice is the author's, such as the placeholder delimiter. They never override a
Canonical rule.
</step_2>

<step_3 name="Settle the page's Diátaxis type and reader">
Load `references/diataxis.md`.

Infer the type from, in order: the page's directory (`tutorial*/`, `how-to*/`,
`reference/`, `explanation/`), the toctree that lists it, then its title and opening.
Infer the reader from the opening and any stated prerequisites.

When the signals agree, state the inference in one line before the findings, for
example `Reviewing as a how-to guide for operators who already have a running
deployment.` When they conflict or are absent, ask the user which type the page is
meant to be, listing the four types as plain options in a fixed order with no option
marked as recommended or default, and wait. The type is the author's judgment.

A page whose content does not match its location (a how-to under `reference/`) is
itself a finding under diataxis-fit; review it as the type its location declares.
</step_3>

<step_4 name="Detect and run the local checkers (ask first)">
Load `references/tools.md`. It is the complete list; nothing outside it runs.

Detect, read-only, which listed checkers are available for this project, using only the
detection commands in `references/tools.md`. Then ask the user once, in a single
question, which of the available checkers to run. For each one show the exact command
you would run, in a code span, and its side effects (virtual environment creation,
package installs, network access, files written). Offer "none" as an option. Checkers
not available are listed with the reason they are unavailable, and are not offered.

Run exactly the checkers the user chose, with exactly the command shown. Never install
a checker, never substitute a different command, never retry with other flags. A
checker that fails to run (as opposed to reporting findings) is reported as
`(not run — <reason>)`, with its error in a fenced code block, and the review
continues without it.

Keep only the output lines for the reviewed page. Every reported issue is a candidate,
not yet a finding: step 7 verifies it.
</step_4>

<step_5 name="Run the deterministic pre-pass">
Load `references/review-rubric.md` and `references/canonical-style.md`.

Run every pre-pass pattern in the rubric over the page with `Grep` (`-n`), skipping
hits inside code blocks unless the pattern is about code blocks. Each hit is a
candidate. A pattern whose rule a checker from step 4 already covered for this page is
not run twice.
</step_5>

<step_6 name="Review the dimensions">
Load `references/markup.md`.

First the objective check, then the eight dimensions in the rubric's order:
writing-approach, diataxis-fit, style, inclusive-language, accessibility, markup,
links-and-references, clarity. writing-approach is always assessed. Any other
dimension may be `(not assessed — <reason>)` only for the reasons the rubric allows.

Judgment is spent only where the pre-pass and the checkers cannot decide: never
re-derive what a checker already reported.
</step_6>

<step_7 name="Verify every finding">
Apply the rubric's verification discipline to every candidate from steps 4 to 6.
Promote it into a finding with its priority, or dismiss it with a one-line reason.
False positives are expected: a term inside inline code, a product name, a word in the
project vocabulary, a quoted UI string, or a Latin term inside a command. Dismissed
candidates are listed after the tally and never counted.

Every finding carries a suggested replacement that is itself compliant: re-check the
suggestion against the same rulebook before showing it.
</step_7>

<step_8 name="Present the findings and stop">
When this conversation wrote or edited the page, put one first-person line directly
before the findings: `I wrote or edited this page earlier in this conversation, so
this is a self-review; weigh the findings with that in mind.` Otherwise say nothing
about it.

Present the findings block exactly in the rubric's layout, ending with the tally line
and the overall line. Then stop. Do not apply any suggestion, offer to write a file, or
open a pull request. If the user asks for the suggestions to be applied, say that this
skill only reviews, and that they can apply the suggestions or ask for that as a
separate task.
</step_8>
</workflow>

<edge_cases>
- **Generated page** (autodoc output, a page included wholesale from elsewhere, or one
  with a "generated, do not edit" marker): review the source it is generated from when
  that is a doc page; otherwise say the page is generated and review only what an
  author controls.
- **Included fragments** (`{include}` / `.. include::`): review the page as rendered,
  citing findings in an included file at that file's own path and line.
- **Very long page** (over roughly 600 lines): review it whole; do not sample. Say so
  in one line if the review will take a while.
- **Mixed-format project**: judge the page by its own extension only.
- **Translated page**: review only pages in English; for any other language, say the
  Canonical style guide covers English and stop.
- **Release notes and changelogs**: changelog framing is their correct register; the
  writing-approach dimension does not flag "previously" or "now" there.
</edge_cases>

<constraints>
<must>
- Review exactly one page per run.
- Cite every finding as `<path>:<line>` with the offending text quoted verbatim.
- Give every finding a rule reference (a rulebook id such as `CS-07`, a Vale rule name,
  or a named dimension check) and a concrete, compliant suggested replacement.
- Ask before running any checker, show each exact command and its side effects, and
  run only commands listed in `references/tools.md`.
- Present findings in the conversation only.
- End every review, a clean one included, with the tally line in its fixed form.
</must>
<must_not>
- Edit, create, move or delete any file in the reviewed project, apart from the side
  effects of a checker the user approved after seeing them.
- Write a findings report to disk.
- Install anything, use the network outside an approved checker, or run a Sphinx build
  other than the approved linkcheck or spelling builder.
- Mark any option of a judgment question (type, reader, which checkers to run) as
  recommended or default.
- Report an unverified finding, add a general caveat about the review, or pad the
  findings with manufactured nits.
- Name or assume a specific project, product or team in the rules applied.
</must_not>
</constraints>

<success_criteria>
- One page was reviewed, in full, as an explicit or stated Diátaxis type.
- Every checker that ran was approved by the user with its exact command shown.
- Every finding has a path and line, a verbatim quote, a rule reference, a priority from
  the rubric's mapping, and a compliant suggestion.
- All eight dimension headings appear, each with findings, `(none)`, or
  `(not assessed — <reason>)`.
- The tally line matches the findings, and the overall line matches the tally.
- No file in the project changed beyond approved checker side effects.
</success_criteria>
