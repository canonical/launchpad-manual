Load this file at workflow step 3 (Settle the page's Diátaxis type and reader).

# Diátaxis conformance

Canonical structures product documentation with Diátaxis (<https://diataxis.fr/>). Each
page serves one of four reader needs. Grade a page only against its own type: the
shape that is correct for one type is drift in another.

| | Tutorial | How-to guide | Reference | Explanation |
|---|---|---|---|---|
| Reader need | learn by doing | reach a goal | look up facts | understand |
| Reader state | at study | at work | at work | at study |
| Form | a lesson | a sequence of steps | a description | a discussion |
| Voice | imperative, "you" / "we" | imperative, "you" | impersonal, present tense | discursive, can hold opinion |

## Tutorial

Conformance:

- One **guaranteed-to-work route** from a stated starting state to one **visible
  success** the learner can see.
- Every prerequisite stated up front, including what to install and what the learner
  should already know.
- Each step tells the learner what to do and **what they should see**, so they can
  confirm they are on track.
- No branching, no options menu, no "it depends", no "alternatively". Alternatives and
  the *why* are linked out to how-to or explanation pages.
- Minimal explanation: enough to keep the learner oriented, never a lecture.
- Ends at the success, with where to go next.

Drift signals: optional steps; "if you prefer…"; long conceptual sections; a reference
table of every flag; steps that assume knowledge the tutorial never gave; no confirmation
of what the learner should see.

## How-to guide

Conformance:

- Titled by the goal ("Configure TLS for …"), not by a feature or a noun.
- Starts from stated preconditions: what the reader already has and knows.
- A focused sequence of steps toward the goal; a fork appears only at a **genuine
  decision point** the reader faces in the real world.
- Assumes competence: does not teach concepts from scratch; links to explanation.
- Does not try to be complete: no full option catalog; links to reference.
- Ends when the goal is met, optionally with how to verify it.

Drift signals: a "Background" or "Concepts" section longer than the steps; an exhaustive
option table; tutorial hand-holding ("Congratulations!"); a title that names a thing
rather than a task; steps that do not lead to the stated goal.

## Reference

Conformance:

- Information-oriented: describes the machinery (commands, options, API, configuration
  keys, file formats) accurately and completely for what the title promises.
- Structure mirrors the thing described, and is consistent from item to item (every
  option has its type, default and meaning in the same order).
- Austere, impersonal, present tense; no instructions beyond brief usage examples.
- One category of thing per page.

Drift signals: second-person instructions ("Now run…"); narrative ordering instead of the
thing's own structure; opinion or rationale; missing items the title promises
(objective-check failure); examples that turn into a procedure.

## Explanation

Conformance:

- Understanding-oriented: answers "why", gives context, history where it informs the
  present, design decisions and trade-offs, and alternatives considered.
- Can take a position and admit opinion.
- Connects concepts to each other and to the wider landscape.
- Bounded by a topic ("about …"), not by a task.

Drift signals: numbered steps; command blocks the reader must run; exhaustive parameter
lists; a title that is a task.

## Mixed and mislocated pages

- A page that serves two types is `[should-fix]`; the suggestion names which part moves
  where (for example "move the option table to a reference page and link to it").
- A page whose content is one type but whose location or toctree declares another is
  `[should-fix]`, reviewed as the declared type, with the suggestion to move it or
  rewrite it to its declared type.
- Landing pages and index pages (mostly toctrees and short introductions) are not one of
  the four types: review them for style, markup, links and clarity, and mark
  diataxis-fit `(not assessed — landing page)`.
