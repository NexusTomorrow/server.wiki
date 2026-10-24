![design, superseded](https://img.shields.io/badge/design-superseded-6e7781) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 23cf849](https://img.shields.io/badge/dev-23cf849-6e7781)](https://github.com/NexusTomorrow/server/commit/23cf849) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40133200491)

The design the codec was built to, build step 2 on the [Roadmap](Roadmap), and the record of how it was built: the conversion from the old message models, the order of the work, and the facts check's counts along the way. What's built is on [Codec](Codec) and its reference pages.

> [!NOTE]
> **Read this page for the codec's history and the decisions behind it.** [Codec](Codec) describes what's built today.

## The idea

### In short

Every message is declared once as a C# type whose fields carry their exact bit widths, and a source generator writes its reader, writer and size from that declaration, for both directions. A field without a width doesn't compile. A table of facts about the client's own layouts, written as our own numbers and public in the repository, checks every declaration in CI.

### Why

The case for declaring every message once, with its widths explicit, is on [Codec](Codec#why-its-built-this-way).

## How it was built

### How the old models were converted

Stage 2 replaced the old hand-written models with declarations, and proved nothing changed on the wire before anything was fixed. The converter and the proof were deleted at `c5b0774` once that was done. This records what they did, because the declarations' first proof rests on it.

**The converter** read the old models with Roslyn's semantic model, statement by statement, asking for the overload the compiler chose so that a default width became an explicit one. It kept the old wire behaviour exactly, wrong widths included. It converted 1,089 of 1,254 types on its first pass and 1,165 once the types waiting on another followed; the rest were declared by hand, one union family at a time. The estimates from counting idioms beforehand had been 93% and 98%.

**The proof** paired every declared type with its old twin in a frozen copy of the old models. Each pair was filled from an empty instance and from at least 32 seeded random fills, enough to reach every arm of the widest union. Both writers had to put the same bytes and the same number of bits on the wire, and both readers had to read them back to the same values. A review closed three critical ways it could pass a wrong declaration and four lesser ones, and its own tests planted six kinds of mistake and caught each.

At `0f25afd` (run [38715582093](https://github.com/NexusTomorrow/server/actions/runs/38715582093)), 1,227 of 1,281 declared types were proven equal to the old code, 3 of them against its `Read` only, and 28 more through the types that hold them. The 26 left were all defects in the old code: floats read as integers, reads that always threw, one list's count sent for another's, missing counts, and a few miscounts and misorders.

Then the fixes began, one commit per cause the facts check reported. **The declaration follows the client,** so every correction moved a type out of agreement with the old code: at `07ccf71`, 1,155 were still equal to it, 27 through their holders, and 99 excluded, before the copy was deleted.

### The order of the work

The codec is built in three stages, each ending green in CI:

1. **The machinery:** the bit primitives and the hot-path switch, the declaration language, the generator, and the facts table with its check, proven on hand-written test messages.
2. **The conversion:** the converter, the proof against a copy of the old models, and the declarations replacing the old ones.
3. **The fixes:** one commit per cause the facts check reports, the opcode list's errata, and deleting the old code.

Stages 1 and 2 are built. Stage 3 stripped the old `Read` and `Write` methods from the declarations (1,302 of them, with the 35 members and types only they used, both dispatch factories, the injected constructors and the reflection that registered message types, which the generated registries replace), settled the opcode list and the swapped fields, brought the empty-path check down to 55 pinned disagreements, and deleted the old code. Its review closed it at `c6b56e9`, and the [message audit](Message-audit-design) takes over what's left, alongside the core skeleton.

**Retired at `c5b0774`:** `GamePacketReader`, `GamePacketWriter`, `IReadable`, `IWritable` and `MessageAttribute`; the old packet layer (the client and server packet types, the fragment buffer, the bit array and the packet exception); the converter, the frozen copy of the old models and the proof against them. Nothing in the tree reads or writes a message except the generated codec. Framing came back with the core's transport, built on the codec with a caller and tests, and writes the frame length at its true 32 bits where the old code cast it to 16 ([Gateway](Gateway)). `Network.World` and `Network.Auth` came under the analysers and nullable reference types at `9c93c58`, which leaves no project with either off.

### The facts check over time

The check began on the empty path alone, and compared whole trees from `d3aa2dd`. Each row is a run:

| Commit | Run | Agree | Pinned | What moved |
|---|---|---|---|---|
| **`eff7f77`** | [38723274664](https://github.com/NexusTomorrow/server/actions/runs/38723274664) | 811 of 927 | 116 | First pinned, on the empty path; 194 facts rows had no declared message yet |
| **`9a3a2c7`** | [38727448508](https://github.com/NexusTomorrow/server/actions/runs/38727448508) | 844 | 84 | Corrections, one commit per cause |
| **`07ccf71`** | [38728379667](https://github.com/NexusTomorrow/server/actions/runs/38728379667) | 873 | 55 | Corrections, one commit per cause |
| **`c5b0774`** | [38847142696](https://github.com/NexusTomorrow/server/actions/runs/38847142696) | 873 | 55 | The old code deleted; neither number moved |
| **`bd2ec2c`** | [38876037239](https://github.com/NexusTomorrow/server/actions/runs/38876037239) | 873 | 55 | Widths taken from the client's trees: five messages stopped disagreeing and five began, each declaring as 64-bit fields what the client copies as bytes |
| **`d3aa2dd`** | [38877084087](https://github.com/NexusTomorrow/server/actions/runs/38877084087) | 823 of 927 | 157 | Whole trees compared: 153 new pins below the empty path, 4 of the 55 carried over |
| **`7072554`** | [38877202011](https://github.com/NexusTomorrow/server/actions/runs/38877202011) | 1,015 of 1,119 | 157 | Every message the client registers declared, the 192 new ones under neutral names and agreeing |
| **`cd601a0`** | [38915570345](https://github.com/NexusTomorrow/server/actions/runs/38915570345) | 1,022 | 152 | The first area corrected ten facts rows (`0x010B`, `0x0247`, `0x025E`, `0x0262`, `0x0427`, `0x067B`, `0x0761`, `0x0856`, `0x090B`, `0x098B`) and settled pins of its own |
| **`c136cc7`** | [39003475287](https://github.com/NexusTomorrow/server/actions/runs/39003475287) | 1,030 | 104 | The union-tail form and a narrower fold since replaced settled 45 pins; correcting three of `0x0262`'s arms settled three more |
| **`cb7a9f0`** | [39054474869](https://github.com/NexusTomorrow/server/actions/runs/39054474869) | 1,087 | 43 | Comparing the same bits on every path settled 64 pins; three new disagreements in `0x098B`, whose union lacks an arm the client has |
| **`b094213`** | [39704303553](https://github.com/NexusTomorrow/server/actions/runs/39704303553) | 1,088 | 42 | Reading chat's channel key gave `0x01C0` the one-bit field its declaration lacked |
| **`7c40919`** | [39966867289](https://github.com/NexusTomorrow/server/actions/runs/39966867289) | 1,090 | 40 | Reading the guild's state messages declared `0x0954`'s two sides in full and `0x0489`'s entries without a guild id each, settling both pins |
| **`6485f50`** | [39968000618](https://github.com/NexusTomorrow/server/actions/runs/39968000618) | 1,092 | 38 | `0x046F` and `0x047A` carry the bare item record, without the six bits only `0x0111` adds, settling both pins |
| **`1cb344f`** | [39976128053](https://github.com/NexusTomorrow/server/actions/runs/39976128053) | 1,095 | 32 | Reading chat's line and its links settled six pins; one copy of two links had declared 14 bits where the client reads 32 |
| **`1931a18`** | [39980094104](https://github.com/NexusTomorrow/server/actions/runs/39980094104) | 1,096 | 31 | `0x015A`, the resurrection request, declared as the client reads it, 32, 7 and 32 bits, settling its pin |
| **`fa4824d`** | [39982250243](https://github.com/NexusTomorrow/server/actions/runs/39982250243) | 1,097 | 30 | `0x0738`, the formatted floater, declared as one text block where it had a list of them, settling its pin |
| **`112e7b0`** | [40022180021](https://github.com/NexusTomorrow/server/actions/runs/40022180021) | 1,098 | 25 | Reading the combat log, `0x0247`, arm by arm settled its five pins: a missing arm 34, arm 5's sixth field widened to 32 bits, and arms 11, 15 and 35 ending with the action |
| **`b355a2e`** | [40032720577](https://github.com/NexusTomorrow/server/actions/runs/40032720577) | 1,100 | 22 | Reading matchmaking gave each queued-players entry in `0x060A` its 2-bit sixth value and `0x05E7`'s killer union its arm 2, settling three pins |
| **`79d6838`** | [40043259323](https://github.com/NexusTomorrow/server/actions/runs/40043259323) | 1,102 | 20 | Reading the marketplace dropped the trailing 32-bit value from each CREDD history entry in `0x0978` and gave an auction search's rune slot filter in `0x07DC` its 32-bit minimum, settling both pins |
| **`35a9574`** | [40055001813](https://github.com/NexusTomorrow/server/actions/runs/40055001813) | 1,103 | 19 | Reading the map declared `0x01B4`'s explored hexes as bytes behind a 32-bit count, where a blob stood, settling its pin |
| **`d7033a9`** | [40066847332](https://github.com/NexusTomorrow/server/actions/runs/40066847332) | 1,104 | 18 | Reading support declared `0x033F`'s customer survey answer as one flat record, where a union stood, settling its pin |
| **`f2ad749`** | [40118426194](https://github.com/NexusTomorrow/server/actions/runs/40118426194) | 1,077 | 118 | The facts mark each field the client reads as a float, and the check compares encodings: 100 fields on 30 message sides that declarations read as integers are pinned until each field's encoding is settled |
| **`f2be972`** | [40122056833](https://github.com/NexusTomorrow/server/actions/runs/40122056833) | 1,104 | 18 | Declaring those 100 fields as floats, as the client reads them, settled every float pin |
| **`18cf1ed`** | [40130741824](https://github.com/NexusTomorrow/server/actions/runs/40130741824) | 1,101 | 21 | The facts mark the fields the client reads as signed integers and packed floats too; three signed fields that declarations read as unsigned are pinned until each field's sign is settled |
| **`23cf849`** | [40133200491](https://github.com/NexusTomorrow/server/actions/runs/40133200491) | 1,104 | 18 | Two of those fields declared signed, and the facts' signed mark on `0x0258`'s first field removed, since the client reads it unsigned, settled the three signed pins |

Most of the tree comparison's pins read "the client's full layout differs; settled when its area is read", because the [message audit](Message-audit-design) redeclares each message as its feature area is checked.

When the check was first pinned, its 116 entries held 117 disagreements, because one message has two problems on the same side:

| Pinned as | Entries | What it means |
|---|---|---|
| **Bits differ** | 65 | Real wire bugs: a different number of bits on the wire, so the client misreads everything after the field, such as 14 bits read where 32 are written |
| **Fields differ** | 41 | The same bits, with the client's fields drawn differently: 16 raw bytes where the client reads a GUID, two 32-bit halves where it reads one 64-bit integer, a flag and a 31-bit pad where it reads 32 bits. Nothing changes on the wire, but each is redeclared to the client's own fields |
| **Reordered** | 2 | `0x0094` and `0x0198`, each with two fields swapped |
| **Part missing** | 4 | The declaration lacks an array or string the client has |
| **No facts row** | 2 | The two opcodes the old enum got wrong |
| **Wrong direction** | 1 | Declared in a direction the client doesn't handle |
| **No arm zero** | 1 | A union missing its first arm |

## Decisions

### Locked

These come from the approved [server core design](Server-core-design):

- One declaration per message, every field with an explicit width; a field without one is a build error.
- A source generator writes read, write and size for both directions, so the test harness's headless client uses the same declarations as the server.
- Four computed shapes on top of fixed fields: strings, counted arrays, unions picked by a type field, and byte-aligned blobs.
- A public client-facts table checks every declaration in CI, and generated round trips cover every message.

Settled in the codec's first tasks:

- **A value or count that doesn't fit its field throws a `CodecException`,** and so does a read past the end of a message's body. The old writer silently dropped the high bits, and the old reader returned `0xFF` past the end; both turned a bug into a wrong value on the wire. A signed field is range-checked the same way, against the range its width can hold.
- **`[SInt(n)]` is two's complement in n bits, sign-extended on read; `[UInt(n)]` is unsigned.** The conversion kept each old field's bytes; which fields the client really treats as signed is checked field by field in the message audit.
- **A union with no arm for selector 0 marks its layout incomplete,** and the facts check reports that opcode as a failure, since its empty path can't be known from the declaration.
- **"Every message declared" meant every message the old code modelled.** 181 wire opcodes had no name, and the check across the whole registry counts and reports them without failing on them. The [message audit](Message-audit-design) widened it to every message the client registers: at `7072554` all 1,119 are declared, the ones the old code never had under neutral names.

Settled in stage 3, against the client:

- **The opcode list's errata.** A layout the old code filed under `0x776E`, a typo, moves to `0x076E`, and one filed under `0x0511`, which isn't a client opcode, moves to `0x0513`. `0x07DF`, now `RealmChoice`, is declared once. The layouts under `0x0851` and `0x0852` swap to the opcodes the client uses for them. `0x0635` and `0x03B3`, which the old code declared both ways, are declared client to server only, as the client handles them. The opcode list has since been rebuilt as exactly the client's 1,119 wire opcodes, under neutral names.
- **The two swapped field pairs,** in `0x0094` and `0x0198`, take the client's order.

### Rejected

Moved to [Codec](Codec#what-we-chose-not-to-do), with what killed each idea.

## Verification status

| Claim | Basis |
|---|---|
| **The old models' idioms and counts** (2,175 default-width calls, 55 types both ways, 5 that disagree, 26 irregular) | Counted from the old models' source |
| **The facts table checks itself too** | The first area's check found ten rows of the table wrong, each corrected at `614a690`; the checks run against each other, not only against the declarations |
| **70 layout mismatches** | The old models checked against the client's layout facts |
| **1,119 facts rows and their split** | The facts as recorded for build 16042 |
| **93% and 98% automatic** | Estimates from the idiom counts. The converter's first run took 87%, and 93% once dependents followed |
| **Stage 1 works** | CI run [38693188964](https://github.com/NexusTomorrow/server/actions/runs/38693188964) on `4bb1920`: 206 of 206 tests, 145 of them the codec's and 54 the generator's |
| **The same-bits comparison accepts nothing the wire rejects** | An independent checker built for its review, run over all 1,104 real message sides and 260,000 generated pairs |
| **The tests catch real mistakes** | Runs with a deliberate bug planted: a wrong bit order fails the writer, parity, string and every generated round-trip test; a width check that only counts fields fails the field-order test; a union writing the wrong selector fails exactly the two tests that should catch it |
| **The conversion changed no bits** | CI run [38715582093](https://github.com/NexusTomorrow/server/actions/runs/38715582093) on `0f25afd`, after a review closed the harness's false passes: 1,227 of 1,281 declared types proven bit for bit against their old twins over 37 seeds, 3 of them against the old `Read` only; 28 more proven through the types that hold them; 26 pinned exclusions, every one a defect in the old code. A run with three fields narrowed by one bit failed exactly the 12 types they touch. The first proper run differed on seven types, and none was a converter error: five surveys the old code could never read, a harness gap with nested messages, and a negative enum value the old writer could never send |
| **Deleting the old code changed nothing the facts check sees** | CI run [38847142696](https://github.com/NexusTomorrow/server/actions/runs/38847142696) on `c5b0774`: 215 of 215 tests; 873 of 927 declared messages agree with the client facts and 55 disagreements are pinned, as before |
| **The review's fixes are pinned** | A review of stage 1 found five medium and six low issues, all fixed. The ten tests added for them fail on the generator from before the fix (run [38693372302](https://github.com/NexusTomorrow/server/actions/runs/38693372302)) and pass after |

## Open questions

- None. What's left is the facts check's pinned list, which the [message audit](Message-audit-design) settles area by area.

## Where the code lives

| Piece | Path |
|---|---|
| The codec: the bit reader and writer and the declaration attributes | `Source/NexusTomorrow.Network.Codec/` |
| The client facts table | `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl` |
| The source generator | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The message declarations | `Source/NexusTomorrow.Network.World/`, `Source/NexusTomorrow.Network.Auth/` |
| The codec's and the generator's tests | `Tests/NexusTomorrow.Network.Codec.Tests/`, `Tests/NexusTomorrow.Network.Codec.Generator.Tests/` |
