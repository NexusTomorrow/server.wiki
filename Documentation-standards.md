![index, committed](https://img.shields.io/badge/index-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The contract for writing on this wiki, so nobody has to second-guess how a page should be written, formatted or placed. Every page answers two questions before its first sentence: what **kind** of page it is, and how much you should **trust** it. How the words and markup look is on [Documentation standards house style](Documentation-standards-house-style).

## The two frameworks

This wiki holds two different things: documentation of what's built, and thinking about what we intend to build. A server core being built from the ground up has a lot of the second, so they need different rules, and we borrow one framework for each.

**[Diátaxis](https://diataxis.fr/) decides what kind of page you're writing.** It splits documentation on two axes, action versus cognition and acquisition versus application, and argues that the four quarters cover everything documentation can be. Its core claim is that mixing modes on one page degrades all of them, because each mode serves a reader in a different state. We use it for everything that describes something that exists.

**[The RFD process](https://rfd.shared.oxide.computer/rfd/0001) decides how much a page can be trusted.** Oxide's take on Rust RFCs and [architecture decision records](https://adr.github.io/madr/) attaches an explicit state to each document, from a rough idea through to built. It exists because a written design reads as authoritative whether or not anyone agreed to it or built it. We use its state ladder for everything that describes intent.

Diátaxis has no slot for a design, because a design isn't documentation of a product; it's a record of a decision. That gap is where the RFD half lives. Kind governs a page's shape, and status governs its authority.

**Three kinds of reader come here:** contributors working on the code, operators hosting a server, and anyone following the design. A guide is written for one of the first two, and says which in its opening paragraph.

## Page kinds

Five kinds. Every page is exactly one of them.

| Kind | Answers | Reader is | Voice | Example |
|---|---|---|---|---|
| **Guide** | "How do I...?" | at work, doing | "you", imperative | [Running the tests](Running-the-tests) |
| **Reference** | "What is...?" | at work, checking a fact | neutral, declarative | [Repository layout](Repository-layout) |
| **Explanation** | "Why...?" | away from the keyboard | discursive, may hold opinion | [Code standard](Code-standard) |
| **Design** | "What should we build?" | deciding | "we", argued | [Server core design](Server-core-design) |
| **Index** | "Where is...?" | navigating | terse | [Home](Home), this page |

### Guide

A guide takes a reader who already knows what they want and walks them to it. It's a sequence of actions, not a tour of the machinery.

- Title it after the goal, as a gerund: "Running the tests".
- Steps go in the order the reader performs them, including the waiting.
- Handle real conditions with conditional imperatives: "If the run fails before the test step, open its log, not the results."
- Don't teach and don't enumerate. If a step needs a fact, state it and link the reference page that owns it.
- A guide may hold opinions about practice, because operating advice is the product.

### Reference

Reference describes the machinery. It's led by the thing it documents, not by what a reader wants to do.

- **Its structure mirrors the system's structure.** One chapter per component or phase, in the order the code runs them. If the code is reorganized, the page is reorganized.
- It's austere. State the fact, not the reason and not the recipe, and link out for both.
- Tables are the default shape for anything enumerable: fields, opcodes, flags, ports, projects.
- **Every reference page ends with a "Where the code lives" table:** piece and path, paths in backticks and repo-relative. So does every other page with a ref badge, because that table is how a changed path finds the pages that describe it.
- No instructions. If you find yourself writing "you should", you're writing a guide.

### Explanation

Explanation is the only kind that may argue. It carries the why: constraints, alternatives, and how the pieces hook together.

- Title it as a topic, not a task. The implicit framing is "about X".
- Connections between parts of the server belong here, and so does vocabulary.
- It may hold opinion and name what was rejected, as long as it describes something that exists.
- Keep its boundary honest. The moment it starts listing fields, that content belongs on a reference page.

### Design

A design page is a proposal, a decision, or a record of one. It's the only kind allowed to describe something that doesn't exist.

- **If it isn't built, it's a Design page.** That rule settles most placement doubt, and on this project it covers most of the server.
- Title it after the system plus "design". [Roadmap](Roadmap) is the one exception: it's the design for the order of the whole build.
- It states decisions as locked or open, and records what was rejected **with the reason or measurement that killed it**. Negative results stop the next person spending a week re-deriving them.
- It carries a status from the ladder, and it's expected to move.

### Index

[Home](Home), this page and its [house style](Documentation-standards-house-style). An index holds pointers and the rules for reading and writing the pages, and no content that could go stale on its own.

A **tombstone** is a special index page: a renamed page reduced to one sentence pointing at its replacement. Tombstones are never deleted, because outside links still point at them, and never listed on Home.

### Tutorials, deliberately absent

Diátaxis's fourth mode, the learning-by-doing lesson, isn't used here. Readers arrive with a goal: build the code, run the tests, understand a piece of the design. If the wiki ever sets out to teach the codebase from nothing, that's a tutorial, and this page gets a section for it first.

### Choosing a kind

Diátaxis's compass, applied to a paragraph or to a whole page:

| | **Practical**: steps, doing | **Theoretical**: facts, thinking |
|---|---|---|
| **At work**: applying a skill | Guide | Reference |
| **At study**: acquiring a skill | (tutorial, not used) | Explanation |

Then one more question, which sits outside the compass: **is it built?** Built means committed to the repository, on `bootstrap` or `main`. If not, it's a Design page wherever the compass points.

If a draft resists the compass, it's almost always two pages. Split it. A built system ends up as a fixed set of pages, described under [A system's pages](#a-systems-pages).

## Trust

### Status

Seven values, borrowed from the RFD process. The colour is the badge colour at the top of the page.

| Status | Colour | Meaning | What a reader should do |
|---|---|---|---|
| **`ideation`** | light grey `afb8c1` | A topic and a paragraph. No design yet | Read it as a prompt, not a plan |
| **`discussion`** | amber `d4a72c` | Actively being shaped | Expect it to change under you, and argue with it |
| **`published`** | blue `0969da` | Agreed direction, not built | Build to it, but nothing in the repository matches it yet |
| **`committed`** | green `2ea44f` | Describes what's built | Trust it, subject to its verification badge |
| **`parked`** | orange `bc4c00` | Designed or partly built, then stopped | Check why before restarting it |
| **`abandoned`** | red `cf222e` | Deliberately not doing this | Read the reasoning before proposing it again |
| **`superseded`** | grey `6e7781` | Replaced by another page | Follow the banner |

Guides, reference, explanation and index pages are only ever `committed` or `superseded`: they describe reality, so they're either current or replaced. A stale one is a bug to fix, not a state to record. Design pages may carry any of the seven.

### The header badges

Every page opens with one row of badges, then a blank line, then the opening paragraph:

```markdown
![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 94b4127](https://img.shields.io/badge/bootstrap-94b4127-6e7781)](https://github.com/NexusTomorrow/server/commit/94b4127)
```

| Badge | Required on | Content |
|---|---|---|
| **Kind and status** | every page | `<kind>-<status>-<status colour>`, with alt text "kind, status" |
| **Verified** | every page stating a number, path or behaviour | The ISO date it was last checked. Dashes in a badge are doubled: `2026--10--15` |
| **Ref** | every page checked against code; never an index page, which holds no facts about code | `<branch>-<short commit>`, grey, linked to the commit. The commit has to be pushed, or the link goes nowhere |
| **Run** | pages backed by a test run | `run-<date>`, linked to the workflow run |

Grey is for facts; only the status badge carries colour, so the eye lands on trust first.

**Scope** goes in the opening paragraph: one sentence on what the page covers and what's out, whenever the title doesn't make it obvious. Design pages always state it.

**Supersession** takes a banner directly under the opening paragraph, on both pages, as a `NOTE` alert that opens with a bold sentence:

```markdown
> [!NOTE]
> **Read this page for direction.** [Page title](Page-file-name) describes what's built today.
```

A rename needs only the tombstone.

### Verification

Every factual claim on this wiki is checkable, and the badges say how to check it.

- **Numbers come from the source:** the code in the repository, a test run, or a run on a local server. Never from a note, and never from memory of a note.
- When you can't verify a claim, keep it and label it: "read from the code, not run", "unverified". A labelled guess is useful. An unlabelled one is a trap.
- Re-badge a page whenever you touch what it describes. Treat a verified date older than six months as unverified until someone checks again.
- Design pages carry a **Verification status** section on top of the badges: which claims were measured, which were reasoned, and which are still open.

## Where things go

### Placement

Where a thing goes, in the order the questions should be asked.

| The thing you have | Where it goes |
|---|---|
| **How to operate something that's built** | Guide |
| **Fields, opcodes, flags, paths of something that's built** | Reference |
| **Why something that's built is shaped the way it is** | Explanation |
| **Anything not built yet, including a rejected proposal** | Design |
| **A work item with an owner and a state** | An issue or a pull request, not this wiki |
| **A pull request's description** | The pull request |
| **The rules a contributor follows** | `CONTRIBUTING.md` in the repository; the wiki explains why |

**Pull requests track work. The wiki tracks understanding.** A page links to the pull request that changed it with a live state badge, and never writes the state out by hand, because that copy goes stale.

### A system's pages

The server is built as the systems listed on [Server core design](Server-core-design#the-systems), and each one collects the same set of pages over its life. They're named after the system, so a system's pages sit together in the page list.

| Page | Kind | Arrives |
|---|---|---|
| **`<System>-design`** | Design | When the work to build the system is planned. Its decisions move off Server core design onto their own page: moved, not copied |
| **`<System>`** | Explanation | When the system lands. It carries the why, how the system hooks to its neighbours, its vocabulary and its knobs, and it links the rest as the system's hub |
| **`<System>-<part>`** | Reference | When the system lands, one per moving part with facts to look up |
| **A goal, as a gerund** | Guide | Only where someone does something with the system: adding a message, adding a command, hosting a server |

None of them restates another. Once the hub and its references exist, the design page moves to `committed` or `superseded` as [Shipping a design](#shipping-a-design) says, and the systems table on Server core design points at the hub.

### Generated reference

Where the code keeps an enumerable thing as a registry, such as its messages, runtime settings, commands, permissions or events, the reference page for it is generated from the built code by a tool in the repository, and committed here under the ref badge of the commit it was generated from.

- **Never edit a generated page by hand.** Change the code or its documentation comments, and generate it again.
- **No hand-written table copies a registry.** Link to the generated page. A second copy starts going stale on its first commit.
- A generated page opens with a `NOTE` saying it's generated and from what, and carries the same badges as any reference page.
- **A generated set comes with its own index page,** and Home lists that index rather than every page in the set. The message reference is one: [Messages](Messages) lists every message and links each area's page.

### What doesn't belong here

- Changelogs, session notes, scratch files and tool output. If a page would be read once and never again, it isn't a wiki page.
- Credentials, server addresses, and personal details: real names, email addresses, machine names, local paths. Examples use placeholders (`<client folder>`) and obviously made-up characters.
- The client's own material, and anything showing how it was read. [Facts about the client](#facts-about-the-client) says where the line is.

### Facts about the client

The server has to agree with a client it can't change, so much of this wiki is facts about that client: what each message is for, what each field means (its units, its range, its set of values, which table an id indexes), the order the client expects things in, and how it behaves. **A fact about the client is stated as a fact,** the same way as a fact about our own code: "a message of a given opcode always travels under the same tag". Naming a client table or message is fine, and so is using an identifier the client ships in plain view, such as a table's column or a value its tables or its public add-on interface name, where a verified declaration needs it. A name found only inside the executable, or a whole table of names copied at once, stays off. How sure we are of a fact goes in the badges and the Verification status section.

What stays off the wiki is the client itself and how it was read:

- addresses, decompiled code, disassembly, and the names or output of any tool used to read it;
- the client's own text: its interface text and its script text;
- dumps of its game tables, and long excerpts of anything it ships;
- how a fact was found. Say what's true, never the method.

### Page skeletons

Required sections per kind, grouped into chapters as the house style describes. Add more freely; don't drop these.

| Kind | Required sections |
|---|---|
| **Guide** | What you'll have; how it works, briefly; the procedure in performance order; troubleshooting; a quick reference table where one helps; where the code lives |
| **Reference** | One chapter per component or phase, in code order; tables for every enumerable set; known edges; where the code lives |
| **Explanation** | The shape of the machine and how the pieces hook together; vocabulary, if the system introduces terms; the knobs, at a level that survives a refactor; where the code lives |
| **Design** | The whole idea in three sentences or fewer; why; the decisions, locked or open; rejected, with what killed each one; verification status; open questions |

## Keeping pages true

### Creating a page

1. Pick the kind with the compass, then ask whether it's built.
2. Pick the status.
3. Write the header badges first, including the ref you're about to verify against.
4. Follow the skeleton for that kind.
5. Add it to [Home](Home) under its area with a one-line hook. Add it to the sidebar only if it's an entry point; a system's reference or design page is linked from the opening paragraph of the system's main page instead.

### Shipping a design

When the code lands, the truth moves off the design page and onto Reference and Explanation pages. Then either the design still describes what shipped, so mark it `committed` and point it at the reference set, or it drifted, so mark it `superseded` by the pages that now describe reality.

> [!WARNING]
> A shipped design is never left at `published`. That's how a wiki starts lying about what the server does.

**A design built in stages ships stage by stage.** As each stage lands, its decisions, and the alternatives rejected for them, move off the design page onto the system's explanation and reference pages: moved, not copied. The design page keeps only what isn't built, so it stays `published` truthfully, and its opening paragraph names the page that describes what's built. Once nothing on it is still to build, it's `superseded` by the system's pages.

### Superseding and renaming

1. Add a banner to the old page and set its status to `superseded`.
2. Add the matching banner to the new page.
3. On a rename, reduce the old page to a one-sentence tombstone pointing at the new name, and take it off Home. Don't delete it.

### Re-verification

When a change touches something a page describes, re-badge that page in the same piece of work. Wiki edits aren't a separate task from the work; they're part of it.

A page is due for a check when any path in its "Where the code lives" table changed since the commit its ref badge names:

```powershell
git diff --name-only <badge commit>..origin/bootstrap -- <paths from the table>
```

Empty output means the code it describes hasn't moved, so a re-verify touches only the pages that print something.

### Home is the index

[Home](Home) lists every live page exactly once, each with a one-line hook, except the pages of a generated set, which Home reaches through the set's index. While the wiki is small it groups pages by kind. Once it passes about twenty pages it groups them by area instead, a system or a reader's concern such as hosting, with each page's kind beside it, because readers come looking for a system rather than a kind of page. Tombstones aren't listed. A page that isn't on Home doesn't exist as far as a reader is concerned, so adding the link is part of creating the page.

**The sidebar is navigation, not a second index.** It lists only where a reader starts: each system's main page, and the pages that stand on their own, in a few groups by what a reader came to do. A system's main page opens by linking its reference and design pages, so every page is at most two clicks from the sidebar.

### Commits

The same format as the repository's own history: an imperative headline with no full stop, 72 characters or fewer, then a blank line before any further points.

```text
Add a page on the server core design
Split the code standard into an explanation and the contributing rules
Re-verify the repository layout against bootstrap
```

One logical change per commit. Pull before you write, because more than one of us edits this wiki.

## Before you publish

1. A badge row on top: kind and status, verified date, and a linked ref to a pushed commit.
2. Exactly one kind: no reference tables inside a guide, no instructions inside reference.
3. Chapters: a few H2s with H3s under them. No H1, no H4, sentence-case headings, no numbered headings.
4. Every number came from the source the badges name.
5. Every path, identifier and command is backticked, and paths are repo-relative.
6. No em dashes, and Canadian spelling in prose.
7. Internal links use page names, external links are real URLs, nothing is a bare URL, and pull requests carry live state badges.
8. A "Where the code lives" table on every page with a ref badge.
9. Diagrams top-down and narrow enough to clear the viewer's controls.
10. Nothing from the "doesn't belong here" list.
11. Linked from Home under its area, or from its generated set's index; from the sidebar if it's an entry point; and from its system's main page if it's one of that system's references or its design.
12. If it replaces or is replaced by another page, both directions are stated.

## Sources

- [Diátaxis](https://diataxis.fr/), Daniele Procida. The four modes, the compass, and the incremental way of working.
- [Oxide RFD 1: Requests for Discussion](https://rfd.shared.oxide.computer/rfd/0001). The state ladder, and the argument for stamping authority on a document.
- [MADR](https://adr.github.io/madr/) and Michael Nygard's architecture decision records. Context, decision and consequences, and the rule that a decision is superseded rather than edited away.
