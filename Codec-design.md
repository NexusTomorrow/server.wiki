![design, discussion](https://img.shields.io/badge/design-discussion-d4a72c) ![verified 2026-10-15](https://img.shields.io/badge/verified-2026--10--15-6e7781) [![bootstrap cb1fc7f](https://img.shields.io/badge/bootstrap-cb1fc7f-6e7781)](https://github.com/NexusTomorrow/server/commit/cb1fc7f) [![run 2026-10-15](https://img.shields.io/badge/run-2026--10--15-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/38706868953)

How the server will read and write every client message: one declaration per message, a source generator that writes its reader and writer, and a public table of the client's own layout facts that every declaration is checked against. It's build step 2 on the [Roadmap](Roadmap). The shape is agreed in the [server core design](Server-core-design); the details on this page are still being settled, and the page moves to `published` when the plan for the step is agreed. Framing and transport belong to the core skeleton, not here.

## The idea

### In short

Every message is declared once as a C# type whose fields carry their exact bit widths, and a source generator writes its reader, writer and size from that declaration, for both directions. A field without a width doesn't compile. A table of facts about the client's own layouts, written as our own numbers and public in the repository, checks every declaration in CI.

### Why

The message models we started from were written by hand, a `Read` method and a `Write` method per type, and the width of most fields was a default rather than a decision.

- **Defaults hid the width.** Every reader and writer primitive took an optional width defaulting to the C# type's size, and enums defaulted to 64 bits. Of about 3,600 primitive calls in the model code, 2,175 left the width out, and no explicit width on the write side was over 32 bits. So every 64-bit field on the write side relied on a default, which is how enums reached 64 bits without anyone noticing.
- **The client disagreed.** Checked against the client's own layouts, 70 models were wrong: 50 fixed layouts and 20 empty paths, mostly enums at the default 64-bit width.
- **Read and write drifted apart.** 55 types both read and write, and 5 of them disagree with themselves: one reads a field as a 16-bit packed float and writes it as a 32-bit float, another reads 14 bits and writes 32.

A field's width is a fact about the wire. Writing it down once, where the compiler can see it, removes the whole class of bug.

## How it will work

### A declaration

`ClientCastSpell` (`0x009A`) is four fixed fields, 81 bits in all:

```csharp
[WireMessage(GameMessageOpcode.ClientCastSpell, Direction.ClientToServer)]
public sealed partial class ClientCastSpell
{
    [UInt(32)] public uint ClientSpellCastUniqueId { get; set; }
    [UInt(16)] public ushort BagIndex { get; set; }
    [UInt(32)] public uint TargetUnitId { get; set; }
    [UInt(1)] public bool ButtonPressed { get; set; }
}
```

Wire order is declaration order. The width and the signedness are always explicit, never inferred from the C# type, because a float can travel as an integer and a narrow signed field can be read as unsigned.

### The attribute set

| Attribute | Goes on | Means on the wire |
|---|---|---|
| **`[WireMessage(opcode, direction)]`** | A partial class | A message root. Direction is client to server, server to client, or both |
| **`[WireStruct]`** | A partial class | A nested layout with no opcode, inlined where it's used |
| **`[UInt(n)]`**, **`[SInt(n)]`** | Integers, `bool`, enums | Zero-extended or sign-extended, 1 to 64 bits |
| **`[Float32]`**, **`[Float64]`**, **`[PackedFloat]`** | `float`, `double`, 2D and 3D vectors, quaternions | IEEE bits per component, or the client's 16-bit packed float; a quaternion is four floats in X, Y, Z, W order |
| **`[WideString]`**, **`[NarrowString]`**, **`[TerminatedWideString]`** | `string` | The client's three string encodings |
| **`[Array(CountBits = n)]`**, **`[Array(CountFrom = ...)]`** | Lists and arrays | A count of n bits just before the elements, or elements counted by an earlier field |
| **`[Count]`** | An integer field | A count shared by every array that names it |
| **`[FixedArray(n)]`** | Arrays | Exactly n elements, no count on the wire |
| **`[Union(Selector = ...)]`**, **`[UnionCase(value)]`** | An interface property, and each arm | A payload picked by an earlier field |
| **`[Blob(...)]`** | Bytes | Optional alignment, a length, raw bytes |
| **`[Pad(n)]`** | A `Pad` field | Zeros on write, skipped on read |
| **`[NotOnWire]`** | Any member | Left out of the layout |

On a collection, the scalar attribute describes the element: `[Array(CountBits = 3), UInt(18)] List<uint>`. A member whose type is a `[WireStruct]` needs no attribute. A layout may derive from another `[WireStruct]`, and a message from another message; either way, the base's fields come first. A message can also sit inside another layout, as a member or a list element, since the client nests whole message bodies in lists (`ServerMissileActorListAdd` carries `ServerMissileActorAdd`), unless it holds an aligned blob, which needs the byte boundary only a message's start guarantees.

### Where it lives

The bit reader and writer, the attributes and the layout types live in their own project, `NexusTomorrow.Network.Codec`. It's the first project marked as hot path, so the build bans LINQ, reflection, boxing conversions, streams and blocking calls in it (the [code standard](Code-standard) has the list). The reader and writer are `ref struct`s over spans, least significant bit first as the client reads and writes, and neither has a default width.

### What the generator writes

For each declared type: a reader, a writer, a size in bits, a constant for fixed layouts, and the widths on its empty path, so the facts check can compare declarations without running anything. One registry per assembly replaces the old reflection walk that found message types at start-up. The write path allocates nothing: the size picks a pooled buffer, and the writer fills a span. A test measures a generated `Write` and requires zero allocated bytes, since the build's banned-API check can't see generated code.

**A union's selector comes from its arm.** The writer takes the selector value from the arm's `[UnionCase]` and sets the selector property to match, so the two can't disagree. In the old code the selector was a separate property set by the caller. On read, an unknown selector throws; it never stops reading quietly.

The reader picks the arm by the selector's value on the wire. A `[UInt(n)]` selector carries its cases' unsigned bits even on a signed type, so case 200 is 200 on the wire and a signed enum's -1 under `[UInt(8)]` is 255; an `[SInt(n)]` selector compares its cases as signed numbers. One selector serves exactly one union.

**An aligned blob's alignment counts as a width on the empty path,** since the writer emits it: five bits followed by an aligned 32-bit length is `[5, 3, 32]`, 40 bits, which is what the client's facts say for that shape.

The generator refuses to emit code for a type that breaks a rule, and the build fails:

| Id | Severity | When |
|---|---|---|
| **`NTC001`** | error | A wire member has no encoding, isn't a `[WireStruct]` type and isn't `[NotOnWire]` |
| **`NTC002`** | error | A width the member's type can't hold, or outside its range: 1 to 64 bits, a `bool` only `[UInt(1)]`, a count or a blob length 1 to 32 |
| **`NTC003`** | warning, an error in our build unless suppressed with its reason | An enum member needs more bits than its field declares. The member stays, so a sentinel value that's never sent, such as a `None = 0xFFFFFFFF`, can be suppressed; writing it throws |
| **`NTC004`** | error | `CountFrom` or a union's selector names a member that's missing, declared later, or of the wrong kind, or two unions share one selector, which the writer can only set from one arm |
| **`NTC005`** | error | Two messages share an opcode and direction, or two arms share a union value |
| **`NTC006`** | warning, an error in our build | `[UInt(n)]` on a signed integer narrower than its type, so a negative value can't be written. Enums are exempt; `NTC003` covers them |
| **`NTC007`** | error | Wire members spread across the parts of a partial class, so their order is undefined |
| **`NTC008`** | error | The type, or a type containing it, isn't `partial` |
| **`NTC009`** | error | An attribute misused: both or neither of `CountBits` and `CountFrom`, a float attribute on an integer, a union type that isn't a wire interface or abstract `[WireStruct]`, an abstract `[WireStruct]` held as a plain member, a member with no setter, a `[Count]` no array names |
| **`NTC010`** | error | A union type with no arm in the assembly |
| **`NTC011`** | error | An aligned blob outside a `[WireMessage]`, the only kind of type that starts on a byte boundary |
| **`NTC012`** | error | The type itself is misdeclared: a record, generic or nested in a generic type, both `[WireStruct]` and `[WireMessage]`, an abstract message, no parameterless constructor, or a bad `[UnionCase]` value, opcode or direction |
| **`NTC013`** | error | A `[UnionCase]` value its selector can't carry, so that arm could never be read back |

A type with any error gets no generated code at all, and neither does a type that nests or derives from it. So a bad declaration fails at the declaration, never somewhere in generated code.

The generator places each diagnostic on its declaration's syntax tree, so `.editorconfig` severities and `#pragma` reach it exactly as they reach the compiler's own: a warning such as `NTC003` can be suppressed for one file, with its reason. Until stage 3 settles each width from the facts, `Network.World` and `Network.Auth` suppress `NTC003` and `NTC006` for the whole project with `<NoWarn>`, since every converted model in them keeps the old widths.

### The client-facts table

One JSON Lines row per wire opcode, 1,119 rows: 366 client to server, 718 server to client and 35 both ways. A row holds the direction, and for each side whether the layout is fixed or computed, its total bits on the empty path, its field widths in order, and where its computed parts (strings, arrays, unions, blobs) sit:

```json
{"op":407,"dir":"c2s","c2s":{"kind":"fixed","bits":64,"widths":[64]}}
```

The table is our own numbers, kept beside the codec and public, so public CI checks it with no client data. It's regenerated for each client build outside the repository.

**What it catches:** wrong widths, missing or extra fields, wrong enum widths, opcodes swapped between different layouts, and fields swapped in order when their widths differ. **What it can't see:** swaps of equal width, signedness, and meaning. Generated round-trip tests cover every declared message on top of it.

### Converting the old models

A one-off converter, `Tools/NexusTomorrow.ModelConverter`, reads the old models with Roslyn's semantic model. It walks each `Read` and `Write` body statement by statement, matches each call against a set of patterns, and asks for the overload the compiler chose, so a default width becomes an explicit one. Counts are matched to their lists, fixed arrays come from their initialisers, and constant zeros become pads. It keeps today's wire behaviour exactly, wrong widths included.

A type converts only when its `Read` and `Write` agree and everything it nests or derives from converts too. The converter rewrites it in place: the codec attribute, `partial` and `sealed`, the wire attributes in wire order, and `[NotOnWire]` on every other member. Then `dotnet format` runs over what it wrote. Every type it leaves as it was goes into a report, with the reason. Its patterns are tested on models compiled against the real old reader and writer.

| Share | Types, of 1,253 with a layout |
|---|---|
| **Converted by the core patterns** | about 1,167 (93%) |
| **Once unions, columnar arrays, inheritance and envelopes are added** | about 1,227 (98%) |
| **By hand** | 26, each with a reason: manual bit packing, computed values, padding loops, a selector that isn't on the wire, or a `Read` and `Write` that disagree |
| **The first real run** | 1,089 of 1,254 (87%) converted on the first pass; 1,165 (93%) once the types that only wait on another one follow |
| **Now** | All 1,254 declared. The converter took 1,089 on its first pass and more as each hand-declared root let its dependents through; the rest were declared by hand |

Those first three rows were estimates from counting the idioms; the last is what the converter actually did. A type it can't convert keeps its old code untouched and goes into the converter's report with its reason, so nothing slips through.

The 165 it left, by reason:

| Why it stayed | Types |
|---|---|
| **It nests or derives from a type that stayed.** Its own body matched | 76 |
| **A statement the converter doesn't read:** union dispatch on a type field, columnar writes of one field per element, the five byte-aligned envelopes, the old bit array's buffers, values computed or packed in the body | 65 |
| **A base type's fields written after the derived type's own** (the story actor arms), which a declaration can't say, since base fields come first | 6 |
| **A list or array with no count before it,** counted elsewhere or sized by the caller | 5 |
| **A float read or written through an integer call** | 4 |
| **Built through dependency injection,** with no parameterless constructor | 3 |
| **A `List<T>` with a fixed element count,** where a fixed array needs `T[]` | 3 |
| **`Read` and `Write` disagree:** 14 bits read, 32 written | 2 |
| **A member typed as a union interface** | 1 |

So 89 are roots and 76 follow them. The roots are converted by hand, one union family at a time, with the converter rerun after each batch to pick up the dependents, which convert as soon as everything they hold is declared. The converter isn't extended further: what's left is unions, irregular bodies and envelopes, and each needs a person's call.

The calls made so far, in the union families outside the entity models:

- **Each union family's interface becomes a wire interface,** and every arm gets its `[UnionCase]`, so the chat formats, `/who` parameters, auction filters, customer surveys and combat log entries are declared unions.
- **Story actors write their shared fields after their own,** which inheritance can't express, so each actor arm redeclares the shared fields after its own, in wire order.
- **Story actors and quest Lua events sit in a holder that keeps their type,** because the old code wrote the selector per element.
- **The two chat formats whose `Read` and `Write` disagree** are declared from the old `Read`, 14 bits, and pinned as exclusions with the types that hold them; the facts check settles them in stage 3.
- **The chat messages built through dependency injection** get a parameterless constructor beside the injected one.
- **Every new union family is proven against the old code,** including the combat log's computed selector and the story actors, Lua events and auction filters the old code keeps as bare arms, through the harness's shape mappings. A type the old model genuinely can't prove joins the pinned exclusions with its reason, and stage 3's facts check covers it instead.
- **`ServerQuestLuaEvent`'s event id keeps the old code's 16 bits** for now, so the pair proves. The client facts give 14 bits for that message, a fix stage 3 makes.

The calls in the envelopes, bit arrays, column-by-column lists and computed bodies:

- **The byte-aligned envelopes are blobs** whose 32-bit length counts itself; the packed world message aligns after its first 5 bits.
- **The network guid is a 128-bit struct,** and its `Guid` is computed from the four fields, so either reader sets it.
- **Every old bit array becomes the byte array its buffer is:** fixed where its size is, counted for the zone map. The equivalence check compares the two by the buffer's bytes.
- **Column-by-column records are parallel lists sharing one count,** and the mission and recruitment fields the old code wrote inline become structs of their own.
- **Fixed-count lists become arrays.** The guild's ranks are padded to 10 by their initializer, where the old code padded them inside `Write`.
- **Values packed in the old code's body become declared fields:** the split 32-bit statistics, the craft stats bytes and the guild operation's argument.
- **Lists with no count before them get the count the client actually reads** there.

The conversion covers 927 messages (918 world, 6 auth, 3 in the shared network project) and 326 nested types. The STS login messages are XML, not bits, and stay out of it. The awkward cases, as planned for stage 2:

- **Members written wider than their type,** chiefly enums at the old 64-bit default (11 writes in 10 files, and one read): the converter declares the member at its type's own width followed by a pad that makes up the rest. That's byte for byte what the old code sent, and it keeps the rule that a width fits its type. Stage 3 then corrects each width from the facts table.
- **Unions replace the dispatch factories.** The chat formats, picked through keyed dependency injection, and the entity commands, found by reflection, become `[Union]` families like the other six, and the two chat messages lose their service-provider constructors.
- **The old bit array and network guid types** are converted by hand: the bit array as a fixed or counted byte array by its size, the guid as a `[WireStruct]`.
- **Two models that were never registered** as messages are converted like the rest, and reported.
- **A converted type keeps its old methods until stage 3.** Its old `Read` and `Write` sit beside the generated ones, which take the new reader and writer, so nothing that holds it has to convert at the same moment. Otherwise one irregular message would hold back every other user of a shared type like `Identity`. A type converts once everything it nests or derives from has; stage 3 strips the old methods with the old primitives.

### Equivalence first, then fixes

The conversion has to change nothing before anything gets fixed. A temporary project holds an unchanged copy of the old models, and an equivalence harness pairs every declared type with its old twin by full name. A type with no twin fails, and the few deliberate exclusions are pinned to a fixed count, so the list can't quietly grow. At `cb1fc7f` there are 97, each with a one-line reason in the harness. They fall into two kinds.

**Shapes the harness can't map yet.** The old code is right, but laid out differently from the declaration. The harness work in progress is meant to turn these into proofs; "planned" here is intent, and the result comes with its run.

| Group | Types | The difference | Planned |
|---|---|---|---|
| **Union payloads kept flat** | 37 | The old model keeps a union's fields flat on the holder and writes them in a switch; the declaration holds one union member. Arms with no old type, their holders, the types that nest one, and `ServerMatchingPvpKillNotification` | Map arms onto flat members by name. A throwaway check already proved all 37 |
| **Rows written as columns** | 9 | The old model keeps a list of records and writes each field as a column; the declaration holds the columns. `ServerGroupPositionUpdate`, `ServerQuestInit`, `ServerStoreOffers` and their kin | A pinned column-to-row map |
| **Values right for part of their range** | 16 | Values kept in a float that are sometimes integers, a stat type that picks the encoding without going on the wire, and a group member's stat list the old `Write` replaced with five defaults, with their holders | Pinned value limits |
| **The three entity command holders** | 3 | They hold the four float-through-integer arms below | Check them over every other arm |
| **The chat seed** | 5 | The old code reads the random text seed in 14 bits and writes it in 32; `ChatFormatAlien`, `ChatFormatProfanity` and the three types holding them | Check against the old `Read` only |

**Defects in the old code.** These stay excluded, and stage 3 settles each from the client facts.

| Group | Types | The defect |
|---|---|---|
| **Floats read as integers** | 4 | Entity command arms whose old `Read` converts a float numerically, such as `SetRotationSplineCommand` |
| **The surveys** | 6 | The old `Read` asks for a 32-bit short and throws: five survey arms and `ClientCustomerSurveySubmit` |
| **A `Read` that always throws** | 2 | `ClientCinematicCameraSubjectPosVel` reads into a `Position` it never creates; `ClientHousingChangeInteriorWallpaper` reads into six array elements that are null |
| **The item and its holders** | 6 | The old `Write` sends one list's count as another's: `Item`, `InventoryItem`, `ServerItemAdd`, `ServerPlayerCreate`, `ServerGuildBankInventoryAdd` |
| **A missing count** | 3 | The old `Write` leaves out the 32-bit count the client reads before the elements, such as in `ServerGuildBankTabInventory` |
| **Other miscounts and misorders** | 6 | Craft stats packed high byte first and read low byte first, with its holder; a zone map's byte length sent as a count divided by 8; a played time converted inside `Write`; Steam achievement bytes decoded to text; a spell phase written as 32 bits where the client takes 8 |

So up to 70 of the 97 should become proofs. The other 27 are the old code being wrong, which is exactly what stage 3 exists to fix.

For each pair, the harness fills the declared type from an empty instance and from 32 seeded random fills, every value inside its field's width and every union arm visited. An enum under `[UInt]` only gets non-negative values, since the old writer threw on a negative one and could never have sent it. The empty instance has every nested member present and every number, string and list empty, since the old models leave nested members null until a caller sets them. Both writers have to put the same bytes on the wire, and both readers have to read those bytes back to the same values. Bits are counted too: the bits the old writer wrote and the old reader took have to equal the declaration's measure. Bytes alone would miss a last field one bit too wide, whose extra zero bit hides in the final byte's padding. A run reports every type that differs, each with its first difference, so one failure never hides the rest.

Where the old code is shaped differently from the declaration but sends the same bytes, the harness maps across the difference rather than excluding the type. A union selector the old model computes from its arm is skipped, the way counts are, and a list where the old code keeps bare arms is compared through the declaration's holder to the arm inside. Each mapping is proven on test pairs shaped like the old code first.

The harness proves itself first. Its own tests plant a wrong width, a reader that drops a bit, a wrong union arm, a member with no twin, and a difference that only the empty instance shows, and it catches every one. The copy of the old models is deleted once the whole conversion is green.

Then the fixes follow the facts check, one commit per cause. The check's output is the authority, not any list made beforehand.

### The order of the work

The codec is built in three stages, each ending green in CI:

1. **The machinery:** the bit primitives and the hot-path switch, the declaration language, the generator, and the facts table with its check, proven on hand-written test messages.
2. **The conversion:** the converter, the equivalence check against a copy of the old models, and the converted declarations replacing the old ones.
3. **The fixes:** one commit per cause the facts check reports, the opcode list's errata, and deleting the old models and primitives.

Stage 1 is built: the primitives, the declaration language, the generator, and the facts table at `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl`, with its check proven on test messages that mirror three of the client's. Stage 2's conversion is done: every message model in the network, auth and world projects is declared. The equivalence check proves most of them byte for byte against the old code, and is being taught to map the old code's flatter layouts so the remaining exclusions become proofs. The facts check across every declared message comes in stage 3.

### What it retires

`GamePacketReader`, `GamePacketWriter`, `IReadable`, `IWritable`, the reflection registration and the two hand-written dispatch factories all go. `Network.World` and `Network.Auth` turn nullable reference types on, which leaves no project with them off.

## Decisions

### Locked

These come from the approved [server core design](Server-core-design):

- One declaration per message, every field with an explicit width; a field without one is a build error.
- A source generator writes read, write and size for both directions, so the test harness's headless client uses the same declarations as the server.
- Four computed shapes on top of fixed fields: strings, counted arrays, unions picked by a type field, and byte-aligned blobs.
- A public client-facts table checks every declaration in CI, and generated round trips cover every message.

Settled in the codec's first tasks:

- **A value or count that doesn't fit its field throws a `CodecException`,** and so does a read past the end of a message's body. The old writer silently dropped the high bits, and the old reader returned `0xFF` past the end; both turned a bug into a wrong value on the wire. A signed field is range-checked the same way, against the range its width can hold.
- **`[SInt(n)]` is two's complement in n bits, sign-extended on read; `[UInt(n)]` is unsigned.** Which of the old fields are really signed is decided field by field during the conversion, keeping today's bytes.
- **A union with no arm for selector 0 marks its layout incomplete,** and the facts check reports that opcode as a failure, since its empty path can't be known from the declaration.
- **"Every message declared" means every message the old code modelled.** 181 wire opcodes have no name; the check across the whole registry counts and reports them without failing on them, because declaring one needs to know what its fields mean.

### Open

- **Errata in the old opcode list,** each fixed in its own commit: `0x776E` should be `0x076E`; `0x07DF` is declared under two names; `0x0511` isn't a client opcode; one message named as server-sent is sent by the client; `0x0851` and `0x0852` look swapped by their layouts, an inference still to check.

### Rejected

| Idea | What killed it |
|---|---|
| **Keeping default widths on the primitives** | Defaults are how 64-bit enums went unnoticed. The new primitives have none |
| **Generating declarations from the facts table** | It holds widths on the empty path only: no names, no types, no element layouts, no union arms past the first. It's the check, never the source |
| **Inferring signedness or float encoding from the C# type** | A float already travels as an integer in one of the old models; the declaration says the encoding |
| **A simple "columnar" flag for arrays written column by column** | One message writes a scalar between its two columns, so arrays bind to a named count field instead |
| **Fixing mismatches during the conversion** | A conversion that also fixes can't be proven equivalent. Equivalence first, then one fix per cause |

## Verification status

| Claim | Basis |
|---|---|
| **The old models' idioms and counts** (2,175 default-width calls, 55 types both ways, 5 that disagree, 26 irregular) | Counted from the old models' source |
| **70 layout mismatches** | The old models checked against the client's layout facts |
| **1,119 facts rows and their split** | The facts as recorded for build 16042 |
| **93% and 98% automatic** | Estimates from the idiom counts; the converter's first run reports the real share |
| **Stage 1 works** | CI run [38693188964](https://github.com/NexusTomorrow/server/actions/runs/38693188964) on `4bb1920`: 206 of 206 tests, 145 of them the codec's and 54 the generator's |
| **The tests catch real mistakes** | Runs with a deliberate bug planted: a wrong bit order fails the writer, parity, string and every generated round-trip test; a width check that only counts fields fails the field-order test; a union writing the wrong selector fails exactly the two tests that should catch it |
| **The conversion changes no bytes** | CI run [38706868953](https://github.com/NexusTomorrow/server/actions/runs/38706868953) on `cb1fc7f`, with every model declared: 1,179 of 1,281 declared types proven byte for byte against their old twins, both ways; 5 more proven through the types that hold them; 97 pinned exclusions, each with its reason. The first proper run differed on seven types, and none was a converter error: five surveys the old code could never read, a harness gap with nested messages, and a negative enum value the old writer could never send |
| **The review's fixes are pinned** | A review of stage 1 found five medium and six low issues, all fixed. The ten tests added for them fail on the generator from before the fix (run [38693372302](https://github.com/NexusTomorrow/server/actions/runs/38693372302)) and pass after |

## Open questions

- Which client fields are signed.
- Element layouts beyond the empty path, and union arms other than the first, which the facts table doesn't hold yet.
- Whether the two old models that were never registered were meant to be live. They're converted either way.
