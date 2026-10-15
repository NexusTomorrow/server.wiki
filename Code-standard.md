![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-15](https://img.shields.io/badge/verified-2026--10--15-6e7781) [![bootstrap 94b4127](https://img.shields.io/badge/bootstrap-94b4127-6e7781)](https://github.com/NexusTomorrow/server/commit/94b4127)

Why the code looks the way it does, and why the build rather than a reviewer holds it there. The rules themselves are in [`CONTRIBUTING.md`](https://github.com/NexusTomorrow/server/blob/bootstrap/CONTRIBUTING.md); this page carries the reasoning behind them.

## The shape of it

### Mostly Microsoft's conventions

We start from Microsoft's published C# conventions: the [coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions) and [identifier naming](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/identifier-names) pages, which the .NET runtime team's own style grew into. Anyone who knows .NET already knows most of our rules. Where we differ, the project gave us a reason, and the reasons are below.

### The build holds the line

A rule nobody's build checks is a rule reviewers end up arguing about. So every rule an analyser can check lives in `.editorconfig`, and `dotnet format` applies the layout for you. It's the same stance the codec design takes on wire layouts: a message field without an explicit width is a build error, not a review comment.

> [!NOTE]
> The rules are in `.editorconfig` at warning level and the tree is formatted to them. Making the build fail on a violation is the next step, and this page changes when it lands.

### Where it came from

The code we started from followed NexusForever's house style: British spelling, a region around injected fields, enum values aligned on the `=`, past-tense commit messages. We kept it while we were contributing upstream, because matching the maintainer's style is part of being a good contributor. With no upstream left to match, every rule had to earn its place again. We picked the standard in one go, before the codec converter writes about 1,250 files in it, so nothing gets restyled twice.

## Our choices, and why

### American spelling in identifiers

The client's own names are American, and so are .NET's (`Initialize`, `Color`). A table the client calls `HousingNeighborhoodInfo` shouldn't be modelled as `HousingNeighbourhoodInfoEntry`, and the old code even had a `Neighbourhood` class living in `Neighborhood.cs`. So a message or table field takes the client's own name where the client has one. Spelling in comments and prose isn't policed.

### Underscored fields, and `s_` for statics

Private and internal fields are `_camelCase`, which is Microsoft's convention, and the `_` tells a field from a parameter without `this.`.

Static ones take `s_`. That's the runtime team's convention, and it earns its keep here for a reason of our own: each owner in the [server core design](Server-core-design) is single-threaded over its own state, so a static field is the one place state can cross between map threads. The prefix flags every touch of shared state right where it happens. Constants stay PascalCase.

### File-scoped namespaces

One level of indentation less in every file, and the default in .NET's own templates. Mixing the two forms is worse than either, so the whole tree moved at once.

### No hand alignment, no regions

`dotnet format` collapses column alignment anyway, and aligned blocks make diffs lie: rename one enum value and every line around it changes. Trailing commas are welcome for the same reason, since adding a value then touches one line. Regions hide code, the constructor most of all, and nothing checks them.

### Summaries where they carry meaning

Every public type and member gets a `/// <summary>`, except in data declarations: wire messages, game table row models and enums. There the type gets one, and a member only when its name can't carry its meaning: units, a bit layout, why an unknown value is still unknown. A wire field's name and width already are its documentation, and ten thousand summaries saying "The item id." would be noise that drifts.

### Sealed by default

A class is `sealed` unless it was built to be inherited from. The JIT can devirtualise calls on a sealed type, and inheritance becomes a decision somebody made rather than a door left open.

### Nullable on everywhere

Nullable reference types are on in every project, and nullable warnings are errors. A lookup that can miss returns `T?` and its callers handle the miss; `!` appears only where a null is impossible, with a comment saying why. A `required` configuration member is also validated where it's bound, because the configuration binder sets members through reflection and ignores `required`.

### Imperative commits with a blank line

Commit headlines are imperative, with no full stop, in 72 characters or fewer: git's own convention, and how git and GitHub phrase every message they write. The blank line under the headline is the part that isn't taste. Git treats everything above the first blank line as the subject, so without it `git log --oneline` and GitHub run the whole message together into one title.

## What's planned

### A stricter tier for hot code

Code that runs every tick will be held to more than the general rules: no allocation in steady state, no LINQ or reflection, no blocking calls. The plan is a switch per project that bans those APIs at build time and raises the performance analysers to errors, with the test harness's zero-allocation check as the final word, since analysers catch intent and only a measurement catches the truth. It arrives with the codec; the [server core design](Server-core-design) has the rest.

## The knobs

| File | Controls |
|---|---|
| **`.editorconfig`** | Every style and naming rule, with its severity |
| **`Directory.Build.props`** | Nullable on for every project, nullable warnings as errors |
| **`global.json`** | The SDK band (`10.0.400`, latest patch), so every machine and CI run the same compiler, analysers and formatter |
| **`.gitattributes`** | Text stored with LF, checked out with CRLF everywhere; a byte order mark only on `.cs` files, set by `.editorconfig` |
| **`.git-blame-ignore-revs`** | Repository-wide mechanical commits that `git blame` skips |

## Where the code lives

| Piece | Path |
|---|---|
| Style and naming rules | `.editorconfig` |
| Build-wide properties | `Directory.Build.props` |
| SDK pin | `global.json` |
| Line endings | `.gitattributes` |
| Commits `git blame` skips | `.git-blame-ignore-revs` |
| The rules as a contributor reads them | `CONTRIBUTING.md` |
