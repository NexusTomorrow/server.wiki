![guide, committed](https://img.shields.io/badge/guide-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

How to run the server on your own machine and log in with your own client. Today it takes the client from the login screen into the world, where players see each other walk and talk with `/say`; creatures, combat and the rest of the game come later.

## What you'll have

A server on your machine that your WildStar 16042 client logs in to, where you can create a character, enter the world, move around, see the other players on it and talk with `/say`, log out, and come back where you stood. Everything listens on `127.0.0.1` unless you configure otherwise.

## How it works, briefly

The server is one process. Your client signs on, logs in, reaches character select and enters the world through it, and everything is saved to PostgreSQL. Character creation, the list of worlds a character can enter, the word filter, the store licences' caps and the premium tier's reward properties come from your client's own tables, so you extract them first with `MapGenerator`. [Host](Host) has what happens at start-up and shutdown, and the [server core design](Server-core-design) has the rest.

## Before you start

- **A WildStar 16042 client.** The repository holds no client files.
- **PostgreSQL 18.** Earlier versions won't do: names and emails rely on a case-insensitive match that version 18 added.
- **The .NET 10 SDK**, the version `global.json` names.

## Procedure

1. **Create the database.** In PostgreSQL 18, create a database and a role that owns it.
2. **Set two environment variables,** and keep both out of any file in the repository:

   ```powershell
   $env:Persistence__ConnectionString = "Host=localhost;Database=nexustomorrow;Username=nexustomorrow;Password=<password>"
   $env:Gateway__UnknownAccountSecret = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
   ```

   Keep the secret the same across restarts.
3. **Create the schemas:**

   ```powershell
   dotnet run -c Release --project Source/NexusTomorrow.Server -- migrate
   ```

   It exits 0, or 1 with the error. The server won't start while a migration is pending, so run it again after an update.
4. **Extract your client's tables** with `MapGenerator`, then point the server at the folder holding `tbl`:

   ```powershell
   $env:Content__ClientDataPath = "<the folder MapGenerator wrote>"
   ```

   Without it, character creation offers nothing, no world can be entered, and no name or chat line is filtered.
5. **Give each faction a start location:** the world it starts in, a zone and a point in that world, all taken from your own client's data. A character enters only an open-world map, and the four classic starting zones are open world; the server warns at start-up about a start location it can't host. For one faction:

   ```powershell
   $env:Realm__StartLocations__0__FactionId = "<faction id>"
   $env:Realm__StartLocations__0__WorldId = "<world id>"
   $env:Realm__StartLocations__0__ZoneId = "<zone id>"
   $env:Realm__StartLocations__0__X = "<x>"
   $env:Realm__StartLocations__0__Y = "<y>"
   $env:Realm__StartLocations__0__Z = "<z>"
   ```

   The next faction takes `__1__`, and so on.
6. **Start the server:**

   ```powershell
   dotnet run -c Release --project Source/NexusTomorrow.Server
   ```

   A Release build carries none of the developer tools, which only a Debug build compiles.

7. **Create an account** at the server's console:

   ```text
   account create <email> <password>
   ```

   Quote a password that has spaces. `help` lists the commands, and [Command layer commands](Command-layer-commands) has every one.
8. **Start your client with `ClientConnector`,** pointed at `127.0.0.1`, and log in with that account. Copy `ClientConnector` into your client's `Client64` folder, beside the client; you can start it from there or from a shortcut. On its first run it asks for the host and language and saves them beside itself, and after that it starts the client straight away.

## Settings

Settings come from `appsettings.json`, then the environment (with `__` for `:`), then the command line. The ones you're most likely to change:

| Setting | Default | For |
|---|---|---|
| **`Persistence:ConnectionString`** | none | The database |
| **`Gateway:UnknownAccountSecret`** | none | Unknown accounts' stand-in credentials |
| **`Content:ClientDataPath`** | none | Your extracted tables |
| **`Gateway:WorldPublicAddress`** | `127.0.0.1` | The address your client reaches the world on |
| **`Realm:StartLocations`** | none | Where each faction's new characters stand |
| **`Realm:Name`**, **`Realm:Id`** | `NexusTomorrow`, `1` | How the realm presents itself; the id is 1 to 16,383 |
| **`Realm:MaxCharactersPerAccount`** | `12` | Characters per account |
| **`AccountDefaults`** | the full game | What every account holds until accounts store their own |
| **`Maps:SayRange`** | `155` | How far `/say` carries, in world units |

Every setting, with its default and what the host checks at start-up, is on [Host settings](Host-settings).

## What to expect

- Logging in takes you to character select.
- A character you create appears in the list. The client then selects it by itself, plays its opening cinematic, and enters the world at its faction's start location.
- Every account holds the full game: the create screen offers every race and class, the Chua Warrior and the Aurin Engineer among them, and the Expert start.
- You can walk, run, jump and turn; dash and sprint don't work yet. Every character shows as a plain silhouette, with no face, hair or gear yet, and there are no creatures.
- Other players appear once they come within 128 units of you and go once they're beyond 160, and you see them walk. `/say` reaches everyone within 155 units. The server's own tests prove both; they're still to be checked with the real client.
- Log Out at the Escape menu returns you to character select; Exit Game quits. Either way, or closing the client, saves where you stood, and you enter there next time.

## Troubleshooting

| You see | Do |
|---|---|
| **The server won't start, naming a setting** | Fix that setting; the message names it, never its value |
| **"run `NexusTomorrow.Server migrate` first"** | Run step 3 again |
| **The server won't start, waiting on its first character ids** | Check the database is up and the connection string reaches it |
| **Creation offers no options** | Set `Content:ClientDataPath` to the folder holding `tbl`, and restart |
| **The server warns that a table is missing or unreadable** | Point `Content:ClientDataPath` at the folder holding `tbl`. Without the word filter every text is allowed, without the `Entitlement` table the store licences aren't sent, and without the reward property tables no reward property is |
| **A name or a chat line is refused** | It has to meet the client's own rule for that kind of text, and the word filter has to allow it |
| **Selecting a character fails** | Its world has no map: check its faction's start location names an open-world map, and the server's start-up warnings. A character made before the world could be entered stands in world 0, which no map hosts |
| **The original launcher opens instead of the game** | Start the client with `ClientConnector`: the client only connects to a server when its command line begins with `/auth` |
| **Logins are refused** | The database is unreachable; `server status` at the console says so |
| **`ClientConnector` says it can't find the client** | Copy it into your client's `Client64` folder, beside the client |
| **You want to see what the client and server exchange** | Set `Logging__LogLevel__NexusTomorrow.Gateway` to `Debug` and restart: every message in and out is logged by opcode and name, never its values |
| **You want to see the map tick rate** | Run `dotnet-counters monitor --name NexusTomorrow.Server --counters NexusTomorrow.Maps`; [Map scheduler metrics](Map-scheduler-metrics) has what healthy looks like |

## Quick reference

| Command | Does |
|---|---|
| `dotnet run -c Release --project Source/NexusTomorrow.Server -- migrate` | Applies every schema's migrations |
| `dotnet run -c Release --project Source/NexusTomorrow.Server` | Runs the server |
| `account create <email> <password>` | Creates an account, at the console |
| `character relocate <characterId> <x> <y> <z> [facing]` | Moves a character in the world |
| `server status` | Accounts online, owner queues, the save backlog, the database |
| `help` | Lists the commands |

Every console command, with its permission, is on [Command layer commands](Command-layer-commands).

## Where the code lives

| Piece | Path |
|---|---|
| The server | `Source/NexusTomorrow.Server/` |
| Default settings | `Source/NexusTomorrow.Server/appsettings.json` |
| The table extractor | `Source/NexusTomorrow.MapGenerator/` |
| The client launcher | `Source/NexusTomorrow.ClientConnector/` |
| The running steps, as the repository keeps them | `README.md` |
