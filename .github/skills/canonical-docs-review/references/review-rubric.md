Load this file at workflow step 5 (Run the deterministic pre-pass).

# Review rubric

This rubric grades one existing page against Canonical's documentation standards and
against **its own Diátaxis type** (settled in step 3). It is adapted from the
crayon-review findings rubric, without any of crayon's record: there is no plan,
outline, signoff or verdict here. The review presents findings in the conversation and
stops.

## Deterministic pre-pass (before any judgment)

Run every pattern below with `Grep` (`-n`, case-insensitive, PCRE) over the page.
Everything a pattern can decide is decided here, and the judgment dimensions never
re-derive it. Skip hits inside fenced or indented code blocks, inline code, URLs and
directive options, unless the line says the pattern is about code. A line whose rule an
approved checker already covered for this page (`references/tools.md`) is skipped.

Each line is `rule id | candidate for | pattern`; the pattern is everything after the
second ` | ` and is used exactly as written.

```text
WA-2  | changelog framing                    | \b(previously|now supports|starting with|can now|new in|no longer)\b
CL-3  | self-reference opener                | \b(this page (describes|explains|shows)|this document|this article|this guide will)\b
CS-11 | Latin                                | (\be\.g\.|\bi\.e\.|\betc\.|\bcf\.|\bvs\.?(?=\s)|\bvia\b|\bviz\.|\bn\.b\.|\bet al\b|\bad hoc\b|\bper se\b|\bde facto\b)
CS-11 | 12-hour time                         | \b\d{1,2}(:\d{2})?\s?(AM|PM|a\.m\.|p\.m\.)
CS-04 | forbidden contraction                | \b(ain't|how'd|how'll|I'd|something's|mayn't|may've|mightn't|might've|gonna|gotta)\b
CS-01 | possible UK spelling (verify each)   | \b\w+(ise|ised|ising|isation|our|ours|tre|ogue)\b
IL-1  | inclusive term                       | (white|black)[- ]?list|\bmasters?\b|\bslaves?\b|sanity[- ]check|\bdumm(y|ies)\b|\bguys\b|\bman[- ]?hours?\b|grandfathered|\bmanned\b|\bmiddleman\b
CS-15 | non-descriptive link text (MyST)     | \[[^\]]*\b(here|this|these|more|link|click)\b[^\]]*\]\(
CS-15 | non-descriptive link text (rST)      | `[^`<]*\b(here|this|these|more|link|click)\b[^`<]*<[^>]+>`_
CS-09 | externally hosted image              | (drive|docs)\.google\.com|assets\.ubuntu\.com
CS-07 | prompt in copyable code (about code) | ^\s*[$#]\s
CS-12 | hint or tip admonition               | \{(hint|tip)\}|^\.\. (hint|tip)::
AX-1  | image with empty alt (MyST)          | !\[\s*\]\(
AX-1  | image or figure directive            | \{(image|figure)\}|^\s*\.\. (image|figure)::
CL-2  | repeated word                        | \b(\w+)\s+\1\b
CS-14 | double space after a sentence        | [.?!]  +\S
CL-4  | TODO left in the page                | \bTODO\b|\bFIXME\b|\bTBD\b
```

For the `AX-1` directive row, read the directive's option lines and flag those with no
`:alt:` option. For `CS-07`, keep only hits inside code blocks and check whether the
block shows output (a `$` before a command is acceptable only where the project's
convention or a `{terminal}`/`.. terminal::` block separates input from output).

Headings get their own mechanical pass: list every heading (MyST `^#+ `, or rST title
text followed by an underline of `=`, `-`, `~`, `^`, `"`, `'` and so on) with its line,
then check each against CS-05 (sentence case), CS-06 (no end punctuation, no link, no
skipped level, not directly followed by a sub-heading). Code blocks get one too: count
each block's lines against CS-08.

Each hit is **promoted** into the findings marked `(pre-pass)`, or **dismissed** with
a one-line reason ("via" inside a command name is not Latin prose). Dismissed candidates
are listed after the tally and never counted.

## The objective check (assessed first)

Before any dimension, ask the one question the page exists to answer: **does this page
do the job of its Diátaxis type for its reader?** A tutorial that never reaches a
visible success, a how-to whose steps do not achieve its stated goal, a reference that
omits the parameters its title promises, or an explanation that never answers its
"why": each is an objective-check failure and is `[must-fix]` by definition. It may
never be downgraded, however small the edit looks. It is reported under diataxis-fit
with the label `objective check`.

## The dimensions

Assess all eight, in this order. A dimension may be `(not assessed — <reason>)` only
when its input is absent: no Sphinx project (the Sphinx-only parts of markup and
links-and-references), no images or tables (accessibility, when the page has neither
and nothing else under it applies). Never guess to fill a dimension.

### writing-approach (always on)

Does the page read as if written fresh to its correct end state? Hunt adversarially:
assume the defects are present and return `(none)` only after actively trying to find
one. Four failure modes:

