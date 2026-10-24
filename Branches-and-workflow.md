![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 8cd2e51](https://img.shields.io/badge/dev-8cd2e51-6e7781)](https://github.com/NexusTomorrow/server/commit/8cd2e51)

How the repository's branches are laid out, how a change reaches `dev` and then `main`, and why the tests run only when someone asks for them. To run them yourself, see [Running the tests](Running-the-tests).

## The shape

### Branches

| Branch | What it holds | Moves when |
|---|---|---|
| **`main`** | What's been seen working with the real client; releases are tagged here | Every Tuesday, on the train |
| **`dev`** | Reviewed work that passes CI, on its way to `main`; the default branch, where pull requests land | A reviewed piece of work merges into it, as often as one is ready |
| **A work branch**, named below | One piece of work, cut from `dev` | Merged back into `dev`, then deleted |

```mermaid
flowchart TD
    W["A work branch"] -->|"reviewed merge"| DV["dev"]
    DV -->|"weekly train"| MA["main"]
    W -.->|"push a copy"| CI["ci/topic"]
```

There's one remote, `origin`, which is [`NexusTomorrow/server`](https://github.com/NexusTomorrow/server). The repository was seeded once from NexusForever's `game_rework` and is never synced with it, so there's no `upstream` remote and nothing to pull from one.

### Work branch names

A work branch is named for the kind of work it holds, never for the branch it came from: every one is cut from `dev`, and Git can't hold a branch `dev` and a branch `dev/<topic>` at once. Names are lowercase, with hyphens between words.

| Prefix | For | Example |
|---|---|---|
| **`feature/`** | New behaviour, a stage or a system | `feature/stage-2b` |
| **`fix/`** | A bug fix | `fix/handoff-fault` |
| **`refactor/`** | Restructuring with no change in behaviour, reviewed for exactly that | `refactor/owner-base` |
| **`audit/`** | Checking one feature area's messages against the client | `audit/chat` |
| **`docs/`** | The repository's own docs: the README, CONTRIBUTING, the changelog | `docs/contributing-branches` |
| **`chore/`** | Tooling, CI and dependencies | `chore/settings-generator` |
| **`ci/`** | A throwaway copy pushed for a test run | `ci/world-scenarios` |

### The weekly train

Every Tuesday, `main` fast-forwards to the newest `dev` commit that clears the bar below. A commit that misses it waits for the next week, and if nothing new clears it, `main` stays where it is. When a play session finds a problem, `main` takes the last commit before it that clears the bar, so one bad change never holds back the rest.

| # | The bar | Shown by |
|---|---|---|
| **1** | Every test application passes, none skipped, on the exact commit | A CI run whose tree matches the commit, which also covers the commit-message, em-dash and method-word checks |
| **2** | Every piece of work in it was reviewed, its findings fixed or ruled on | The review of each merge |
| **3** | It's been seen working with the real client | The in-game checks it owes, cleared on the [Roadmap](Roadmap) |
| **4** | It upgrades cleanly | When a schema changed, `migrate` run over a database the previous `main` made |
| **5** | It's documented | This wiki matches the commit, the `README.md` is current, and `CHANGELOG.md` has a line for every change in it |

### Releases

A release is a tag on `main`, cut at each milestone, versioned by date (`2026.10.25`). A server deploys only tagged releases, which keeps the source it runs public. Packaged releases aren't set up yet; the [server core design](Server-core-design) has what one will hold.

### History

The seed came in with its full history, so every original author's commits are still there and still theirs. `git log --follow` traces a file that came over from NexusForever back through the rename to its first commit; seven very small files, mostly tiny interfaces, changed too much in the rename for git to see it, and show as a delete and an add. Our own work starts where the seed ends.

Repository-wide mechanical commits are listed in `.git-blame-ignore-revs`: today the line-ending normalization, the formatting pass, the renames that brought the tree to the [code standard](Code-standard), the neutral rename of the wire models, and the renames that give checked messages and shared parts names of their own. GitHub's blame view skips them on its own; locally, `git config blame.ignoreRevsFile .git-blame-ignore-revs` does the same.

## Why it's built this way

### Dev and main

**`dev` takes reviewed work as soon as it's ready.** Changes stay small, nothing waits on a long-lived branch, and a contributor's pull request lands there, since it's the default branch. **`main` is the slower line:** only what's been seen working with the real client reaches it, so a server built from it, or a release tagged on it, has been played.

### The changelog

**Every merge into `dev` adds its lines to `CHANGELOG.md`,** under Unreleased, grouped as Added, Changed and Fixed, in words a player or an operator would use. When the train moves `main`, the Unreleased section takes that day's date as its heading, so `main`'s history reads as a list of what changed each week, and a release's notes are the sections since the last one. The format is [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

### The rules

**Nothing is committed to `main` directly.** It moves only when the maintainer fast-forwards it on the train, and a ruleset on it refuses force pushes and deletion, with no one able to bypass it.

**`dev` is never rewritten once it's pushed.** Its history is public, and rewriting public history breaks every clone of it. A ruleset refuses force pushes and deletion there too.

**A work branch lives days, not weeks,** and is deleted once it's merged.

**A `ci/` branch exists only for a test run.** It's pushed, the workflow runs on it, and it's deleted. Nothing is ever merged from one.

**Commit messages use an imperative headline, then a blank line.** The headline has no full stop and stays within 72 characters; further points go below the blank line as `- ` lines. The [code standard](Code-standard) says why the blank line matters, and CI checks every commit since `main` for all three.

### Tests run when dispatched

The `Tests` workflow has one trigger: someone with write access dispatches it. Pushes and pull requests don't run it. Once dispatched, it checks the commit messages and scans for em dashes and method words before it builds, so a run fails fast on the cheap checks, then confirms the formatting after the build, runs the tests, and fails a run in which no test executed. Last, it builds in Release and checks that build carries none of the Debug-only developer tools.

That's deliberate, for a public repository. A workflow that runs on pull requests runs code from anyone's fork on our runners, and dispatching keeps that decision with a person. On top of that:

- the workflow's token can only read the repository;
- every action it uses is GitHub's own and pinned to a full commit, which the repository's settings enforce;
- it runs on GitHub-hosted runners only, never a self-hosted one;
- secret scanning with push protection is on for the whole repository.

> [!NOTE]
> A pull request shows no checks until a maintainer runs them. That's the trigger working as intended, not a broken workflow.

### Security reports stay private

Security problems are reported through GitHub's private vulnerability reporting, not as public issues. `SECURITY.md` in the repository says how.

## Where the code lives

| Piece | Path |
|---|---|
| The test workflow | `.github/workflows/test.yml` |
| Commits `git blame` skips | `.git-blame-ignore-revs` |
| How to report a security problem | `SECURITY.md` |
| How to contribute, the branch rules among it | `CONTRIBUTING.md` |
| What changed, week by week | `CHANGELOG.md` |
