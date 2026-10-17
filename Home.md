![index, committed](https://img.shields.io/badge/index-committed-2ea44f) ![verified 2026-10-16](https://img.shields.io/badge/verified-2026--10--16-6e7781)

NexusTomorrow is a server for the WildStar client, build 16042 (the game's final patch), written in C# on .NET 10. It started from [NexusForever](https://github.com/NexusForever/NexusForever)'s `game_rework` branch and is building its own server core, so it doesn't run a game server yet.

> [!NOTE]
> This wiki covers how the server is designed, how it's being built, and how we work on it. The repository's [README](https://github.com/NexusTomorrow/server/blob/bootstrap/README.md) is the front door.

## Start here

| If you want to | Read |
|---|---|
| Understand what we're building and why | [Server core design](Server-core-design) |
| See what's built and what comes next | [Roadmap](Roadmap) |
| Build the code and run the tests | [Running the tests](Running-the-tests) |
| Find your way around the code | [Repository layout](Repository-layout) |
| Contribute | [`CONTRIBUTING.md`](https://github.com/NexusTomorrow/server/blob/bootstrap/CONTRIBUTING.md), then [Code standard](Code-standard) for the why |

## Every page

### Guides

Steps to a goal.

- [Running the tests](Running-the-tests) - the suite on your own machine, and in CI on GitHub's runners.

### Explanation

Why things are the way they are.

- [Code standard](Code-standard) - Microsoft's conventions held by the build, and the handful of choices that are ours.
- [Branches and workflow](Branches-and-workflow) - `main`, `bootstrap` and throwaway test branches, and why the tests run only when dispatched.
- [Client protocol](Client-protocol) - how the client talks to a server: its connections, the envelopes and keys, and the conversation from login to the end of the loading screen, as far as it's verified.

### Reference

Facts to look up.

- [Repository layout](Repository-layout) - the root files, every project and what it depends on, the tests and the workflow.
- [Messages](Messages) - every client message by opcode, with its direction, how far it's verified, and a page per area giving each one's fields. Generated from the declarations.

### Design

What we intend to build.

- [Server core design](Server-core-design) - one process and one world, owners reached through the gateway's opcode table, declared messages, public hosting, and the client as ground truth.
- [Roadmap](Roadmap) - the six build steps, milestone one exactly, and where each step stands.
- [Codec design](Codec-design) - one declaration per message with explicit widths, a generated reader and writer, and the client-facts table that checks them.
- [Message audit design](Message-audit-design) - every message checked against the client before the core uses it, milestone one's first: verification rungs, neutral names, the full-layout check and the generated protocol reference.
- [Host design](Host-design) - the one process: its composition, the settings it checks at start, and the order it starts and stops in.
- [Gateway design](Gateway-design) - the client ports and every connection: sign-on, the verification gate, the opcode table, keys and hostile input.
- [Owners design](Owners-design) - one thread per owner over its message queue: the account and realm owners, the protocols between owners, failure and the watchdog.
- [Persistence design](Persistence-design) - one PostgreSQL 18 database with a schema per owner, id blocks, and the write-behind queue that keeps every key's work in order.
- [Command layer design](Command-layer-design) - typed admin commands for every front end, checked on the server and audited, and the first account commands.
- [Harness design](Harness-design) - the real server in-process with headless clients, its controls, and the pregame scenarios.

## About

### This wiki

- [Documentation standards](Documentation-standards) - page kinds, the status ladder and the header badges. Read it before you write a page.
- [Documentation standards house style](Documentation-standards-house-style) - chapters, callouts, tables, diagrams, spelling and voice.

### What you bring

A WildStar 16042 client. The repository holds server code only: no client, no client files and no game data. Tables and maps are extracted from your own copy, and stay on your machine.

### Licence

NexusTomorrow is licensed under the AGPL-3.0, inherited from NexusForever, whose full history it keeps. If you run a modified server that other people connect to, you owe them its source.

WildStar and everything in its client belong to NCSOFT. This project isn't affiliated with or endorsed by NCSOFT or Carbine Studios.
