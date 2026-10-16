![design, discussion](https://img.shields.io/badge/design-discussion-d4a72c) ![verified 2026-10-15](https://img.shields.io/badge/verified-2026--10--15-6e7781) [![bootstrap 07ccf71](https://img.shields.io/badge/bootstrap-07ccf71-6e7781)](https://github.com/NexusTomorrow/server/commit/07ccf71) [![run 2026-10-15](https://img.shields.io/badge/run-2026--10--15-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/38728379667)

How the server will read and write every client message: one declaration per message, a source generator that writes its reader and writer, and a public table of the client's own layout facts that every declaration is checked against. It's build step 2 on the [Roadmap](Roadmap). The shape is agreed in the [server core design](Server-core-design); the details on this page are still being settled, and the page moves to `published` when the plan for the step is agreed. Framing and transport belong to the core skeleton, not here.

## The idea

### In short

Every message is declared once as a C# type whose fields carry their exact bit widths, and a source generator writes its reader, writer and size from that declaration, for both directions. A field without a width doesn't compile. A table of facts about the client's own layouts, written as our own numbers and public in the repository, checks every declaration in CI.

### Why

The message models we started from were written by hand, a `Read` method and a `Write` method per type, and the width of most fields was a default rather than a decision.

- **Defaults hid the width.** Every reader and writer primitive took an optional width defaulting to the C# type's size, and enums defaulted to 64 bits. Of about 3,600 primitive calls in the model code, 2,175 left the width out, and no explicit width on the write side was over 32 bits. So every 64-bit field on the write side relied on a default, which is how enums reached 64 bits without anyone noticing.
- **The client disagreed.** A first check against the client's own layouts found 70 models wrong: 50 fixed layouts and 20 empty paths, mostly enums at the default 64-bit width. The full survey once every model was declared, under "Equivalence first, then fixes", found 116.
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

For each declared type: a reader, a writer, a size in bits, a constant for fixed layouts, and the widths on its empty path, so the facts check can compare declarations without running anything. One registry per assembly, `WireMessages`, holds every message's layout and a factory per direction keyed by opcode; it replaces the old reflection walk that found message types at start-up. The write path allocates nothing: the size picks a pooled buffer, and the writer fills a span. A test measures a generated `Write` and requires zero allocated bytes, since the build's banned-API check can't see generated code.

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
| **`NTC012`** | error | The type itself is misdeclared: a record, generic or nested in a generic type, both `[WireStruct]` and `[WireMessage]`, an abstract message, no parameterless constructor, a bad `[UnionCase]` value, opcode or direction, or a union arm holding an aligned blob, since an arm starts wherever its selector ends |
| **`NTC013`** | error | A `[UnionCase]` value its selector can't carry, so that arm could never be read back |

A type with any error gets no generated code at all, and neither does a type that nests or derives from it. So a bad declaration fails at the declaration, never somewhere in generated code.

The generator places each diagnostic on its declaration's syntax tree, so `.editorconfig` severities and `#pragma` reach it exactly as they reach the compiler's own: a warning such as `NTC003` can be suppressed for one file, with its reason. Until stage 3 settles each width from the facts, `Network.World` and `Network.Auth` suppress `NTC003` and `NTC006` for the whole project with `<NoWarn>`, since every converted model in them keeps the old widths.

### The client-facts table

One JSON Lines row per wire opcode, 1,119 rows: 366 client to server, 718 server to client and 35 both ways. A row holds the direction, and for each side whether the layout is fixed or computed, its total bits on the empty path, its field widths in order, and where its computed parts (strings, arrays, unions, blobs) sit:

```json
{"op":407,"dir":"c2s","c2s":{"kind":"fixed","bits":64,"widths":[64]}}
```

The table is our own numbers, kept beside the codec and public, so public CI checks it with no client data. It's regenerated for each client build outside the repository. Every row holds for both the 64-bit and the 32-bit client of build 16042: 1,112 rows are identical between them, none differs, and 3 rows are still empty for both.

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

The conversion has to change nothing before anything gets fixed. A temporary project holds an unchanged copy of the old models, and an equivalence harness pairs every declared type with its old twin by full name. A type with no twin fails, and every deliberate exclusion is pinned with its reason, so the list can't quietly grow.

**How a pair is checked.** The harness fills the declared type from an empty instance and from at least 32 seeded random fills, more where a union has more arms than that, so every arm of the widest union is filled at least once (37 seeds today); every value stays inside its field's width. An enum under `[UInt]` only gets non-negative values, since the old writer threw on a negative one and could never have sent it. The empty instance has every nested member present and every number, string and list empty, since the old models leave nested members null until a caller sets them. Both writers have to put the same bytes on the wire, and both readers have to read those bytes back to the same values. Bits are counted too: the bits the old writer wrote and the old reader took have to equal the declaration's measure. Bytes alone would miss a last field one bit too wide, whose extra zero bit hides in the final byte's padding. A run reports every type that differs, each with its first difference, so one failure never hides the rest.

**What keeps a pass honest.** A review of the harness found three critical ways it could pass a wrong declaration, and four lesser ones. Each is closed, and each closure has a test:

- **Which checks a pair gets is decided by the old type's actual `Read` and `Write` methods,** not by the interfaces it claims. A twin that implemented neither interface was counted as checked while nothing ran.
- **The old reader runs over a stream that throws past the end of the body.** On its own it took a missing byte as `0xFF`, so a field the declaration lacked could still have matched.
- **Every union selector the old code stores has to be read back by its `Read`, or be pinned with how its case values were checked.** Otherwise a case value could have been copied straight from the declaration and never compared. Thirteen holders are pinned this way, most as old writes that switch on the selector, each read to confirm it. For `ServerEntityCreate`, 25 of the 37 entity model case values were checked against the old entity classes, and the 12 the old code never builds are left for stage 3.
- **The read check feeds pad bits as zeros,** and what each old `Read` does with them is pinned.
- **Enough seeds run to reach every union arm.** At 32, arms past index 31 of the 35-arm combat log and the 37-arm entity model were never filled.
- **Everything the old models read through is frozen into the copy,** so no old model reads through a type the conversion changed.

**Where the old code is laid out differently.** Often the old code is right but shaped unlike the declaration, and the harness follows it rather than excluding the type:

- A union selector the old model computes from its arm is skipped, the way counts are.
- A union arm with no old twin is paired with whatever the old holder keeps for it: a member per arm where it has them (a kill notice's `KillerPlayer` and `KillerCreature`), or else its flat members by name. A list where the old code keeps bare arms is compared through the declaration's holder to the arm inside.
- Pinned rules, each with its reason, cover the rest: 7 row maps for columns the old code keeps as records, 7 value limits, 2 presets for a field that isn't on the wire but picks the old code's encoding, and 1 rename.
- A value limit is a proof only over the range the old code carries unchanged, such as an integer kept in a float below 2^24, and each limit states its range as its reason.
- Three types are checked against the old `Read` only, because their old `Write` is wrong: the two chat formats whose text seed it writes in 32 bits instead of 14, and the craft stats it packs high byte first. An excluded arm is never placed in a holder, so its holders are checked over their other arms; a read-only arm is checked through its holders' reads.

**The harness proves itself first.** Its own tests plant a wrong width, a reader that drops a bit, a wrong union arm, a member with no twin, a difference that only the empty instance shows, and a last field one bit too wide, and it catches every one; each pairing rule has a test pair of its own. A CI run with three fields narrowed by one bit failed exactly the 12 types they touch.

**Where it stands.** At `0f25afd`, with the review's fixes in, 1,227 of the 1,281 declared types are proven equal to the old code, 3 of them against its `Read` only, and 28 more are proven through the types that hold them. The mapping work turned 71 of the 97 exclusions at `cb1fc7f` into proofs. The 26 left are all defects in the old code, which stage 3 settles from the client facts:

| Defect | Types | What the old code does |
|---|---|---|
| **Floats read as integers** | 4 | Entity command arms whose old `Read` converts a float numerically, such as `SetRotationSplineCommand` |
| **The surveys** | 6 | The old `Read` asks for a 32-bit short and throws: five survey arms and `ClientCustomerSurveySubmit` |
| **A `Read` that always throws** | 2 | `ClientCinematicCameraSubjectPosVel` reads into a `Position` it never creates; `ClientHousingChangeInteriorWallpaper` reads into six array elements that are null |
| **The item and its holders** | 6 | The old `Write` sends one list's count as another's: `Item`, `InventoryItem`, `ServerItemAdd`, `ServerPlayerCreate`, `ServerGuildBankInventoryAdd` |
| **A missing count** | 3 | The old `Write` leaves out the 32-bit count the client reads before the elements, such as in `ServerGuildBankTabInventory` |
| **Other miscounts and misorders** | 5 | The craft stats' holder; a zone map's byte length sent as a count divided by 8; a played time converted inside `Write`; Steam achievement bytes decoded to text; a spell phase written as 32 bits where the client takes 8 |

**As stage 3 corrects declarations to the client, the exclusions grow, on purpose.** A corrected declaration no longer matches the old code, so it joins the exclusions with its correction as the reason, such as "the client takes the sigil result in 4 bits where the old code wrote 32; the declaration follows the client". At `07ccf71`, 1,155 types are still proven equal to the old code, 27 more through their holders, and 99 are excluded: the old code's defects plus every correction so far, each new one reading "the declaration follows the client" or naming the corrected type it nests. The facts check's pinned list shrinks by the same work.

The copy of the old models is deleted once stage 3 is done.

Then the fixes follow the facts check, one commit per cause. The check's output is the authority, not any list made beforehand.

That check is a pinned test. Every declared message is compared with the client facts for its opcode, and each disagreement is pinned by opcode and side with its reason. The test fails on a disagreement that isn't pinned, and on a pinned one that no longer occurs, so the list only shrinks when a fix lands; a run with one pin moved to a message that agrees failed with exactly those two complaints. When the test was first pinned, at `eff7f77` (run [38723274664](https://github.com/NexusTomorrow/server/actions/runs/38723274664)), 811 of the 927 declared messages agreed with the client facts, and 194 facts rows had no declared message yet. The other 116 messages held 117 disagreements, pinned as 116 entries because one message has two problems on the same side:

| Pinned as | Entries | What it means |
|---|---|---|
| **Bits differ** | 65 | Real wire bugs: a different number of bits on the wire, so the client misreads everything after the field, such as 14 bits read where 32 are written |
| **Fields differ** | 41 | The same bits, with the client's fields drawn differently: 16 raw bytes where the client reads a GUID, two 32-bit halves where it reads one 64-bit integer, a flag and a 31-bit pad where it reads 32 bits. Nothing changes on the wire, but stage 3 redeclares them to the client's own fields |
| **Reordered** | 2 | `ClientAuctionCancel` and `ServerP2PTradeUpdateMoney`, whose two fields are swapped |
| **Part missing** | 4 | The declaration lacks an array or string the client has |
| **No facts row** | 2 | The two opcodes the old enum got wrong |
| **Wrong direction** | 1 | Declared in a direction the client doesn't handle |
| **No arm zero** | 1 | The survey union, missing its first arm |

The corrections are bringing it down. At `9a3a2c7` (run [38727448508](https://github.com/NexusTomorrow/server/actions/runs/38727448508)), 844 messages agreed and 84 disagreements were pinned; at `07ccf71` (run [38728379667](https://github.com/NexusTomorrow/server/actions/runs/38728379667)), 873 agree and 55 remain. A few stay pinned on purpose for now, because their widths alone can't decide the right declaration.

### The order of the work

The codec is built in three stages, each ending green in CI:

1. **The machinery:** the bit primitives and the hot-path switch, the declaration language, the generator, and the facts table with its check, proven on hand-written test messages.
2. **The conversion:** the converter, the equivalence check against a copy of the old models, and the converted declarations replacing the old ones.
3. **The fixes:** one commit per cause the facts check reports, the opcode list's errata, and deleting the old models and primitives. It starts by stripping the old methods from the declared models, since nothing runs them now the conversion is done and the equivalence check compares against the frozen copy instead. With them go the dispatch factories, the injected constructors, and the old properties the converter kept beside the wire members, marked `[NotOnWire]`, except the few that hold genuine off-wire state. Code from the core skeleton on is written against the wire members only.

Stage 1 is built: the primitives, the declaration language, the generator, and the facts table at `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl`, with its check proven on test messages that mirror three of the client's. Stage 2's conversion is done: every message model in the network, auth and world projects is declared, and every type the old code carried correctly is proven against it. The 26 it carried wrong, and the facts check across every declared message, are stage 3.

Stage 3 has started. Its first task stripped the old code from the declared models: 1,302 old `Read` and `Write` methods, the 35 members and types only they used, both dispatch factories, the chat messages' injected constructors, and the reflection that registered message types at start-up. The generated registries replace that registration.

### What it retires

`GamePacketReader`, `GamePacketWriter`, `IReadable`, `IWritable`, the reflection registration and the two hand-written dispatch factories all go. So does the old packet layer: the client and server packet types, the fragment buffer and the bit array, which nothing in the tree uses any more. Framing comes back with the core skeleton's transport, built on the codec with a caller and tests, and writing the frame length at its true 32 bits where the old code cast it to 16. `Network.World` and `Network.Auth` turn nullable reference types on, which leaves no project with them off.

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

Settled in stage 3, against the client:

- **The opcode list's errata.** The guild recruitment details request moves from `0x776E` to `0x076E`, and the neighbour invite response from `0x0511`, which isn't a client opcode, to `0x0513`. `0x07DF` is declared once, as `ClientSelectRealm`. The two craft requests swap to the client's opcodes for their layouts. `0x0635` is declared in both directions, and the account friend invite client to server only, as the client handles them.
- **The two swapped field pairs** take the client's order: the auction cancel's item id and the trade money update's unit id come first.

### Open

- Nothing from the declaration design itself; what's left is the facts check's pinned list, worked down one cause at a time.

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
| **The conversion changes no bits** | CI run [38715582093](https://github.com/NexusTomorrow/server/actions/runs/38715582093) on `0f25afd`, after a review closed the harness's false passes: 1,227 of 1,281 declared types proven bit for bit against their old twins over 37 seeds, 3 of them against the old `Read` only; 28 more proven through the types that hold them; 26 pinned exclusions, every one a defect in the old code. A run with three fields narrowed by one bit failed exactly the 12 types they touch. The first proper run differed on seven types, and none was a converter error: five surveys the old code could never read, a harness gap with nested messages, and a negative enum value the old writer could never send |
| **The review's fixes are pinned** | A review of stage 1 found five medium and six low issues, all fixed. The ten tests added for them fail on the generator from before the fix (run [38693372302](https://github.com/NexusTomorrow/server/actions/runs/38693372302)) and pass after |

## Open questions

- Which client fields are signed.
- Element layouts beyond the empty path, and union arms other than the first, which the facts table doesn't hold yet.
- Whether the two old models that were never registered were meant to be live. They're converted either way.

## Where the code lives

| Piece | Path |
|---|---|
| The codec: the bit reader and writer and the declaration attributes | `Source/NexusTomorrow.Network.Codec/` |
| The client facts table | `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl` |
| The source generator | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The message declarations | `Source/NexusTomorrow.Network.World/`, `Source/NexusTomorrow.Network.Auth/` |
| The model converter | `Tools/NexusTomorrow.ModelConverter/` |
| The equivalence harness and the frozen old code it checks against | `Tests/NexusTomorrow.Network.Equivalence.Tests/`, `Tests/NexusTomorrow.Network.Legacy/` |
| The codec's and the generator's tests | `Tests/NexusTomorrow.Network.Codec.Tests/`, `Tests/NexusTomorrow.Network.Codec.Generator.Tests/` |
