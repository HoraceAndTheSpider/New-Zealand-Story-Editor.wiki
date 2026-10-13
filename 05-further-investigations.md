# Further Investigations — single consolidated queue (P11 handover, 13 October 2026)

**Source of truth:** This is the **only** investigations queue. See Wiki [Objects and Entities](03-game-objects-and-entities.md), [Game Code and Runtime](04-game-code-and-runtime.md), [App Architecture](06-app-architecture.md), and [App Editing and Export](07-app-editing-and-export.md). Research scripts and temporary PNG sheets may help reproduce findings, but no permanent claim may depend solely on files outside `wiki/`.

## Unfinished P11 acceptance gate — authentic moving-graphics extraction (BLOCKING)

**The next pass MUST resolve enough original moving graphics to make the game objects recognisable and support read-only editor overlays. Do not defer this again in favour of more unrelated entity research or speculative bitmap grids.** Prior P04/P10 RAM graphics probes were explicitly rejected as incorrectly interleaved/paletted and must not be presented as verified sprites.

Trace the original sequence/animation words into the **actual image/frame resolver** (do not confuse with P11 movement decoder `$8AB04/$8AB32`), then the **actual bitmap/mask source, dimensions, planar stride/interleave, palette selection, and blitter/renderer call**. Work backwards to Disk.1 source blocks/decompression, using the original `Stage 1_1.uss` save state as corroboration (not standalone source). Proven actor-sequence anchors: type `$04` RAM `$080D8` / Disk `$8804E`; `$05` `$08DD8` / `$88D50`; `$06` `$0832A` / `$882A2`; `$1F` `$07558` / `$874CE`; `$20` `$075A6` / `$87518`. Type `$20` starts with raw words `$CA–$CF`; type `$1F` begins `$B0` in observed sequences. These are **raw control/animation words, not proven frame indices or decoded artwork**.

**Acceptance:** supply *legible*, native-colour PNG atlases with index/address/size/mask and a traced code/data path, including at least one positively recognisable **Tiki/player frame**, **enemy frame linked to an actor/generator**, and **placed pickup frame**. If a class truly resists identification, document the exact blocker and concrete trace attempts, and still deliver the confirmed assets and read-only editor improvements achieved. Include original-data checks and a visual comparison suitable for mobile review. The overall sprite extraction goal stays mandatory until verified.

## Mandatory coupled implementation — research in the browser editor

1. Import the confirmed entity manifests as **read-only overlays**: native starts/objectives, generator `$03` positions/variants, direct actors, pickup candidates `$1F/$20`, and P09 ordinary transitions. Maintain separate toggle groups and clear unknown-identity placeholders.
2. Replace generic placement glyphs with **authentic decoded frames** where proven. No false artwork associations. If the graphic is not yet proved, use a labelled marker, not the wrong picture.
3. **Resolve one-tile-low marker display**. The user reports all earlier marker overlays around one 16 px tile too far down, especially collectibles. Check map (bottom-up byte rows), entity source (top-down position units), native actor graphical anchor (feet/baseline or sprite top), and canvas transforms separately. Before/after PNGs for 1-1, 1-2, 2-2 and 3-4; do not alter any stored coordinates just to make a preview look correct.
4. Follow existing 3-column Indy Heat UI: top load/export, left level/navigation/visibility, centre primary canvas, right entity/tiles/tools. No explanatory paragraphs in UI: concise tooltips. Unknown editors remain visibly disabled. Leave safe map-only byte-preserving Disk export intact.
5. Update complete Wiki subject pages, `05` queue, and curated `wiki/images/` evidence in the same ZIP. No fragments/append/merge documents.

## Completed in the read-only P11 viewer subset (not the sprite milestone)

