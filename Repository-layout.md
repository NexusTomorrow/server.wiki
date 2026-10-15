![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-15](https://img.shields.io/badge/verified-2026--10--15-6e7781) [![bootstrap 94b4127](https://img.shields.io/badge/bootstrap-94b4127-6e7781)](https://github.com/NexusTomorrow/server/commit/94b4127)

What's in the repository today: the files at its root, every project and what it depends on, the tests and the CI workflow. The server core itself isn't built yet; its design is on [Server core design](Server-core-design).

## The root

### Build and repository files

| File | Holds |
|---|---|
| **`global.json`** | The SDK pin, `10.0.400` with `rollForward: latestPatch`, and Microsoft Testing Platform as the test runner |
| **`Directory.Build.props`** | Nullable reference types on for every project, nullable warnings as errors |
| **`Directory.Packages.props`** | Every package version, pinned exactly (central package management) |
| **`nuget.config`** | nuget.org as the only package source, mapped for every package |
| **`.editorconfig`** | Formatting, style and naming rules |
| **`.gitattributes`** | `* text=auto eol=crlf`: text stored with LF, checked out with CRLF on every system |
| **`.git-blame-ignore-revs`** | Mechanical commits `git blame` skips |
| **`README.md`**, **`CONTRIBUTING.md`**, **`SECURITY.md`**, **`LICENSE`** | The front door, the contributor rules, how to report a security problem, the AGPL-3.0 |

### Folders

| Folder | Holds |
|---|---|
| **`Source/`** | Every project, and the solution `Source/NexusTomorrow.slnx` |
| **`Tests/`** | One test project per project under test |
| **`.github/workflows/`** | The `Tests` workflow |

## Projects

### Libraries

Every project targets `net10.0`.

| Project | Holds | References | Nullable |
|---|---|---|---|
| **`NexusTomorrow.Shared`** | Factories, configuration binding, the update timer, shared extensions | | On |
| **`NexusTomorrow.Cryptography`** | SRP6 login maths, the packet cipher, password and random helpers | | On |
| **`NexusTomorrow.IO`** | Readers for the client's area files; reader and writer for the server's map format, `.nfmap` | | On |
| **`NexusTomorrow.Game.Static`** | The game's enums and flags, one folder per system | | On |
| **`NexusTomorrow.GameTable`** | Typed loading of the client's game tables (`.tbl`) and text tables | `Game.Static`, `Shared` | On |
| **`NexusTomorrow.Network`** | Bit-level packet reading and writing, message framing, the opcode list | `Cryptography`, `Shared` | On |
| **`NexusTomorrow.Network.Sts`** | Message models for the STS login protocol | | On |
| **`NexusTomorrow.Network.Auth`** | Message models for the auth server | `Game.Static`, `Network` | Off |
| **`NexusTomorrow.Network.World`** | Message models for the world server | `Game.Static`, `Network` | Off |

The two projects with nullable reference types off are the ones the codec replaces; they're converted as part of it.

### Tools

| Project | Does | References |
|---|---|---|
| **`NexusTomorrow.MapGenerator`** | Extracts the game tables and localization files from your client, and generates `.nfmap` map files from its area files | `GameTable`, `IO`, `Shared` |
| **`NexusTomorrow.ClientConnector`** | Starts your client with a server's address on its command line. Windows only | `Shared` |

How to run both is in the repository's `README.md`. Their output is built from your client and never goes in the repository.

### Packages

| Package | Used by |
|---|---|
| **`Microsoft.Extensions.*`** (configuration, dependency injection, logging, options) | `Shared`, `Network`, `GameTable`, `MapGenerator`, the tests |
| **`NLog`** | `Shared` |
| **`Newtonsoft.Json`** | `GameTable`, `ClientConnector` |
| **`CommandLineParser`** | `MapGenerator` |
| **`Nexus.Archive`** | `MapGenerator`, to read the client's archives |
| **`xunit.v3.mtp-v2`**, **`Microsoft.Testing.Extensions.TrxReport`** | The tests |

## Tests

### Test projects

| Project | Tests |
|---|---|
| **`NexusTomorrow.Cryptography.Tests`** | The SRP6 session key is always 64 bytes |
| **`NexusTomorrow.GameTable.Tests`** | A missing or empty `GameTablePath` fails options validation, and a bound one passes |
| **`NexusTomorrow.ClientConnector.Tests`** | Reading the configuration throws, naming the key, when the host name or language is missing or empty, and returns both when they're set |

Seven tests in all, in three xUnit v3 test applications on Microsoft Testing Platform.

### The workflow

`.github/workflows/test.yml`, named `Tests`:

| Step | Does |
|---|---|
| **Trigger** | `workflow_dispatch` only, with an optional `args` input passed to the test applications |
| **Runner** | `ubuntu-24.04` |
| **Permissions** | `contents: read` |
| **Set up .NET** | Installs the SDK `global.json` asks for |
| **Restore, build, test** | Against `Source/NexusTomorrow.slnx`, in Debug, with a `.trx` report |
| **Upload results** | The `test-results` artifact, uploaded even when tests fail |

Every action is pinned to a full commit. [Running the tests](Running-the-tests) shows how to dispatch it.

## Known edges

- `NexusTomorrow.Network.Auth` and `NexusTomorrow.Network.World` still opt out of nullable reference types.
- `MapGenerator` and `ClientConnector` haven't been run against a real client since the nullable work changed how they read their settings.
- The old server's login front door, permissions and GM command definitions aren't here yet. They were part of the trunk that was deleted, and come back lifted from the old code when the core is ready for them.

## Where the code lives

| Piece | Path |
|---|---|
| The solution | `Source/NexusTomorrow.slnx` |
| Projects | `Source/NexusTomorrow.*/` |
| Tests | `Tests/NexusTomorrow.*.Tests/` |
| Package versions | `Directory.Packages.props` |
| The workflow | `.github/workflows/test.yml` |
