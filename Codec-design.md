![design, committed](https://img.shields.io/badge/design-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap c3409ba](https://img.shields.io/badge/bootstrap-c3409ba-6e7781)](https://github.com/NexusTomorrow/server/commit/c3409ba) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39100555948)

How the server reads and writes every client message: one declaration per message, a source generator that writes its reader and writer, and a public table of the client's own layout facts that every declaration is checked against. It's build step 2 on the [Roadmap](Roadmap), done on `main`, and this page describes the codec as built. Every declared message's layout is in the generated [message reference](Messages), and how each one is checked against the client is on [Message audit design](Message-audit-design). Framing and transport belong to the core skeleton, not here.

## The idea

### In short

Every message is declared once as a C# type whose fields carry their exact bit widths, and a source generator writes its reader, writer and size from that declaration, for both directions. A field without a width doesn't compile. A table of facts about the client's own layouts, written as our own numbers and public in the repository, checks every declaration in CI.

### Why

The message models we started from were written by hand, a `Read` method and a `Write` method per type, and the width of most fields was a default rather than a decision.

- **Defaults hid the width.** Every reader and writer primitive took an optional width defaulting to the C# type's size, and enums defaulted to 64 bits. Of about 3,600 primitive calls in the model code, 2,175 left the width out, and no explicit width on the write side was over 32 bits. So every 64-bit field on the write side relied on a default, which is how enums reached 64 bits without anyone noticing.
- **The client disagreed.** A first check against the client's own layouts found 70 models wrong: 50 fixed layouts and 20 empty paths, mostly enums at the default 64-bit width. The full survey once every model was declared, under [The facts check](#the-facts-check), found 116.
- **Read and write drifted apart.** 55 types both read and write, and 5 of them disagree with themselves: one reads a field as a 16-bit packed float and writes it as a 32-bit float, another reads 14 bits and writes 32.

A field's width is a fact about the wire. Writing it down once, where the compiler can see it, removes the whole class of bug.

## How it works

### A declaration

`0x009A` is a client-to-server message of four fixed fields, 81 bits in all. Nobody has checked yet what it's for, so it carries neutral names:

```csharp
[WireMessage(GameMessageOpcode.Client009A, Direction.ClientToServer)]
public sealed partial class Client009A
{
    [UInt(32)] public uint Unknown0 { get; private set; }
    [UInt(16)] public ushort Unknown1 { get; private set; }
    [UInt(32)] public uint Unknown2 { get; private set; }
    [UInt(1)] public bool Unknown3 { get; private set; }
}
```

Wire order is declaration order. The width and the signedness are always explicit, never inferred from the C# type, because a float can travel as an integer and a narrow signed field can be read as unsigned. Once the [message audit](Message-audit-design) has established what the message and its fields mean, it takes the client's names, a summary on the type and on each field, and a `[Verified]` attribute saying how far it's been checked.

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
| **`[Verified(rung)]`** | A message | Nothing on the wire: how far the message has been checked against the client, as the [message audit](Message-audit-design) describes |

On a collection, the scalar attribute describes the element: `[Array(CountBits = 3), UInt(18)] List<uint>`. A member whose type is a `[WireStruct]` needs no attribute. A layout may derive from another `[WireStruct]`, and a message from another message; either way, the base's fields come first. A message can also sit inside another layout, as a member or a list element, since the client nests whole message bodies in lists (`0x0260` carries a list of `0x025F` bodies), unless it holds an aligned blob, which needs the byte boundary only a message's start guarantees.

### Where it lives

The bit reader and writer, the attributes, the layout types and the layout tree live in their own project, `NexusTomorrow.Network.Codec`. It's the first project marked as hot path, so the build bans LINQ, reflection, boxing conversions, streams and blocking calls in it (the [code standard](Code-standard) has the list). The reader and writer are `ref struct`s over spans, least significant bit first as the client reads and writes, and neither has a default width.

### What the generator writes

For each declared type: a reader, a writer, a size in bits, a constant for fixed layouts, the widths on its empty path, and its full [layout tree](#the-layout-tree), so the facts check can compare declarations without running anything. The tree is `WireLayout.TreeText`, and `WireLayout.Tree` parses it on first use. `[WireLayoutData]` carries it as well, so a struct declared in another assembly nests into its holder's tree, and a test holds every declared message's tree to the empty path the facts check already proves. One registry per assembly, `WireMessages`, holds every message's layout and a factory per direction keyed by opcode; it replaces the old reflection walk that found message types at start-up, and the [message reference](Messages) is generated from it. The write path allocates nothing: the size picks a pooled buffer, and the writer fills a span. A test measures a generated `Write` and requires zero allocated bytes, since the build's banned-API check can't see generated code.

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

The generator places each diagnostic on its declaration's syntax tree, so `.editorconfig` severities and `#pragma` reach it exactly as they reach the compiler's own: a warning such as `NTC003` can be suppressed for one file, with its reason. No project suppresses either warning today.

### The layout tree

Every layout, a declaration's or the client's, can be written as one tree in one line of text. The codec reads and writes that text with `WireTree.Parse` and `WireTree.Format`, as `WireNode`s.

A tree is a sequence of nodes in wire order. Structs dissolve into it: a nested struct's or a base type's nodes sit inline in the sequence that holds them, a fixed array repeats its element inline, a vector is one field per component, and a pad is fields of at most 64 bits. Only arrays and unions nest, because only they hold a sequence of their own.

| Text | Node | Empty path |
|---|---|---|
| **`32`** | A field of 32 bits, 1 to 64. Selectors and counts are fields too | `32` |
| **`w`** | A wide string: a 1-bit form flag, a 7 or 15-bit length, then UTF-16 units | `1 7` |
| **`n`** | A narrow string: the same header, then bytes | `1 7` |
| **`t`** | A terminated wide string: a 16-bit count including the terminator, then the units | `16 16` written, `16` read |
| **`b32`**, **`b32a`** | A blob with a 32-bit length; `a` when it starts on a byte boundary | The alignment bits, then `32` |
| **`[3:...]`** | An array whose count is the field at index 3 of the same sequence; the element's sequence follows the colon | Nothing |
| **`{3:0=(...),2=(...)}`** | A union whose selector is the field at index 3, with one arm per selector value, ascending, in decimal | Arm 0's empty path |
| **`?`** | A layout that contains itself, not expanded | Stops |

Nodes are separated by one space. An index counts nodes, not bits, in the sequence the array or union sits in, and the node it names must be a field that comes earlier.

| Layout | Tree |
|---|---|
| **`0x009A`**, four fixed fields | `32 16 32 1` |
| **Three strings, one of each kind** | `w n t` |
| **A test layout with a union inside each array element** | `14 64 w 5 [3:4 16 16 {0:0=(1),2=(18)}] 16` |
| **A byte-aligned envelope** | `5 b32a` |
| **A `NetworkGuid`, which dissolves into its holder** | `32 16 16 8 8 8 8 8 8 8 8` |

A disagreement is named by its opcode and side, then a path to its node: `[4]` is node 4 of the message's sequence, `.element` enters an array's element, and `.arm 0x02` enters a union's arm for selector 2. So in that test layout, `[4].element[3].arm 0x02[0]` is the first node of arm 2 of the union inside the fifth node's element.

### The client-facts table

One JSON Lines row per wire opcode, 1,119 rows: 366 client to server, 718 server to client and 35 both ways. A row holds the direction, and for each side whether the layout is fixed or computed, its total bits on the empty path, its field widths in order, where its computed parts (strings, arrays, unions, blobs) sit, and the client's full [layout tree](#the-layout-tree), in the same notation as `WireLayout.TreeText`. The widths are taken from the tree, so where the client copies raw bytes they're bytes:

```json
{"op":154,"dir":"c2s","c2s":{"kind":"fixed","bits":81,"widths":[32,16,32,1],"tree":"32 16 32 1"}}
```

A summary beside it, `wire-facts-16042.meta.json`, records the format (schema 2), the build and the row count. Three sides carry widths but no tree, all of them client envelopes: `ClientEnvelope` (`0x0244`), `NestedMessage` (`0x025C`) and `TaggedMessage` (`0x038C`); the summary counts them, they're checked on the empty path, and every other side's tree is held to the widths it gives. An empty message's tree is the empty string.

The table is our own numbers, kept beside the codec and public, so public CI checks it with no client data. It's regenerated for each client build outside the repository, and it holds for both the 64-bit and the 32-bit client of build 16042. Their trees agree on 1,145 of the 1,154 sides. Six, all envelopes, can't be compared between the two. Three differ: in each, the 32-bit client also accepts two selector values far outside the range, the top bit alone and all ones, and in `0x098B`, whose union inside its lists the table only shows since its correction, one arm differs as well. That one is settled when its area is checked.

**What it catches:** wrong widths, missing or extra fields, wrong enum widths, opcodes swapped between different layouts, fields swapped in order when their widths differ, and anywhere in a message's full layout: an array's element, a union arm that's missing or extra, a string of the wrong kind, a count or selector read from the wrong field. **What it can't see:** swaps of equal width, signedness, and meaning. Generated round-trip tests cover every declared message on top of it.

### The facts check

The facts check is a pinned test, and with the old code deleted it's the proof the declarations stand on. Every declared message's full layout tree is compared with the client's, node by node, and each disagreement is named by opcode, side and [path](#the-layout-tree), such as `0x01C3 client to server [4].element[3]`, and pinned with its reason. The test fails on a disagreement that isn't pinned, and on a pinned one that no longer occurs, so the list only shrinks when a fix lands; a run with one pin moved to a message that agrees failed with exactly those two complaints. Each pin also records the exact problem it covers, and the test fails when that problem's text changes, so a pin can't quietly come to cover a different fault in the same place. Several problems at one place are kept together on one pin.

Two layouts agree when they put the same bits on every path. Three pairs of forms are treated as equal before comparing, because the wire can't tell them apart:

- an array counted by a 1-bit field, and a union of nothing or one element;
- consecutive arrays that share one count and hold fields of one width, and a single array of their elements together;
- fields or strings that every arm of a union ends with, and the same reads after the union.

Where the two sides split a run of fields differently, such as one 14-bit field against an 8-bit and a 6-bit, they agree if the totals meet, nothing later reads those fields as a count or a selector, and the run crosses no string, array, union or blob. The same widths in another order, such as 8 then 16 against 16 then 8, are still reported.

**A message at `Fields` may not split a value the client reads whole.** The check fails a verified declaration that draws one client field as several, such as 8 and 6 against 14, unless the split is listed as settled, and that list starts empty. One declared field over several the client reads doesn't trip it. Each run reports the gate on its own line, at `cb7a9f0` "48 messages at fields; 0 splits settled". It can't see a split past the first node of a sequence that doesn't line up, which is always a reported disagreement anyway, on a side with no client tree, or in an arm only one side has.

For a selector wider than 8 bits, the client facts hold its arms only at 0, 1, 2, 3, `0xFF`, `0x100`, its top bit alone and all ones, so other values aren't compared. A layout that contains itself is reported, not expanded. The three client envelopes with no tree are checked on the empty path.

**At `d3aa2dd`** (run [38877084087](https://github.com/NexusTomorrow/server/actions/runs/38877084087)), comparing whole trees, 823 of the 927 declared messages agree with the client, and 157 disagreements are pinned. 153 of them are new, found below the empty path; most read "the client's full layout differs; settled when its area is read", because the [message audit](Message-audit-design) redeclares each message as its feature area is checked. Of the 55 empty-path pins, 4 carry over and the other 51 are gone, replaced by the tree comparison's own. At `7072554` (run [38877202011](https://github.com/NexusTomorrow/server/actions/runs/38877202011)) every message the client registers is declared: the 192 nobody had declared got neutral declarations made to agree with the client's trees, so 1,015 of 1,119 agree and the 157 pins stand. At `cd601a0` (run [38915570345](https://github.com/NexusTomorrow/server/actions/runs/38915570345)), 1,022 agree and 152 are pinned: checking the first area corrected ten rows of the facts table itself, where an array began a field late or a list sat in the wrong place (`0x010B`, `0x0247`, `0x025E`, `0x0262`, `0x0427`, `0x067B`, `0x0761`, `0x0856`, `0x090B`, `0x098B`), and the area's own corrections settled pins of their own. At `c136cc7` (run [39003475287](https://github.com/NexusTomorrow/server/actions/runs/39003475287)), 1,030 agree and 104 are pinned: the union-tail form above, and a narrower fold the same-bits rule has since replaced, settled 45 pins across `0x0262`, `0x0637`, `0x0638`, `0x073A`, `0x0753`, `0x075A`, `0x075B` and `0x075C`, and correcting three of `0x0262`'s arms settled three more. At `cb7a9f0` (run [39054474869](https://github.com/NexusTomorrow/server/actions/runs/39054474869)), 1,087 agree and 43 are pinned: comparing the same bits on every path settled 64 pins, most of them fields drawn differently from the client's over the same bits, and found three new disagreements in `0x098B`, whose union lacks an arm the client has, left for its area.

The check began on the empty path alone. When it was first pinned, at `eff7f77` (run [38723274664](https://github.com/NexusTomorrow/server/actions/runs/38723274664)), 811 of the 927 declared messages agreed with the client facts, and 194 facts rows had no declared message yet. The other 116 messages held 117 disagreements, pinned as 116 entries because one message has two problems on the same side:

| Pinned as | Entries | What it means |
|---|---|---|
| **Bits differ** | 65 | Real wire bugs: a different number of bits on the wire, so the client misreads everything after the field, such as 14 bits read where 32 are written |
| **Fields differ** | 41 | The same bits, with the client's fields drawn differently: 16 raw bytes where the client reads a GUID, two 32-bit halves where it reads one 64-bit integer, a flag and a 31-bit pad where it reads 32 bits. Nothing changes on the wire, but each is redeclared to the client's own fields |
| **Reordered** | 2 | `0x0094` and `0x0198`, each with two fields swapped |
| **Part missing** | 4 | The declaration lacks an array or string the client has |
| **No facts row** | 2 | The two opcodes the old enum got wrong |
| **Wrong direction** | 1 | Declared in a direction the client doesn't handle |
| **No arm zero** | 1 | A union missing its first arm |

The corrections brought it down. At `9a3a2c7` (run [38727448508](https://github.com/NexusTomorrow/server/actions/runs/38727448508)), 844 messages agreed and 84 disagreements were pinned; at `07ccf71` (run [38728379667](https://github.com/NexusTomorrow/server/actions/runs/38728379667)), 873 agree and 55 remain, and deleting the old code at `c5b0774` (run [38847142696](https://github.com/NexusTomorrow/server/actions/runs/38847142696)) changed neither number. Neither did taking the widths from the client's trees at `bd2ec2c` (run [38876037239](https://github.com/NexusTomorrow/server/actions/runs/38876037239)), though the list moved: five messages stopped disagreeing, and five began, each declaring as 64-bit fields what the client copies as bytes. Comparing whole trees replaced those numbers with the ones above.

### Irregular shapes

The old code had shapes a plain list of fields can't say. This is how each is declared:

- **A union family is a wire interface,** each arm with its `[UnionCase]`.
- **A family whose arms write the shared fields after their own,** which inheritance can't express, declares the shared fields in each arm, after its own, in wire order. Where the selector is written per element, the arms sit in a holder that keeps it.
- **The byte-aligned envelopes are blobs** whose 32-bit length counts itself; the packed one aligns after its first 5 bits.
- **The network guid is a 128-bit struct** of four fields.
- **Byte buffers are byte arrays,** fixed where their size is fixed, counted where it isn't.
- **Column-by-column records are parallel lists sharing one count,** and fields the old code wrote inline as a group are structs of their own.
- **Fixed-count lists are arrays,** padded to their count by their initializer.
- **Values the old code packed in its body are declared fields.**
- **A list with no count before it gets the count the client reads** there.
- **A member the old code wrote wider than its type,** chiefly an enum at the old 64-bit default, was declared at its type's width followed by a pad making up the rest, so no bits changed. The facts check then corrects each width to the client's.

### How the old models were converted

Stage 2 replaced the old hand-written models with declarations, and proved nothing changed on the wire before anything was fixed. The converter and the proof were deleted at `c5b0774` once that was done. This records what they did, because the declarations' first proof rests on it.

**The converter** read the old models with Roslyn's semantic model, statement by statement, asking for the overload the compiler chose so that a default width became an explicit one. It kept the old wire behaviour exactly, wrong widths included. It converted 1,089 of 1,254 types on its first pass and 1,165 once the types waiting on another followed; the rest were declared by hand, one union family at a time. The estimates from counting idioms beforehand had been 93% and 98%.

**The proof** paired every declared type with its old twin in a frozen copy of the old models. Each pair was filled from an empty instance and from at least 32 seeded random fills, enough to reach every arm of the widest union. Both writers had to put the same bytes and the same number of bits on the wire, and both readers had to read them back to the same values. A review closed three critical ways it could pass a wrong declaration and four lesser ones, and its own tests planted six kinds of mistake and caught each. At `0f25afd` (run [38715582093](https://github.com/NexusTomorrow/server/actions/runs/38715582093)), 1,227 of 1,281 declared types were proven equal to the old code, 3 of them against its `Read` only, and 28 more through the types that hold them. The 26 left were all defects in the old code: floats read as integers, reads that always threw, one list's count sent for another's, missing counts, and a few miscounts and misorders.

Then the fixes began, one commit per cause the facts check reported. **The declaration follows the client,** so every correction moved a type out of agreement with the old code: at `07ccf71`, 1,155 were still equal to it, 27 through their holders, and 99 excluded, before the copy was deleted.

### The order of the work

The codec is built in three stages, each ending green in CI:

1. **The machinery:** the bit primitives and the hot-path switch, the declaration language, the generator, and the facts table with its check, proven on hand-written test messages.
2. **The conversion:** the converter, the proof against a copy of the old models, and the declarations replacing the old ones.
3. **The fixes:** one commit per cause the facts check reports, the opcode list's errata, and deleting the old code.

Stages 1 and 2 are built. Stage 3 stripped the old `Read` and `Write` methods from the declarations (1,302 of them, with the 35 members and types only they used, both dispatch factories, the injected constructors and the reflection that registered message types, which the generated registries replace), settled the opcode list and the swapped fields, brought the empty-path check down to 55 pinned disagreements, and deleted the old code. Its review closed it at `c6b56e9`, and the [message audit](Message-audit-design) takes over what's left, alongside the core skeleton.

**Retired at `c5b0774`:** `GamePacketReader`, `GamePacketWriter`, `IReadable`, `IWritable` and `MessageAttribute`; the old packet layer (the client and server packet types, the fragment buffer, the bit array and the packet exception); the converter, the frozen copy of the old models and the proof against them. Nothing in the tree reads or writes a message except the generated codec. Framing came back with the core's transport, built on the codec with a caller and tests, and writes the frame length at its true 32 bits where the old code cast it to 16 ([Gateway](Gateway)). `Network.World` and `Network.Auth` came under the analysers and nullable reference types at `9c93c58`, which leaves no project with either off.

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

### Open

- Nothing from the declaration design itself. What's left is the facts check's pinned list, which the [message audit](Message-audit-design) takes over as it checks every message's full layout, purpose and fields against the client.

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

- Which client fields are signed, settled message by message at the audit's R3.
- Element layouts beyond the empty path, and union arms other than the first, which the facts table doesn't hold yet. The audit's full-layout check adds them.
- Whether the two old models that were never registered were meant to be live. They're converted either way.

## Where the code lives

| Piece | Path |
|---|---|
| The codec: the bit reader and writer and the declaration attributes | `Source/NexusTomorrow.Network.Codec/` |
| The client facts table | `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl` |
| The source generator | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The message declarations | `Source/NexusTomorrow.Network.World/`, `Source/NexusTomorrow.Network.Auth/` |
| The codec's and the generator's tests | `Tests/NexusTomorrow.Network.Codec.Tests/`, `Tests/NexusTomorrow.Network.Codec.Generator.Tests/` |