- New **movement/control** stream consumer traced at Disk `$8AB04/$8AB32` (see [Code and Runtime](04-game-code-and-runtime.md)). `+$30(A5)` is a countdown and `+$32/+34` are added to native X/Y fields, so this is **not** the missing image-index-to-bitmap resolver. Previous tentative P11 frame-ID classification has been corrected.
- Source-derived record/warp views implemented in `app/nzs-entities.js`, with 599 records and native `$95` RLE unpacking of 12 configured transitions. Tests pass on the exact attached Disk.1 hash. No actor graphics have been labelled as identified and no source bytes are written.
- Authentic **scenery** PNGs compare stored marker centres against `−16px` projected markers in 1-1, 1-2, 2-2 and 3-4, with a close-up of placed `$20` in 1-2. These are not sprite proof. See [Objects and Entities](03-game-objects-and-entities.md).

**Immediate remaining work:** identify the **separate actual image-ID consumer and frame directory**, then decoded moving image formats, masks, palette and hotspot; work back from the renderer/blitter to exact Disk offsets. Distinguish hardware sprites from BOBs. Then test rendered Tiki, generated enemy and a placed pickup against actual gameplay captures, and set permanent Y projection using the native anchor. `Stage 1_1.uss` live-state RAM would be useful for correlating loaded blitter source pointers; it is not present in the current sandbox and should be reattached if accessible. Do not treat that as a reason to accept another speculative art probe.

## Other unresolved work — only after the graphics milestone is supported

| Priority | Question | Required proof / implementation gate |
|---|---|---|
| P1 | Actor type `$20` six variants (`$00–$05`), 30 directly placed bonus/pickup candidates. | Native contact path at RAM `$075D8` → `$066EC` → immediate 1,000 → `$05452`; link visual frame and exact effect/parameters, confirm in runtime. |
| P1 | Actor type `$1F` (29 directly placed), including patterned groups in 2-2. | Handler RAM `$0767A`, sequence `$07558`, item/sprite appearance, `$38(A5)` counter and `$40` parameter semantics. |
| P1 | Generator `$03` 19 descriptor variants, 298 placements, activation and full child spawn cycles. | Decode `$FC` actor tokens and following arguments in interpreter `$060B4`, correlate to original graphics and runtime actor slots. |
| P1 | Other warp/arrival routes not in ordinary P09 20-entry table, notably remembered arrival to 1-3. | Original stage-coordinate writer/callback and/or live-game proof, explicit source, target and activation conditions. No guessed hidden markers. |
| P1 | 4-4 rescued-kiwi outcome to alternate 4-4b instead of boss. | Trace objective callback into special mode RAM `$04632`, actual arrival and state change. |
| P2 | Relocation/expansion of packed records or compressed transition table. | Trace loader/patch points, safe free memory, addresses and encoding, enforce generator/actor limits, independent Amiga/WHDLoad acceptance. |
| P2 | Tile classification nibble semantics, mysterious level-trailer bytes and dynamic pickup creation. | Code consumers and discriminatory runtime tests. |

## Settled: do not restart

- 21 levels; 64×64 stored maps and per-level declared heights; corrected map 3-4 at `$46280`, 5-3 at `$79080`; native 16 compressed tile banks and tile palette extraction.
- 599 four-byte placements across 21 maps; 298 type `$03` generators; native 19 descriptor slots (stock variants 0–17). Packed list region Disk `$8CFE4–$8D992`.
- Generator system: 32 records and separate five-slot 58-byte allocator. Not a universal creature limit.
- 46 stock-used actor-type descriptors of 12 bytes at RAM `$058D2`; animation and handler addresses as documented.
- Ordinary transition table: 20 × 8-byte RAM `$04B02`, 12 populated, source Disk `$84B14–$84B7F` uses 108-byte `$95` RLE; zero rows only imply no entry in **this mechanism**. 4-4b uses separate special mode.
- All source positions, guessed header coordinates and arrival points are distinct data provenance; **no full inventory of invisible/alternative warp arrivals has been proved**.

## Source integrity and provenance

`Disk.1` is 901,120 bytes, SHA-256 `fec7ce66934497b65745aa658599bdc697cf0ea0111d77d211fce3f48e27b416`; saved state `Stage 1_1.uss` SHA-256 `4656b4af4322ce946cd8cf0decf843ffb5a8cf7e80fbf153df5c0a2fe317cadb`. Native binary assertions require disk offset or load-time mapping, 68000 evidence, endian/stride and confidence. **Do not treat appearance in a speculative graphics atlas as validation.**