- **WA-1 exception-note layering**: behaviour bolted on as an aside ("you can also
  now…") instead of written into the sentence that owns it.
- **WA-2 changelog framing**: release-note register ("previously", "now", "starting
  with", "no longer"). The page states what is; history lives in release notes.
  Release notes and changelogs are exempt.
- **WA-3 process narration**: commit-log, ticket, test or implementation mechanics
  retold as documentation ("this was changed because…", internal temp files, the
  order a function runs things in).
- **WA-4 water**: tautology and restating the obvious ("the `timeout` option sets the
  timeout"), prose that re-narrates an adjacent table or code block.

**Counter-guardrail:** every writing-approach finding names its failure mode AND gives
a concrete end-state rewrite. A candidate that can do neither is a manufactured nit:
dismiss it with that reason.

### diataxis-fit

Grade the page against the conformance shape for its type in `references/diataxis.md`,
plus the objective check above. Flag drift into another type (a reference that teaches,
a tutorial that offers options, a how-to that explains concepts from scratch, an
explanation with numbered steps) only against the page's own type: imperative steps are
correct in a tutorial or how-to and are never drift there. A page that serves two types
is `[should-fix]` with a suggestion naming where the other half belongs.

Compare section shape and ordering with the siblings from step 2. An unexplained
divergence is `[nit]`, or `[should-fix]` when it makes the page harder to use.

### style

The Canonical style guide, as embedded in `references/canonical-style.md`: US spelling,
branding and Ubuntu release names, contractions, headings, dates, numbers, code blocks
and placeholders, images and video, Latin, admonitions, UI elements, lists, and voice
and tone. Each finding cites its `CS-NN` id.

### inclusive-language

`IL-1` the Canonical inclusive-terms list (in `references/canonical-style.md`), and
`IL-2` judgment beyond the list: gendered defaults ("he" for a user), ableist idioms
("cripple", "lame", "blind to"), and violent metaphors where a neutral verb exists
("kill" is fine for a process signal named `SIGKILL`; "nuke the database" is not). A
term required to match a literal interface (a flag, an API field, a branch name the
reader must type) is not a finding; suggest a note instead only if the project already
renames it elsewhere.

### accessibility

Checks with their ids:

- **AX-1** every image and figure has alt text that conveys what the image shows, not
  "image" or "screenshot". Missing alt text is `[must-fix]`; uninformative alt text is
  `[should-fix]`.
- **AX-2** information is not carried by colour, position or an image alone ("the red
  button", "the box on the right", a value shown only in a screenshot).
- **AX-3** tables have a header row, are not used for layout, avoid merged or empty
  header cells, and are no wider than a reader can follow; a table holding prose
  paragraphs is better as a list or sections.
- **AX-4** link text is descriptive out of context (shared with CS-15; report once,
  under links-and-references).
- **AX-5** heading levels are not skipped (shared with CS-06; report once, under
  style).
- **AX-6** video has captions or a text equivalent; terminal recordings prefer
  asciinema (text) over video (shared with CS-10; report once, under style).
- **AX-7** abbreviations and acronyms are expanded at first use on the page.

### markup

MyST or reStructuredText hygiene and the Sphinx starter-pack conventions, per
`references/markup.md`, judged per the page's own format. Anything that renders as
literal text, breaks the build, or breaks the heading ladder is `[must-fix]`.

### links-and-references

Every link, cross-reference, include and label on the page:

- **LR-1** relative links, `{doc}`/`:doc:` targets, `{ref}`/`:ref:` labels, includes
  and `literalinclude` paths resolve from the page's own location. Resolve each one
  with `Glob` or `Grep`; a target that does not exist is `[must-fix]`.
- **LR-2** internal pages are linked with Sphinx roles or the project's established
  style rather than hard-coded URLs to the published site.
- **LR-3** link text is descriptive and, where practical, matches the target's title
  (CS-15).
- **LR-4** external links say they leave the doc set when it is not obvious ("on
  GitHub"); links to versioned code use permalinks; an action link wraps the whole
  action ("download file.zip").
- **LR-5** a paragraph is not crowded with links; many links belong in a "Related
  topics" section.
- **LR-6** the page sits in a toctree, or is deliberately marked orphan.
- **LR-7** external link health, only from an approved linkcheck run: `broken` is
  `[must-fix]`, `redirected` is `[nit]`. Without linkcheck, external link health is not
  assessed, and the dimension says so in one line beside its other findings.

### clarity

- **CL-1** grammar, agreement, typos and run-on sentences.
- **CL-2** repeated words.
- **CL-3** self-referential openers ("This page describes…"): start with what the
  reader gets.
- **CL-4** leftover TODOs, placeholders the reader is not meant to replace, and
  commented-out drafts.
- **CL-5** one term per concept across the page; a term used before it is defined.
- **CL-6** register for the type: imperative second person in tutorials and how-tos
  (never a defect there); impersonal, present-tense, descriptive in reference; marketing
  voice ("seamless", "powerful", "simply", "just", "easy") anywhere is a finding,
  because it tells a struggling reader the problem is them.
- **CL-7** sentences and paragraphs a reader can parse once: front-load the point; one
  idea per sentence where the sentence would otherwise run past about 30 words.

## Verification discipline (before any finding is reported)

A finding reaches the block only once it is checked as far as the page and project
allow, never as a hypothesis.

- Every finding carries its `F-N` id, `<path>:<line>`, the verbatim offending text, a
  rule reference and a suggested replacement.
- **Re-read the line** before reporting, so the quote and line number are exact.
- **Absence findings** ("label not defined", "target does not exist", "term never
  defined") need **two search strategies**, recorded in the finding: for example the
  exact label with `Grep` across the docs root AND a `Glob` for the target file. One
  failed search is not an absence. Confirm a zero-hit result with an explicit count.
- **Checker output is a candidate.** Confirm each checker hit on the page; dismiss it
  with a reason when it falls in code, a product name, a project vocabulary word, a
  literal interface string, or a quotation.
- **Prefer the conservative classification.** "Imprecise" beats "incorrect";
  "inconclusive — needs a human look at <specific place>" beats a confident accusation.
- A finding resting on an inference says so in the first person inside the finding
  ("I inferred the page is a how-to from its location"). A verified finding carries no
  hedge, and the review never adds a section of doubts or a general caveat.
- **The suggestion is compliant.** Check each suggested replacement against the
  rulebook before showing it: a rewrite that introduces a Latinism or a title-case
  heading is a new defect.

## Priority mapping

One priority per finding, assigned by these definitions, never by impression:

| Priority | Trigger |
|---|---|
| `[must-fix]` | The objective check fails; an instruction, command, path, link or include that fails the reader; markup that breaks the build or renders as literal text; an inclusive-language violation; a missing alt text; an incorrect Ubuntu or Canonical product name; an externally hosted image; a Diátaxis category violation that defeats the page as its type; any rule a checker reports at Vale level `error`, or the project's CI would fail on. |
| `[should-fix]` | A rule the rulebook marks should-fix, or a checker reports at level `warning`; Diátaxis drift that impairs but does not defeat the page; wrong register for the type; inconsistent terminology; inaccessible tables or uninformative alt text; a writing-approach failure mode. |
| `[nit]` | A rule the rulebook marks nit, or a checker reports at level `suggestion`; wording, ordering or polish with no reader-facing consequence. |

A candidate matching no row is a `[nit]` at most, or not a finding. When a checker's
level and the rulebook's priority differ, the project's configured checker level wins,
because it is what the project's CI enforces.

## Findings layout (in the conversation only)

Group findings by dimension, in the order above, numbering `F-1`, `F-2`, … in
presentation order. One finding per bullet: id, priority, origin marker when not
judgment (`(pre-pass)`, or the checker and rule, such as `(vale: Canonical.007-Headings-sentence-case)`),
rule reference, observation with the quoted text and location, then `→` and the
suggested replacement. Every heading appears, with findings, `(none)`, or
`(not assessed — <reason>)`.

```
## Canonical docs review: <path>

Reviewing as a <type> for <reader>.
Checkers run: <name, name — or none>. Not run: <name (reason), … — or none>.

### writing-approach
- F-1 [should-fix] WA-2 changelog framing: "You can now pass `--force`" (<path>:<line>)
  → "Pass `--force` to …"

### diataxis-fit
- F-2 [must-fix] objective check: <observation> (<path>:<line>) → <suggestion>

### style
- F-3 [should-fix] (vale: Canonical.007-Headings-sentence-case) CS-05: "## Configure The Server" (<path>:<line>)
  → "## Configure the server"

### inclusive-language
- (none)

### accessibility
- F-4 [must-fix] (pre-pass) AX-1: image has no alt text: "![](images/arch.png)" (<path>:<line>)
  → "![Diagram of the three services and the message queue between them](images/arch.png)"

### markup
- (none)

### links-and-references
- F-5 [must-fix] LR-1: "{ref}`install-guide`" (<path>:<line>) — no label `install-guide`
  under the docs root (searched `(install-guide)=` and `.. _install-guide:`, 0 hits each)
  → use the existing label `{ref}`install`` or add the label to the install page

### clarity
- F-6 [nit] CL-3: "This page describes how to …" (<path>:<line>) → "Configure … by …"

Findings: 6 total — 3 must-fix, 2 should-fix, 1 nit.
Overall: Not ready to publish — 3 must-fix.
Dismissed candidates: <each with its one-line reason — or (none)>
```

The tally line's words are fixed, total first; fill in only the numbers. A clean review
ends `Findings: 0 total — 0 must-fix, 0 should-fix, 0 nit.` The overall line follows the
tally mechanically: any must-fix → `Overall: Not ready to publish — N must-fix.`;
should-fix only → `Overall: Publishable after the should-fix items.`; nits only or
clean → `Overall: Ready to publish.` Re-derive it if it does not agree with the tally.
