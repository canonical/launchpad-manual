Load this file at workflow step 5 (Run the deterministic pre-pass).

# Canonical style rulebook

A distilled, embedded copy of the Canonical documentation style guide
(<https://documentation.ubuntu.com/style-guide/>) and of the Vale rules that enforce it
(`styles/Canonical/` in <https://github.com/canonical/documentation-style-guide>, the
rules the Sphinx starter pack's `make vale` fetches). The style guide is published under
CC BY-SA 4.0; this file paraphrases it. When this file and the live guide disagree, the
live guide wins: say so in the review instead of applying the stale rule.

Each rule has an id (`CS-NN`), the Vale rule that enforces it where one exists, and the
priority a finding gets when no checker reported it. When an approved Vale run reported
it, the level in the project's own Vale config sets the priority instead (see
`references/review-rubric.md`, Priority mapping).

## CS-01 US English spelling

Vale: `Canonical.000-US-spellcheck` (error). Priority: `[must-fix]`.

Canonical uses US English: "color", "behavior", "organize", "license" (noun and verb),
"catalog", "center", "canceled". A word in the project's vocabulary
(`.custom_wordlist.txt`, Vale `accept.txt`) is never a finding. Proper nouns,
identifiers, and quoted UI or command text keep their own spelling. UK spellings in an
`-ise` pattern hit are verified one by one: "exercise", "advise", "otherwise",
"promise", "enterprise", "precise" are correct in US English.

## CS-02 Ubuntu release names

Vale: `Canonical.003-Ubuntu-names-versions` (error). Priority: `[must-fix]`.

Name a release as "Ubuntu", the version number, then "LTS" when it is a long-term
support release: "Ubuntu 24.04 LTS", "Ubuntu 22.10". The codename is optional, in
parentheses, in title case: "Ubuntu 24.04 LTS (Noble Numbat)", or its first word alone:
"Ubuntu 23.10 (Mantic)". The same applies to flavors: "Ubuntu Server 22.04 LTS". In
general use, it is "an Ubuntu release". After the first full mention, a page with many
mentions may shorten to "Ubuntu" at the author's judgment.

## CS-03 Product names

Vale: `Canonical.004-Canonical-product-names` (error), `Canonical.005-Industry-product-names`
(warning). Priority: `[must-fix]` for Canonical products, `[should-fix]` for others.

Write product names exactly as their owners do. Canonical products include: Anbox
Cloud, Charmed Kubeflow, COS (Canonical Observability Stack), Juju, Landscape,
Launchpad, LXD, MAAS (Metal As A Service), MicroCeph, MicroCloud, MicroK8s, MicroOVN,
MicroStack, Mir, Multipass, Snapcraft, snapd (lower case), Ubuntu Core, Ubuntu Pro,
Ubuntu Server. Industry names follow the same rule: "GitHub", "Kubernetes",
"PostgreSQL", "JavaScript".

## CS-04 Contractions

Vale: `Canonical.006-Contractions-forbidden` (warning). Priority: `[should-fix]`.

Common contractions ("don't", "isn't", "you're", "it's") are fine in conversational
parts such as explanatory text; they help a friendly tone. Never use: ain't, how'd,
how'll, I'd, 'twas, something's, mayn't, may've, mightn't, might've, gonna, gotta.

## CS-05 Headings: sentence case

Vale: `Canonical.007-Headings-sentence-case` (warning). Priority: `[should-fix]`.

Capitalize only the first word of a heading, plus proper nouns: product, personal,
company and brand names, and places. "Configure the Ubuntu Server firewall", not
"Configure The Firewall". Never capitalize keywords, technical terms or jargon that are
not product names.

## CS-06 Headings: shape

Vale: `Canonical.008-Headings-no-punctuation` (suggestion), `Canonical.009-Headings-no-links`
(warning). Priority: `[nit]` for end punctuation, `[should-fix]` for the rest.

- No full stop at the end of a heading; avoid heavy punctuation.
- No links in headings.
- Code styling in a heading only where it earns its place, such as a command reference.
- Never skip a level (an `h1` followed by an `h3`): `[should-fix]`, and an accessibility
  issue too.
- A heading needs content before its first sub-heading.

## CS-07 Code blocks: copyable commands

Vale: `Canonical.015-No-prompts-in-comments` (warning), `Canonical.016-No-inline-comments`
(suggestion). Priority: `[should-fix]` for prompts, `[nit]` for comments.

- Prompt marks (`$`, `#`) must not break copying. Leave them out, or use the project's
  mechanism that separates input from output (for example the `terminal` directive
  from `sphinx-terminal`, when the project enables it).
- Do not put explanatory comments inside shell code; explain in the prose before or
  after the block.
- Separate commands from their output: a command block, a sentence, then the output.

## CS-08 Code blocks: length

Vale: `Canonical.017a-Suggest-code-over-25-lines` (suggestion),
`Canonical.017b-Warn-code-over-35-lines` (warning). Priority: `[nit]` over 25 lines,
`[should-fix]` over 35 lines.

Anything that does not fit comfortably on a screen is too long. Ask why it is shown:
split it, trim it to the relevant part, or offer a file to download if it is meant to
be used rather than read.

## CS-09 Images

Vale: `Canonical.019-no-external-images` (error). Priority: `[must-fix]` for externally
hosted images, `[nit]` for cropping.

- Store images in the repository. Never link images from Google Drive or the asset
  manager: the links rotate and break, and external contributors cannot reach them.
- Do not crop an image so tightly that its context is lost.
- Use a screenshot only when there is no better way to show the interaction; a
  screenshot never replaces a clear description. Unneeded screenshots are `[nit]`.

## CS-10 Video

No Vale rule. Priority: `[should-fix]`.

Video rarely replaces text in product documentation: it is hard to do well, hard to
maintain and prone to accessibility issues. Where there is a real need, prefer a
text-based recording such as asciinema, so the reader can copy the text. Any video
meets the same accuracy and clarity bar as text.

## CS-11 Latin words and phrases

Vale: `Canonical.025a-latinisms-with-english-equivalents`,
`Canonical.025b-latinisms-to-reconsider`, `Canonical.025c-latinisms-to-avoid` (all
suggestion). Priority: `[nit]`.

Use the English equivalent:

```text
a priori        → assumed, presumed, self-evident
ad hoc          → improvised, temporary, unscheduled
ad infinitum    → and so on, recursively
cf.             → refer to
caveat          → warning, provision
circa           → around
de facto        → current, actual, established
e.g.            → for example, such as
ergo            → therefore
etc.            → and so on
i.e.            → that is, in other words
in situ         → in place
n.b.            → note
per             → each, every
per se          → necessarily, intrinsically
proviso         → condition, provided that
status quo      → current state
verbatim        → exactly, exact words
vs., versus     → compared to, compared with
via             → through, with, using
vice versa      → the reverse
viz.            → specifically, namely
AM, PM          → 24-hour time
```

Academic terms have no place in documentation: a posteriori, ad nauseam, et al., ibid.,
sic, stet.

## CS-12 Admonitions

Vale: `Canonical.026-hints-tips` (suggestion). Priority: `[nit]`.

Use admonitions for what matters: a consequence of an action, a prerequisite or
restriction, or a useful extra source. Avoid `hint` and `tip` admonitions; use a plain
paragraph, or a generic `admonition` with a descriptive title. Several admonitions in a
row, or one carrying a required step, is a `[should-fix]`: the step belongs in the
procedure.

## CS-13 Dates and numbers

Vale: `Canonical.012-Date-format` (warning), `Canonical.013-Spell-out-numbers-below-10`,
`Canonical.014a-Numbers-greater-than-nine-should-be-in-numeric-form`,
`Canonical.014b-Numbers-with-five-or-more-digits-must-have-comma-separators` (all
suggestion). Priority: `[should-fix]` for dates, `[nit]` for numbers.

- Dates: "January 1, 2013"; a range in one month "January 1-2, 2013"; across months
  "January 1 - February 2, 2013".
- Spell out numbers below 10; write 10 and above as digits. Exceptions: numbered lists,
  units of measurement, versions, and values the reader types.
- Separate thousands with commas: "7,000".

## CS-14 Spacing and repetition

Vale: `Canonical.010-Punctuation-double-spaces`, `Canonical.500-Repeated-words` (both
warning). Priority: `[nit]` for double spaces, `[should-fix]` for repeated words.

One space after a sentence. No accidental repeated words ("the the").

## CS-15 Hyperlinks

Vale: `Canonical.027-non-descriptive-link-text` (warning). Priority: `[should-fix]`.

- Link text describes its target and, where practical, matches its title or heading.
  Never "here", "this", "this document", "click here", "link", "more".
- Do not use a bare URL as link text.
- Say when a link leaves the doc set ("in the contributing guide on GitHub").
- Link to versioned code by permalink.
- When the link performs an action, link the whole action: "download file.zip".
- Avoid many links in one paragraph or step; gather them in a "Related topics" or
  "Additional resources" section.
- Avoid external links likely to rot; the upstream project or repository is fine.

## CS-16 UI elements

No Vale rule. Priority: `[nit]`, or `[should-fix]` when the reader cannot tell what to
select.

- Use a UI element's label as a word: "**Save** your settings", not "click **Save** to
  save your settings".
- Bold what the reader clicks or selects; use quotation marks, optionally in italics,
  to refer to a word or phrase. Never italics for a button.
- Use `>` for a menu path: "**File** > **New**".

## CS-17 Lists

No Vale rule. Priority: `[nit]`.

Use numbered lists only when order matters (steps, a sequence) or items are referred to
by number; otherwise use bullets. A bulleted list is a complete list, not a sample of a
category.

## CS-18 Placeholders

No Vale rule. Priority: `[should-fix]` when a reader could run a placeholder unchanged,
otherwise `[nit]`.

- Tell the reader to replace a placeholder, at the first placeholder.
- Use one delimiter style consistently through the page and the project (`<name>`,
  `{name}` or `NAME`); the style is the author's choice.
- In long or repeated blocks, prefer defining the value once as an environment variable
  and using it in the commands, so the blocks copy unchanged.

## CS-19 Voice and tone

No Vale rule. Priority: `[should-fix]` for first person singular and marketing voice,
`[nit]` otherwise.

- Friendly, direct and conversational; address the reader as "you".
- No first person singular ("I"). Plural "we" for the project or the documentation
  team is acceptable where the project already uses it.
- Present tense and active voice by default; future tense only for what really happens
  later.
- No marketing voice ("seamless", "powerful", "best-in-class") and no minimizers
  ("simply", "just", "easy", "obviously").
- Plain English for an international audience: short sentences, common words, no
  idioms or regional slang.

## CS-20 Diátaxis

Priority: set by `references/review-rubric.md` (diataxis-fit).

Product documentation is structured with Diátaxis: each page is a tutorial, a how-to
guide, a reference or an explanation, and serves that type's need. Conformance is in
`references/diataxis.md`.

## IL-1 Inclusive terms

Vale: `Canonical.400-Enforce-inclusive-terms` (error); the starter pack's `make woke`
runs this rule alone. Priority: `[must-fix]`.

Replace, with suggestions:

```text
whitelist, white list     → allowlist, allow list
blacklist, black list     → denylist, blocklist
black hat, white hat      → malicious actor, ethical hacker (or security researcher)
master                    → main, primary, controller, leader, source (by context)
slave                     → replica, secondary, worker, follower (by context)
illegal characters        → invalid characters, unsupported characters
chairman, foreman         → chair, supervisor
middleman                 → intermediary
man-in-the-middle         → on-path attacker, interception attack
man hours                 → person-hours, work hours
manned                    → staffed, attended
dumb, dummy, dummies      → placeholder, sample, mock (by context)
grandfathered             → legacy, exempt
guys                      → everyone, folks, all
hang, hangs               → stop responding, freeze
sanity check              → quick check, confidence check, coherence check
```

Exempt: "master boot record", a literal interface the reader must type (a branch, flag
or API field named so), and quoted third-party text. Exempt hits are dismissed with
that reason, not reported.
