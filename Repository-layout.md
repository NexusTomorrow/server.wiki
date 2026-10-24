![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 64f6adc](https://img.shields.io/badge/dev-64f6adc-6e7781)](https://github.com/NexusTomorrow/server/commit/64f6adc) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40125194964)

What's in the repository today: the files at its root, every project and what it depends on, the tests and the CI workflow. The server core's first stage, the pregame server, is built; its systems are on [Host](Host), [Gateway](Gateway), [Owners](Owners), [Persistence](Persistence), [Command layer](Command-layer) and [Harness](Harness), the codec on [Codec](Codec), and the rest of the design on [Server core design](Server-core-design).

## The root

### Build and repository files

| File | Holds |
|---|---|
| **`global.json`** | The SDK pin, `10.0.400` with `rollForward: latestPatch`, and Microsoft Testing Platform as the test runner |
| **`Directory.Build.props`** | Nullable reference types on for every project; every warning an error; code-style rules run in the build; the analysis level pinned to `10-recommended` |
| **`Directory.Build.targets`** | The hot-path switch: a project that sets `<HotPath>true</HotPath>` gets the banned-API list and the hot-path rules as errors |
| **`Directory.Packages.props`** | Every package version, pinned exactly (central package management) |
| **`nuget.config`** | nuget.org as the only package source, mapped for every package |
| **`.config/dotnet-tools.json`** | The `dotnet-ef` tool, pinned, for writing migrations |
| **`.editorconfig`** | Formatting, style and naming rules, and every suppression with its reason |
| **`.gitattributes`** | `* text=auto eol=crlf`: text stored with LF, checked out with CRLF on every system |
| **`.git-blame-ignore-revs`** | Mechanical commits `git blame` skips: the line-ending normalization, the formatting pass, the renames to the code standard, the wire models' neutral rename, and the renames that give checked messages and shared parts names of their own |
| **`README.md`**, **`CONTRIBUTING.md`**, **`SECURITY.md`**, **`LICENSE`** | The front door, the contributor rules, how to report a security problem, the AGPL-3.0 |

### Folders

| Folder | Holds |
|---|---|
| **`Source/`** | Every project a server is built from, and the solution `Source/NexusTomorrow.slnx` |
| **`Tests/`** | One test project per project under test, and two that support them, `NexusTomorrow.Testing` and `NexusTomorrow.Harness` |
| **`Tools/`** | Tools for the repository and its developers: the protocol reference generator, and the Debug-only developer tools |
| **`Build/HotPath/`** | The hot-path ban list (`BannedSymbols.txt`) and the rules it raises to errors (`HotPath.globalconfig`) |
| **`.github/workflows/`** | The `Tests` workflow |

## Projects

### Libraries

Every library targets `net10.0`, except the generator, which targets `netstandard2.0` because the compiler loads it.

| Project | Holds | References | Nullable |
|---|---|---|---|
| **`NexusTomorrow.Shared`** | Factories, configuration binding, the update timer, shared extensions | | On |
| **`NexusTomorrow.Settings`** | Each setting's limits declared as rules on the setting itself, the rules that span two settings, the secret marker, and the validator that checks every section at start-up with the failure texts; the [host settings](Host-settings) page is written from the same rules | | On |
| **`NexusTomorrow.Cryptography`** | SRP6 for the server and for headless clients, RC4, password and random helpers | | On |
| **`NexusTomorrow.IO`** | Readers for the client's area files; reader and writer for the server's map format, `.nfmap` | | On |
| **`NexusTomorrow.Game.Static`** | The game's enums and flags, one folder per system | | On |
| **`NexusTomorrow.GameTable`** | Typed loading of the client's game tables (`.tbl`) and text tables | `Game.Static`, `Shared` | On |
| **`NexusTomorrow.Network.Codec`** | The bit reader and writer, the declaration attributes, the layout types and the layout tree with its text form, and the client facts table. Hot path | | On |
| **`NexusTomorrow.Network.Codec.Generator`** | The source generator that writes each declared type's reader, writer and layout, and its diagnostics `NTC001` to `NTC014` ([Codec diagnostics](Codec-diagnostics)) | | On |
| **`NexusTomorrow.Network`** | The opcode list, exactly the client's 1,119 wire opcodes; the `[WireMessage]` attribute, `[Verified]` with its `Rung`, and the `[LayoutConfirmed]` and `[Dormant]` markers; the three messages both the auth and world servers use, `ServerHello` (`0x0003`), `ClientEnvelope` (`0x0244`) and `NestedMessage` (`0x025C`); `NetworkGuid`; and the network configuration | `Network.Codec`, `Shared`; the generator | On |
| **`NexusTomorrow.Network.Sts`** | Message models for the STS login protocol, in XML | | On |
| **`NexusTomorrow.Network.Auth`** | Message declarations for the auth server; the generated reader and writer are their only code | `Game.Static`, `Network`; the generator | On |
| **`NexusTomorrow.Network.World`** | Message declarations for the world server; the generated reader and writer are their only code | `Game.Static`, `Network`; the generator | On |
| **`NexusTomorrow.Transport`** | Frames, envelopes, the transport ping's opcodes and the packet cipher. Hot path | `Network.Codec` | On |
| **`NexusTomorrow.Gateway`** | The three client listeners and their connections, sign-on, login and world; the message catalog, the opcode table and the decoder; the serializer that gates and serialises a message once for many sessions; rate and connection limits | `Transport`, `Network`, `Network.Auth`, `Network.World`, `Network.Sts`, `Cryptography`, `Owners`, `Persistence`, `Settings`; ASP.NET Core | On |
| **`NexusTomorrow.Owners`** | The owner base and its watchdog, the message serialised once for many sessions, the account owner and every account's defaults, the realm owner, and the text rules and word filter | `GameTable`, `Network.Codec`, `Network`, `Network.Auth`, `Network.World`, `Persistence`, `Settings` | On |
| **`NexusTomorrow.Maps`** | The map side: the [map owners](Owners-map) and the map directory, world entry, the [map scheduler](Map-scheduler) with its deadline queue and waits, the [timer wheel](Timer-wheel), the world catalog, who sees whom on the map's grid, the movement relay, `/say`, and the map options. Hot path | `Owners`, `Settings` | On |
| **`NexusTomorrow.Persistence`** | The `account`, `realm` and `ops` schemas and their migrations, the write-behind queue, character id blocks and the account directory | `Settings` | On |
| **`NexusTomorrow.Commands`** | The command dispatcher, permissions, the audit, and the account, character and server commands, listed once for the server to register | `Cryptography`, `Owners`, `Persistence` | On |

Every project builds with the analysers on, nullable reference types on and every warning as an error, and none opts out of any of them. `Network`, `Network.Auth` and `Network.World` run the generator, which writes each model's reader, writer and size, and one `WireMessages` registry per assembly with a factory per direction keyed by opcode. Nothing else in the tree reads or writes a message: the gateway reads and writes through those registries. The three also write their XML documentation, which the verification check reads.

### The server

| Project | Does | References |
|---|---|---|
| **`NexusTomorrow.Server`** | The one process: composition, settings checks, start-up and shutdown, the `migrate` verb and the console. [Running a server](Running-a-server) has how to run it | `Gateway`, `Maps`, `Owners`, `Persistence`, `Commands`, `Settings`; `Tools` in Debug builds only; ASP.NET Core |

### Tools

| Project | Does | References |
|---|---|---|
| **`NexusTomorrow.MapGenerator`** | Extracts the game tables and localization files from your client, and generates `.nfmap` map files from its area files | `GameTable`, `IO`, `Shared` |
| **`NexusTomorrow.ClientConnector`** | Starts your client with a server's address on its command line, from beside the client in its folder. Windows only | `Shared` |

How to run them is in the repository's `README.md`. Their output is built from your client and never goes in the repository.

Two more sit under `Tools/`, since they serve the repository and its developers rather than a server:

| Project | Does | References |
|---|---|---|
| **`NexusTomorrow.ProtocolReference`** | Generates this wiki's reference pages: the [message reference](Messages), an index by opcode and a page per area, from the declarations' generated registries and their XML documentation; the [opcode table](Gateway-opcode-table) from the gateway's; the [commands](Command-layer-commands) from the server's command list; the [host settings](Host-settings) from the settings' own rules; and the [codec diagnostics](Codec-diagnostics) from the generator's descriptors. It reads no client files | `Network`, `Network.Auth`, `Network.World`, `Gateway`, `Commands`, `Settings`, `Maps`, `Server`, `Network.Codec.Generator` |
| **`NexusTomorrow.Tools`** | A test endpoint for developers, compiled only in Debug builds. It's off unless `Tools:Oracle:Enabled` is set, and listens on loopback behind a token written at each start, which a connection must send first and in time. It answers one JSON request per line, a failed one with its error, and closes a connection that stops reading. It sends any declared server message, or a raw body, to a logged-in account's world session below the send gate, records that session's messages both ways, each one from the client with its decoded fields, read by the server or, for one the server dropped, by the tap, while leaving out any message with a secret member, and lists a server message's members in wire order, each union arm's after its union and each array's with the member that counts it. It also runs a console command line through the command dispatcher, as an actor of its own that holds every permission and is audited under its own name, and cancels a command still running after 10 seconds. A Release build contains none of it. Its settings sit under `Tools:Oracle`, not on [Host settings](Host-settings), which lists what a Release build reads | `Gateway`, `Owners`, `Commands`, `Network`, `Network.Auth`, `Network.World` |

### Packages

| Package | Used by |
|---|---|
| **`Microsoft.Extensions.*`** (configuration, dependency injection, logging, options) | `Shared`, `Settings`, `Network`, `GameTable`, `MapGenerator`, `Owners`, `Maps`, `Persistence`, `Commands`, the tests |
| **`Microsoft.EntityFrameworkCore`** (with `.Relational` and `.Design`), **`Npgsql.EntityFrameworkCore.PostgreSQL`**, **`EFCore.NamingConventions`** | `Persistence`, and the test support library for its test databases |
| **`Microsoft.Extensions.TimeProvider.Testing`** | The harness and the tests that move a fake clock |
| **`Microsoft.CodeAnalysis.CSharp`**, **`Microsoft.CodeAnalysis.Analyzers`** | The generator and its tests |
| **`Microsoft.CodeAnalysis.BannedApiAnalyzers`** | Every hot-path project, added by `Directory.Build.targets` |
| **`NLog`** | `Shared` |
| **`Newtonsoft.Json`** | `GameTable`, `ClientConnector` |
| **`CommandLineParser`** | `MapGenerator` |
| **`Nexus.Archive`** | `MapGenerator`, to read the client's archives |
| **`xunit.v3.mtp-v2`**, **`Microsoft.Testing.Extensions.TrxReport`** | The tests |

## Tests

### Test projects

| Project | Tests |
|---|---|
| **`NexusTomorrow.Network.Codec.Tests`** | The bit reader and writer against hand-derived bytes; strings and packed floats; generated code on test messages of every member shape; the facts check over every message `Network`, `Network.Auth` and `Network.World` declare, with each disagreement pinned; the verification check, which holds every declared message to its rung and the documentation it requires, with every message below `Fields` pinned; the split gate, which fails a message at `Fields` or layout-confirmed that splits a value the client reads whole, unless the split is settled; the send gate's search for a value set in a member that isn't verified; every declared message's default written whole; and the marker check, which holds a layout-confirmed message to the client facts with no pin on it, keeps a dormant message off the opcode table and the unverified list, and refuses a message marked both |
| **`NexusTomorrow.Network.Codec.Generator.Tests`** | Every diagnostic, and the source the generator emits |
| **`NexusTomorrow.Cryptography.Tests`** | The SRP6 session key is always 64 bytes; the client and server sides agree on the key and both proofs, and refuse a wrong password or a wrong server proof; RC4 against its published vector, in one go or in pieces |
| **`NexusTomorrow.GameTable.Tests`** | A missing or empty `GameTablePath` fails options validation, and a bound one passes; a 64-bit column is read from its 8-byte boundary, alone or in an array, and a column after a string reads its own value whether an odd or an even count of 4-byte columns comes before the string, from small tables the tests build themselves |
| **`NexusTomorrow.ClientConnector.Tests`** | Reading the configuration throws, naming the key, when the host name or language is missing or empty, and returns both when they're set; the configuration is saved to and read from the given folder, never the current one; the 64-bit client is preferred when both are there |
| **`NexusTomorrow.ProtocolReference.Tests`** | The pages on test messages against hand-written pages; an unverified message shown as layout only; the index in opcode order; areas taken from the model folders, a world message outside an area refused; pages written as UTF-8 without a byte order mark, with LF line ends; a message page the set no longer has turned into a tombstone, an existing tombstone left byte for byte whatever its line ends, and a retired name that comes back written as a real page; the opcode table page, each row linked to its message and stopped by a row no client message declares, with every priority and action named, each row's tag, largest body and admitted rung shown, and a note under the table only when a row needs it; the commands page in name order with secrets marked and `help` listed once; the host settings page against a hand-written one, its sections in order with their pointer lines, and each setting's default, limits and secret marker as its rules give them; the codec diagnostics page in id order, with every declared diagnostic on it; and the walk, which turns every declared message into its page rows and requires them to reproduce its generated layout tree |
| **`NexusTomorrow.Transport.Tests`** | The packet cipher against known values, and its zero allocation; frames read whole, a byte at a time and two at once, and their length limits; envelopes and pings written and read; a frame written from a serialized body matching one written from its message |
| **`NexusTomorrow.Gateway.Tests`** | The catalog, the gate and the rate gate; the send gate, member by member, and its refusal of a dormant message; login and connection limits; sign-on's reader, writer and state machine, unknown accounts, and nothing secret ever logged; the login and world connections, key switching, the outbound queue and disconnect grace; tagged and nested messages under their rows' tags, a row's body limit, and admission before the body is read; world messages routed to the session's map; what the server takes from the client's movement and chat lines, and a message serialised once for many sessions; in a Debug build, the developer tools' unchecked send and session tap; in a Release build, no trace of them |
| **`NexusTomorrow.Owners.Tests`** | The owner base and the watchdog; the account owner's tokens, session keys, suspensions and second logins, and finding an online session by its account's email; the realm owner's character-select rules, names and creation options, and its hand-off of a selected character to its world's map and back; every account's defaults, the entitlement caps and the reward properties; the text rules and the word filter; chat lines and relocates through the realm |
| **`NexusTomorrow.Maps.Tests`** | The map owner's arrival, hand-back, queues, saves and stop; world entry in the client's order, movement, zones and logging out; who sees whom, the movement relay, `/say` and relocating; the map directory and the world catalog; the map scheduler, its deadline queue and waits; the timer wheel; and a steady-state tick that allocates nothing |
| **`NexusTomorrow.Persistence.Tests`** | Migrations on an empty database; emails and live names unique in any case; the write-behind queue's order, retries and refusals; account and character work, and a character's load and location save; id blocks; the account directory |
| **`NexusTomorrow.Commands.Tests`** | The dispatcher's checks, outcomes and audit, with secrets kept out; the line splitter; usage lines, which mark a secret only when asked; the account, character and server commands, and the list the server registers |
| **`NexusTomorrow.Server.Tests`** | Start-up refusals, listening and an orderly stop, the connection limit, settings checks that name a key never its value, a failed setting stopping the server before it binds a port and a running server holding its ports, `migrate`, the console and the watchdog service; a Release server not referencing the developer tools |
| **`NexusTomorrow.Harness.Tests`** | The pregame and world scenarios, two players seeing each other among them, on the [harness](Harness), and its stepped map scheduler |
| **`NexusTomorrow.Tools.Tests`** | The developer endpoint: off means listening nowhere and writing no token; a wrong token, no token in time or an overlong first line closing the connection; its settings refused off loopback, and its token file its owner's alone; a peer that ends its side still getting the answers waiting, and one that stops reading closed. Its verbs: a built message reading back the same, a refusal naming its reason, a failed verb answered with its error, every message carrying a key, a token or a password recorded without its bytes, a secret in a union arm found through its union, a message the server read recorded with its decoded fields, and one it dropped read by the tap with its declaration, inside a nested or tagged wrapper too, unless that declaration holds a secret; a dropped message that doesn't read, a getter that throws and a message the record can't write each kept with its error while the tap stays; every declared message's default record binding back to the same bytes; and every fixed server message's layout in the generator's widths, a union's row followed by each arm's rows in case order, and an array's row naming the member that counts it, by its full path when that member sits in an arm; and a command line run with every permission and audited under the endpoint's name, a refused one answered with its outcome, and one still running past its time cancelled and answered as failed |

1,277 tests in all, in 15 xUnit v3 test applications on Microsoft Testing Platform: 276 in the codec's, 221 in the gateway's, 164 in the owners', 129 in the maps', 86 in the server's, 84 in the developer tools', 68 in the generator's, 61 in the command layer's, 58 in the protocol reference's, 47 in persistence's, 32 harness scenarios, 29 in the transport's, and 22 in the other three. The Release build's checks run apart from these, against a Release build. The facts check and the verification check, among the codec's tests, and the protocol reference's walk each cover every declared message. The database tests and the scenarios need PostgreSQL 18, as [Running the tests](Running-the-tests) says.

### The workflow

`.github/workflows/test.yml`, named `Tests`:

| Step | Does |
|---|---|
| **Trigger** | `workflow_dispatch` only, with an optional `args` input passed to the test applications |
| **Runner** | `ubuntu-24.04` |
| **Permissions** | `contents: read` |
| **Checkout** | Full history, so the commit check can see every commit since `main`; the token isn't kept in the checkout |
| **Commit messages** | Every commit in `origin/main..HEAD`: a blank second line, a headline of 72 characters or fewer, no full stop at its end |
| **Em dashes** | Fails on any em dash in a `.cs` or `.md` file, and lists where |
| **Method words** | Fails on any word in a `.cs` or `.md` file, other than `CONTRIBUTING.md`, that says how a client fact was found, and lists where |
| **Set up .NET** | Installs the SDK `global.json` asks for: the latest 10.0.4xx patch |
| **Restore, build** | Against `Source/NexusTomorrow.slnx`, in Debug |
| **Format** | `dotnet format Source/NexusTomorrow.slnx --verify-no-changes`, after the build, because it loads the codec's generator from the build output |
| **PostgreSQL** | A `postgres:18` service beside the job; a role that can create databases is made with a random password, and logins switch to passwords only |
| **Test** | Every test application, with a `.trx` report; the database tests and scenarios run against the service and fail rather than skip. A filter in `args` brings `--ignore-exit-code 8`, so a test application it leaves empty doesn't fail the run |
| **Executed tests** | Counts the tests the `.trx` reports executed, and fails the run when there are none |
| **Release build** | Builds the solution in Release |
| **Release carries no debug tools** | Runs the release-build checks against that build, and fails unless they ran: a Release build holds none of the developer tools and no send that skips the send gate |
| **Upload results** | The `test-results` artifact, uploaded even when tests fail |

Every action is pinned to a full commit. [Running the tests](Running-the-tests) shows how to dispatch it.

## Known edges

- Every message, nested type and field carries a neutral name built from its opcode and position (`Client0360`, `Unknown0`) until it's checked against the client. Pregame, world entry, movement and logout have been, and so have many messages in the areas swept since; a checked message carries the name the check gave it. The verification check pins the 565 messages not yet read to their fields as unverified, and counts the 70 dormant ones apart.
- Each world message sits in the folder of the client feature it serves, under `Message/Model/` in `Network.World`: 49 areas, with structs used across areas in `Shared/`. A message whose area isn't confirmed yet sits provisionally in the area of its old folder, or in `Unsettled/` when there's none, 126 of them. Pregame's also use the `Network` and `Network.Auth` model folders.
- The facts check pins 18 disagreements with the client's full layouts, each with its reason. The message audit settles them as it checks each feature area.
- `MapGenerator` and `ClientConnector` both work against a real client since the nullable work changed how they read their settings. `ClientConnector` sits in the client's folder and finds the client and its `config.json` there, whatever folder it's started from.
- Permissions beyond the console's and the GM command definitions aren't here yet; roles and in-game commands come after the first stage.
- Selecting a character can't enter the world until the map side is built.

## Where the code lives

| Piece | Path |
|---|---|
| The solution | `Source/NexusTomorrow.slnx` |
| Projects | `Source/NexusTomorrow.*/` |
| The codec | `Source/NexusTomorrow.Network.Codec/` |
| The generator | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The client facts table | `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl` |
| The protocol reference generator | `Tools/NexusTomorrow.ProtocolReference/` |
| The server and its default settings | `Source/NexusTomorrow.Server/` |
| Test support | `Tests/NexusTomorrow.Testing/`, `Tests/NexusTomorrow.Harness/` |
| The `dotnet-ef` tool pin | `.config/dotnet-tools.json` |
| The hot-path switch and list | `Directory.Build.targets`, `Build/HotPath/` |
| Tests | `Tests/NexusTomorrow.*.Tests/` |
| Package versions | `Directory.Packages.props` |
| The workflow | `.github/workflows/test.yml` |
