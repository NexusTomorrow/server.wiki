![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 052911f](https://img.shields.io/badge/dev-052911f-6e7781)](https://github.com/NexusTomorrow/server/commit/052911f) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40122583205)

How we establish exactly how to talk to the 16042 client, for every message it registers, before any feature code depends on one. It runs alongside the core skeleton on the [Roadmap](Roadmap), milestone one's messages first, and builds on the declarations and facts check described on [Codec](Codec). What the server does with each message is out of scope: that starts with the core skeleton.

## The idea

### In short

We assume every message, opcode and field we inherited is wrong until the client says otherwise, and check every one of them before anything uses it, milestone one's first. Each declaration records how far it has been verified, and a test holds it there. A client message is handled once its fields are verified, or once its purpose is and every member its handler reads is too, and a message is sent once its purpose is and every member the server sets is too. Until then a message carries a neutral name, and the results are published here as a [protocol reference](Messages) generated from the declarations.

### Why

**A misread is silent.** When the server sends a message the client reads differently, the client takes the wrong bits or the wrong meaning and carries on, and the symptom shows up far from the cause. The only defence is to know each message before anything depends on it.

**The old code is wrong at every level.** Measured against the client, it has a mistyped opcode (`0x776E` for `0x076E`), one that isn't a client opcode at all (`0x0511`), a swapped pair (`0x0851` and `0x0852`), three messages declared in the wrong direction, 116 disagreements on the empty path alone, two reordered field pairs, nine command fields typed as integers where the client uses floats, and a vector named `Rotation` that's a start position. The layout check catches only some of that, and none of the meaning.

**A name is a claim.** The old code called `0x0111` `ServerItemAdd`, and a name like that tells everyone after what the message is for, whether or not anyone checked. Every name we inherited was a guess of that kind, so a name has to be earned the same way a width is.

## How it will work

### The rungs

Each message climbs five rungs, and reaches one only with every rung below it.

| Rung | Name | Established when we know |
|---|---|---|
| **R0** | Identity | The opcode exists, and which way it travels |
| **R1** | Layout | The same bits on every path: every field, array element, union arm and string, in order, at its width, with a run of fields free to be split differently where nothing depends on the split |
| **R2** | Purpose | What the message is for, and so its name |
| **R3** | Fields | Each field's meaning: its unit, range or set of values, the table an id indexes, integer or float, signed or not |
| **R4** | Conversation | When it may be sent, what has to come before it, and what the client does or sends in reply |

R0 and R1 are checked mechanically, for every message at once. R2 and R3 are established for every message, milestone one's first and each one before the core uses it, and each one also records the message's own side of the conversation: what state the client checks, and what it sends back. R4 needs the whole flow, so it's established flow by flow, milestone one's first; a message reaches it when every flow it takes part in is done.

**Only what's established reaches a declaration.** A fact reaches a declaration only when two independent readings of the client agree on it, or the client is seen confirming it on two separate occasions, and a claim that isn't settled holds its message below the rung it would complete. A message whose values the client names only in its interface stays at `Purpose` until those names are checked too.

### What a verified message looks like

A verified declaration carries the client's own names for the message, its nested types and its fields, and its rung in a `[Verified]` attribute beside `[WireMessage]`:

| Where | Says |
|---|---|
| **The type's `<summary>`** | What the message is for |
| **Each member's `<summary>`** | The field's meaning, unit and range |
| **`<remarks>`** | The conversation, where it's known |
| **`[Verified(Rung.Fields)]`** | The highest rung reached: `Purpose`, `Fields` or `Conversation`. No attribute means R1 at most, since R0 and R1 come from the facts check |
| **`[LayoutConfirmed]`** | The client takes the message's layout as declared, every member's width and order. It's independent of the rung, so a layout can be confirmed before its meaning is |
| **`[Dormant]`** | The 16042 client never acts on the message: it never sends it and does nothing with it when it arrives. The server never sends or handles it either, whatever its rung |

An enum-typed field gets its enum back only once its set of values is confirmed, and the enum's member names are checked against the values the client tells apart. A value may take the name the client ships for it in plain view, in a table or its public add-on interface, or one plain English word the client also uses, such as *offline* or *low*; never the interface's own text, nor a name found only inside the executable. Otherwise values are described in our own words.

### The test that holds it

`RegistryVerificationTests`, beside the facts check and in the same shape, built at `fadf745`. Each run reports how far the audit has got; at `052911f`, with pregame, world entry, the tagged wrapper, movement, logout and the areas swept since merged, it reads "1119 declared messages: 483 read to fields; 70 dormant; 566 unverified."

- **Every declared message is at `Fields` or above, marked `[Dormant]`, or listed in a pinned `Unverified` set.** A listed message that reaches `Fields` or is marked dormant fails as stale, so the list only ever shrinks. A dormant message below `Fields` counts apart, as dormant. It starts as every declaration and ends empty.
- **A message at `Purpose` or above has a name of its own and a `<summary>`.** Its neutral `Client`, `Server` or `Message` number gives way to a name for what it does. At `Fields` or above, every wire member of every layout it reaches has a summary, whatever the member's accessibility and whichever model project holds the layout, and a member still named `Unknown<n>`, or `Unknown<n>Bit<m>` and `Unknown<n>Bits<m>To<k>` for one bit or a run of bits of a neutral field split at the client's own field boundaries, begins its summary with "The client gives this value no meaning." One sentence covers both directions: a value the client ignores when it reads, and one it writes with no meaning.
- **The core holds the gate at run time,** member by member ([Gateway gate](Gateway-gate)). A dormant message is never sent, whatever its rung. Any other message may be sent once it's at `Fields`, or at `Purpose` with every member the server sets marked verified, the rest at their defaults; how a member is marked and judged is on [Codec declarations](Codec-declarations#verified-members). A client message is handled once it's at `Fields`, or at `Purpose` on an opcode table row marked to read only verified members; that row's list of members sits beside the code that reads them, and a test holds every one of them to its mark. Anything short of that is dropped unread, or, when sending, is an error in our own code.
- **Every marked member has a summary,** and the test fails a mark without one.
- **A layout-confirmed message agrees with the client facts** on every side it travels, field for field, with no split but a settled one and no pinned disagreement on it ([Codec facts check](Codec-facts-check#a-confirmed-layout)).
- **A dormant message has no opcode table row,** isn't on the `Unverified` list, and is never also layout-confirmed, since the client never takes it as a message of its own.

The build writes XML documentation for `Network`, `Network.Auth` and `Network.World`, and the test reads it. CS1591 is off for the wire declarations, because the test enforces documentation by rung instead, and a message nobody has checked shouldn't be made to describe itself.

### Neutral names

Everything not yet verified gets a name built from its position, so nothing in the code claims a meaning nobody has checked, and anyone can check a name without a lookup table.

| Thing | Neutral name | Example |
|---|---|---|
| **Opcode, one way** | `Client` or `Server` and four hex digits | `Client0360`, `Server007E` |
| **Opcode, both ways** | `Message` and four hex digits | `Message003D` |
| **Message type** | Its opcode's name | `Server007E` |
| **Nested struct** | Its first holder (the lowest opcode), `Part`, and its order of first appearance | `Server007EPart0` |
| **Union interface** | `I`, its holder, `Union`, and its order | `IClient07DCUnion0` |
| **Union arm** | Its holder, `Union` and its order, `Arm`, and the selector value in hex | `Client07DCUnion0Arm01` |
| **Field** | `Unknown` and its position in the declaration, from 0 | `Unknown0`, `Unknown1` |
| **One bit of a field declared bit by bit** | The field's neutral name, `Bit`, and the bit's position, from 0 | `Unknown3Bit0` |
| **Enum-typed field** | The smallest unsigned integer that holds its width | `[UInt(5)] public byte Unknown3` |
| **Pad** | A field like any other, since a pad claims the client ignores those bits | `[UInt(32)] public uint Unknown4` |

**The old code's comments go too.** A comment on a model or a member is a claim of meaning just as a name is, so a declaration stays bare until it's verified.

What stays:

- **Encodings:** `[Float32]`, `[PackedFloat]`, `[SInt(n)]`, the string kinds, arrays, unions and blobs. They change how our code reads the bits, not which bits travel, and each one is confirmed or corrected at R3.
- **The codec's value types:** `NetworkGuid`, `Vector2`, `Vector3` and `Quaternion`, which are shapes in the codec, not models.
- **The feature folders** under `Message/Model/`, which group and claim nothing. A message moves folder when it turns out to belong elsewhere.
- **`Game.Static`'s enums,** which serve the game side and the tables. The wire stops using them until a field's values are confirmed.

**The opcode list is exactly the client's:** 1,119 wire opcodes, the 181 the old list lacked among them under neutral names. Members the client doesn't register, `State` and `State2`, are gone with their declarations, and the 13 registrations at `0x10000` and up aren't wire ids and stay out.

### The full-layout check

Today's facts table holds each message's widths on the empty path: every count at zero, every union at its first arm. R1 needs the whole layout.

- **The facts table grows into a tree:** fields, arrays with their element layout, and unions with an arm for each selector value. It's still our own numbers, and still holds for both the 64-bit and the 32-bit client. Built at `bd2ec2c`: every side carries its tree except three client envelopes, which keep their widths and are checked on the empty path.
- **The generator's layout grows into the same tree,** emitted for every declared message. Built at `9f13a55`, in the notation on [Codec layout tree](Codec-layout-tree), and held to the empty path the facts check already proves.
- **The facts check compares trees,** field by field, element by element and arm by arm. A declared arm the client lacks, or a client arm the declaration lacks, is a disagreement, and every disagreement is pinned by opcode, side and path with its reason, as today. Built at `d3aa2dd`, with the rules on [Codec facts check](Codec-facts-check).
- **Every registration gets declared.** Each one with no declaration gets a neutral one generated from its tree, so the audit starts with every message declared and checked at R1. Built at `7072554`: 192 new declarations, all agreeing with the client, filed in the world model folders by opcode range.

What R1 can't see: fields of equal width swapped, a float against an integer, signed against unsigned, meaning, and whether the fields are drawn as the client draws them. Those are R3, and a message at `Fields`, or one whose layout is confirmed, may not split a value the client reads whole unless the split is settled.

### Feature areas

Messages are checked one feature area at a time (chat, guilds, housing and so on), because a feature's messages share code, tables and behaviour, and what's learned about one informs the rest. Milestone one's go first: pregame and realm, character select, world entry, entity commands and movement, chat, and the rest of the connection and unit messages, all checked before the server's next stage is built on them. The rest follow by size, largest first, and each system's messages are checked before that system's server work starts ([Roadmap](Roadmap#locked)).

**Areas come from the client.** A message belongs to the client feature it serves, and each message sits in the folder of that feature: 49 areas at `7c25b27`, with structs used across areas in `Shared/`. Neither the opcode numbers nor the old code's folders draw the lines: the client didn't allocate opcodes in feature blocks, and only 7 of the old code's 40 folders span a contiguous run of opcodes. When the areas were drawn, 597 of the 1,084 world messages were placed from the client. The other 487 were provisional until a reading confirms their area: most kept the area of the old code's folder as a hint, and the 127 with no hint went to `Unsettled`, where 126 wait now. An audit reading outranks the placement, as when `ZoneChange` moved to movement. The area names are ours, plain feature words, and a name groups messages without claiming anything about what they do.

Each area is reviewed on its own before its page of the protocol reference is generated again.

### The protocol reference

A tool in the repository, `Tools/NexusTomorrow.ProtocolReference`, loads the built `Network`, `Network.Auth` and `Network.World` assemblies, walks each one's generated `WireMessages` registry, reads the XML documentation the build writes, and generates this wiki's message pages:

- **[`Messages`](Messages):** an index of every message by opcode.
- **`Messages-<area>`:** one reference page per feature area, with a section per message giving its opcode, direction, rung and purpose, a table of its fields with width, encoding and meaning, union arms and array elements nested under their holders, and the conversation in prose where it's known.

A message below `Purpose` shows its opcode, direction and layout only, marked unverified, and an area with no message at `Purpose` says its name is only a grouping. The same tool writes two pages from the server's own registries, [Gateway opcode table](Gateway-opcode-table) and [Command layer commands](Command-layer-commands), and each opcode table row links to its message's section. The pages are generated, so they follow [Documentation standards](Documentation-standards#generated-reference) exactly and are never edited by hand. The tool is in at `58cb3ba`, and its pages are generated again at each commit that moves a declaration they show. A message page the tool no longer writes, such as an area that has emptied, becomes a one-sentence tombstone pointing at [Messages](Messages), never deleted, as [Documentation standards](Documentation-standards#index) asks of a retired page.

### The order of the work

1. **Delete the old code.** The proof against the old models paired declarations with them by name, so a rename would break it, and agreement with the old code is exactly what the audit stops trusting. Done at `c5b0774`.
2. **The neutral rename:** the names, then each file renamed for its type, then the enums the wire no longer uses. Every layout is bit for bit what it was. Done at `86b7f28`, and the `[Verified]` attribute and its test followed at `fadf745`.
3. **Bring `Network.World` and `Network.Auth` under the analysers.** The rename had already cleared every naming finding, and the rest were 388 members with no initializer and four public fields, so every declaration the audit touches from here lands under the analysers and nullable reference types. Every layout is bit for bit what it was. Done at `9c93c58`.
4. **R1 for everything:** the full-layout facts, the layout tree in the generator, and the tree check. The facts check's remaining pins fold into it. The tree notation and the generator's trees are in at `9f13a55`, the client's trees in the facts table at `bd2ec2c`, the tree check at `d3aa2dd`, and every registration declared at `7072554`. Done at `64dba89`, after a review of the whole step.
5. **R2 and R3 for every message, area by area,** milestone one's areas first, and R4 flow by flow. Under way: pregame (login, realm select and character select) has 27 of its 42 messages at `Fields`: thirteen are at `Purpose`, among them `CharacterList` (`0x0117`), `CharacterSelectFailed` (`0x0162`), `CharacterDeleteResult` (`0x00E6`), `Kicked` (`0x036A`) and `WorldLogout` (`0x0594`), which the server sends with every member it sets verified, `0x00E7` is unverified, and `0x03EF` is dormant: the client does nothing with it when it arrives. World entry, the tagged wrapper, movement with both dashes, the unit stat updates and logout have 21 more at `Fields`, and `UnitCreate` (`0x0262`), `PlayerState` (`0x025E`), `WorldSettings` (`0x00F1`), `WorldRemovalWarning` (`0x0689`), `ClientMovement` (`0x0637`), `UnitMovement` (`0x0638`), `FallingDamage` (`0x00FB`), `LogoutCountdown` (`0x0092`) and the connection's four reports (`0x023C`, `0x023E`, `0x023F` and `FrameTimeReport`, `0x0240`) at `Purpose`. Six areas followed: group has 32 messages at `Fields` and 11 at `Purpose`, with `UnitDeathStateChanged` (`0x088C`), which it moved to entity, at `Fields` too, housing 15 and 20, inventory 12 and 5, mail 10 and 2, quest 8 and 3, and guild 37 and 18. Milestone one's own areas then resumed with chat: chat has 18 messages at `Fields` and 9 at `Purpose`. Entity commands followed: past world entry's four, entity has 20 messages at `Fields` and 14 at `Purpose`. Then the rest by size, largest first: spell has 36 messages at `Fields` and 35 at `Purpose`, past world entry's path state, player path has 43 messages at `Fields` and 15 at `Purpose`, matchmaking has 37 messages at `Fields` and 11 at `Purpose`, friendship has 41 messages at `Fields` and 6 at `Purpose`, marketplace has 11 messages at `Fields` and 19 at `Purpose`, cinematic has 17 messages at `Fields` and 24 at `Purpose`, and account inventory has 29 messages at `Fields` and 3 at `Purpose`. Milestone one's side then came first again ([Roadmap](Roadmap#locked)): instance has 11 messages at `Fields` and 1 at `Purpose`, map has 12 messages at `Fields` and 4 at `Purpose`, with `StoryPanelHide` (`0x0759`), which it moved to story, at `Fields` too, costume has 9 messages at `Fields` and 3 at `Purpose`, pet has 10 messages at `Fields` and 2 at `Purpose`, info has 5 messages at `Fields` and 4 at `Purpose`, support has 4 messages at `Fields` and 4 at `Purpose`, hazard has 0 messages at `Fields` and 3 at `Purpose`, with `TutorialShow` (`0x0179`), which it moved to tutorial, at `Fields`, option has 7 messages at `Fields` and 0 at `Purpose`, and utility has 4 messages at `Fields` and 1 at `Purpose`. Milestone two's windows then began with the ability book: abilities has 4 messages at `Fields` and 0 at `Purpose`. What each tag value of `TaggedMessage` (`0x038C`) stands for isn't established yet. [Messages](Messages) shows every message's rung, and [Client protocol](Client-protocol) the conversation they make.
6. **Close:** a review of the whole audit, and the protocol reference generated from the result. The codec's third stage closed after its own review at `c6b56e9`, and step 3 didn't wait for the audit to close: the core skeleton is built on the messages already verified, as decision 2 below now reads.

## Decisions

### Locked

1. **Every inherited opcode and model is assumed wrong** until the client says otherwise.
2. **Every message is checked before anything uses it,** for its purpose and its fields. Milestone one's messages go first, the core skeleton is built on them as they're verified, and the remaining areas are checked alongside the build. This changed on 2026-10-16 from "every message before any more feature work", so the project can stop depending on the old server sooner; the gate in decision 3 is what keeps the core off anything unchecked.
3. **The verification level lives in each declaration,** and a test enforces it.
4. **Everything unverified gets a neutral name:** messages, nested structs and fields. Enum-typed fields become plain integers until their values are confirmed.
5. **The codec's third stage paused** for the audit, and closed after its review at `c6b56e9`.
6. **The results become a developer reference** on this wiki: [Messages](Messages).
7. **Sending needs only the members a message sets** (2026-10-18). A message at `Purpose` may be sent with every member the server sets verified and the rest at their defaults. The readings already prove the minimal forms well formed, such as the smallest `PlayerState` and the player's own `UnitCreate`, so world entry waits on the members it sends, not on every arm of `UnitCreate` reaching `Fields`.
8. **Handling needs only the members a handler reads** (2026-10-18). An opcode table row may be marked to read only verified members, and a client message on that row is handled at `Purpose` once every member its handler reads is verified. The first is the client's own movement, `ClientMovement` (`0x0637`), so the server keeps where a character stands before every field of the message is read. A message handled this way still goes on to `Fields` as soon as new readings allow it: the audit never stops at what the handler needs.

### Open

- Nothing in the design. The work is the open part, and the `Unverified` count shows how much is left at any point.

### Rejected

| Idea | What killed it |
|---|---|
| **Checking only the messages the core uses, when it first uses them,** with the mechanical layout check for the rest | Every message is still checked, not only the ones the core uses, and no feature is built on a message nobody has checked. Since 2026-10-16 milestone one's go first and the rest follow alongside the build |
| **Recording each message's verification level in a separate list, held by review** | The level lives in each declaration with a test, so the build holds it, and anyone reading the code can see what's trusted |
| **Keeping the old code's names as labels until a message is checked** | Neutral names instead, so nothing public asserts a meaning nobody has checked, and no check starts out anchored on the old code's guess |
| **Renaming only the messages, or only the messages and their fields** | Everything goes neutral, nested structs and enum-typed fields included, for the same reason |
| **Finishing the codec's third stage first, then auditing** | Once the proof against the old code was deleted, the rest of the third stage would have rested on the empty-path check alone |

## Verification status

| Claim | Basis |
|---|---|
| **1,132 registrations, the same in the 64-bit and the 32-bit client:** 366 client to server, 718 server to client, 35 both ways, 13 that aren't wire ids | Established from the client |
| **The full layout of 1,104 of the 1,119 declared messages** puts the same bits on every path as the client's, and every field the client reads as a float is declared as one. 18 disagreements are pinned, to be settled area by area | The tree check, in the CI run in the header badge |
| **No message at `Fields` or layout-confirmed splits a value the client reads whole, but the settled ones** | The split gate, in the CI run in the header badge: 483 messages at fields, 10 layout-confirmed, 3 splits settled |
| **The client's full layouts** hold for both the 64-bit and the 32-bit client on 1,145 of 1,154 sides | Established from the client. Of the 9 others, 6 are envelopes, 3 differ in two selector values far out of range, and `0x098B` also in one arm, left for its area |
| **Names, field meanings, integer or float, value sets** | Not checked yet. The old code's guesses are out of the code since the rename at `86b7f28`. R2 and R3 |
| **Every message is held to its rung** | `RegistryVerificationTests` in the CI run in the header badge: 1,119 declared, 483 read to fields, 70 dormant, 566 pinned as unverified |
| **The reference shows each message's full layout as declared** | The protocol reference's walk, in the CI run in the header badge: all 1,119 declared messages walked into page rows, none differing from its generated layout tree |
| **The purposes of the 726 named messages, and the field meanings of the 483 at `Fields`** | Two independent readings of the client agreeing on every stated fact, and a review of the area. Their order in the game's own flow is R4, in the next row |
| **The layouts of the 10 layout-confirmed messages** | The client seen taking each as declared on two separate occasions. The marker check, in the CI run in the header badge, holds each to the client facts |
| **The 71 dormant messages** | Established from the client. The marker check, in the CI run in the header badge, keeps each off the opcode table |
| **Order and preconditions** for milestone one's world entry and its other three flows | Established from the client. World entry and walking have been seen with the real client against our own server, as has logging out; seeing another player move and `/say` are seen once a server speaks them |
| **The old code's errors** listed under Why | Each found against the client; the opcode errors and swapped pairs are already corrected |

Each new test is shown to fail the way it should before it's trusted: a run with one rung lowered, one summary removed, and one arm dropped from a facts tree.

## Open questions

- Whether the full-layout facts reach every path, such as a union selector wider than 8 bits or an array gated by a flag. A path found later is added to them, and to the tree check.

## Where the code lives

| Piece | Path |
|---|---|
| The opcode list | `Source/NexusTomorrow.Network/Message/GameMessageOpcode.cs` |
| The declarations | `Source/NexusTomorrow.Network/Message/Model/`, `Source/NexusTomorrow.Network.Auth/`, `Source/NexusTomorrow.Network.World/` |
| The client facts table | `Source/NexusTomorrow.Network.Codec/Facts/wire-facts-16042.jsonl` |
| The facts check | `Tests/NexusTomorrow.Network.Codec.Tests/Facts/` |
| `[Verified]` and `Rung` | `Source/NexusTomorrow.Network/Message/VerifiedAttribute.cs` |
| The verification check, its pinned list and its rules | `Tests/NexusTomorrow.Network.Codec.Tests/Verification/` |
| The generator's layouts | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The protocol reference generator and its walk | `Tools/NexusTomorrow.ProtocolReference/`, `Tests/NexusTomorrow.ProtocolReference.Tests/` |
