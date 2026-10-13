# P09 — Transition authoring constraints and future editor integration

## Original moving-art browser — implemented read-only (13 October 2026)

P12 adds the authentic loaded-stock game art as a **gallery**, preserving P03 map editing and the P11 placement viewer. `app/nzs-sprite-data.js` contains **all 289 original image metadata records**, `app/assets/sprites/000.png` through `120.png` contain full RGBA masks and original indexed colours, and `app/nzs-sprites.js` populates a compact right-hand browser for Tiki, direct actors `$04/$05/$06`, pickup families `$1F/$20`, or all frames. Click a thumbnail to inspect its original image index, width/height, hotspot and exact loaded **RAM** pointers. These are genuine source-matched **runtime sprites**, not external placeholder art. The full deterministic source is `tests/extract_native_sprites_p12.py`, requiring both original supplied binaries.

Left-hand **Native art previews** is independent of existing entity marker switches and **off by default**. When enabled after loading `Disk.1`, it renders representative sprites for `$04/$05/$06/$1F/$20` only; it is **not** a per-record game-validated pose/variant renderer. Unclassified `$03` generators remain semantic markers. No image, entity, animation sequence, tile-bank encoding, or disk byte is changed by this layer. The previous P11.1 world-fold navigator remains active, including five owner-specified world titles.

**Output safety:** unmodified Disk.1 export still compares byte-for-byte; edited export still writes only known map slices; no sprite writer or graphic repacker. The **remaining source blocker** is original compressed Disk graphic source → loaded RAM `$022AA6` / `$039AA6`; it prevents faithful `Disk.1` graphic replacement or a different-edition Disk art import. The gallery explicitly represents the verified stock snapshot, not graphics automatically sourced from whatever disk is opened. Next prove source loader and handle writer/relocator only after native Amiga tests. The owner now considers v0.3 entity placement visually correct; no speculative permanent X/Y correction is introduced.

Tests: `node tests/test-sprites-p12.js` verifies 289 metadata/PNGs/family anchors; `node tests/test-entities-p11.js Disk.1` verifies the stock 599 actors, 12 ordinary warps, source immutability; and `node tests/test-world-navigation-p11.js` verifies five labels/21 levels. The sprite extractor independently checks both original SHA-256 hashes, three 32-byte Disk-to-RAM code matches, every bitmap header and planar bounds before rendering.


**Read-only analysis can now be implemented precisely; mutation remains disabled.** The P09 native stage-warp table has **20 × 8-byte logical records**, with **12 configured rows**. Disk storage is only **108 RLE-packed bytes**, directly adjoining original game executable. The game loads one row into a **10-byte active record** containing the extra gate/status byte; that extra state is runtime-only, *not* an editable row property. 4-4b requires its independent special-mode flag, object list and collision table, and is absent from the ordinary 20-row indexing.

### Safe presentation (future)

Use the existing three-column Indy Heat-style UI. In map navigation, provide independent read-only toggles for **Warp out (amber)**, **Warp in (cyan, approximate pixel-origin until tested)**, normal entry `$00`, objective `$01/$02`, header fields, `$03` generators and direct actors. **Never** combine all entry/exit-like controls into yellow points or label an empty table row “no warps” without the qualifier *in this specific transition table*. An editor popup/tooltip for each native transition should show source/destination stage, source tile coords, raw destination X/Y and the original row ID; the main screen should not contain developer explanation text.

### Risks and required gates for editing

| Operation | P09 status | Native constraint |
|---|---|---|
| Display 12 confirmed table transitions | Research-supported | Use decoded 160 bytes and nonzero record tests |
| Display eight empty rows | Research-supported | Must show as unconfigured, not absent from entire game |
| Change source tile coordinate in an existing row | **Do not export yet** | Verify trigger and coordinate convention on Amiga; preserve compressed source bytes |
| Change destination stage / raw X,Y in same row | **Do not export yet** | Validate new arrival, player-safe position, adjacent callbacks and source re-encoding |
| Enable an empty row as a new warp | **Unsafe today** | RLE packed data would grow into RAM-loader executable; require relocation/expansion strategy |
| Add two or more warps to one stage | **Unsupported by this table** | Additional generator or custom table/routine required; cannot just append to 20 × 8 rows |
| Change 4-4b transition after kiwi rescue | **Unsafe today** | Must trace rescue callback -> special loader and native arrival, not the ordinary 4-4 record |
| Change goal/start based on assumed warp | **Not supported** | Separate native records and callbacks; no interchangeability |

### Options for future increased capacity

**Option A — same-length repack:** for records already populated, preserve 108 compressed bytes exactly; change non-escape literal fields only when every affected source byte is known, no `$95` collision occurs, and original compressed size is unchanged. This is *potentially* suitable for a minimal native test but not a broadly safe final authoring method.

**Option B — relocate packed source inside Disk.1:** requires all loader references and resource boundaries, a matching native RLE writer, enough original disk free space, relocation/fix-up of code and pointers, and exact WHDLoad sector-loading preservation. Merely extending the table at `$84B14` corrupts executable.

**Option C — runtime sidecar:** WHDLoad loader loads a new table to stable RAM and redirects both stage-row selection and active-record setup; requires verified memory allocation, all relevant code references and special 4-4b handling. A larger/custom table would also need modified stage-row addressing, and possibly per-stage multiple transitions. This is the favoured **future architecture to test**, not a working feature.

**Proof of safe export:** unchanged disk byte identity; altered source produces exactly expected decoded table; real runtime test of 1-1 -> 1-4 and one same-level transition; no corrupted graphics/menu/boss events; special 4-4 rescued-kiwi path still functions; map and entity data otherwise untouched.


---

# P08 — Forward-compatible editing contract (research only, 13 October 2026)

P08 did **not** change the HTML5 application. The following should inform its future implementation:

**Modes and layout:** maintain the Indy Heat arrangement: top file bar, left stage/map/overlay navigation, centre large canvas, right compact tile and future object-edit tools. Technical provenance and limitations belong in tooltips/Wiki rather than visible paragraphs. Each distinct overlay has its own toggle: normal `$00` first record, `$01/$02` goal, header `+$0E/+10` raw field, type `$03` generator, direct actor types `$04..$2D`, and—**only after actual native source discovery**—real warp entrances and arrivals. Do not reuse one yellow-marker layer to describe all these different sources.

| Authoring operation | P08-approved action | Required gate before writing |
|---|---|---|
| Read native actor records and show raw type/parameter at x,y | Yes, read-only overlay can be implemented | Preserve source disk offset and original record order. |
| Move/change a 4-byte actor record in place | **Not yet allowed** | User runtime acceptance for each type/parameter, including start/goal and generator. |
| Add/delete an actor or generator | **Not yet allowed** | Repack+relocation proof, complete reference patching, capacity guard and native test. |
| Change generator scripts | **Not yet allowed** | Full actor script parameter and descriptor source encoding; 32 + 5 distinct slot limits. |
| Edit 4-4b actors or warps | **Not yet allowed** | Special flag/callback source understanding, hardcoded `$DA3A` updates and proof of player transition. |
| Graphics palette/tile native edit | **Not yet allowed** | Verified repacker (unchanged bank bytes match) and proven size/loader bounds. |
| Fixed 64×64 map tile cells | Existing P03 map-only workflow | Continue outputting exact-size Disk.1 and preserving everything else. |

**Practical extension strategy (proposal, not implemented):** prefer a **runtime sidecar/custom arena** over expanding the original packed object block in place. A WHDLoad loader or other verified startup hook could allocate a new stable RAM area, install extended per-level placement lists there, update the 20 normal stage catalogue pointers, and separately redirect the two hardcoded `$DA3A` 4-4b uses. If native tile classifications move, update the special `$CFC2` consumer too. This approach needs a real memory map, a callback-stable allocation lifetime, an exact relocation/fix-up process, and original-game WHDLoad tests; it does *not* yet have acceptance evidence. Alternative full-disk repacking would need to rewrite the original encoded source stream and sector/load metadata, a larger and less local change. The intended user workflow can keep the normal editable `.Disk.1` as the baseline and optionally supply sidecar resource files once the slave's loader is proven.

**What a future editor should guard:** preserve original record ordering and first `$00` entry; raw type byte maximum only within native verified cases; `$03` variant indices `$00..$11` in stock, no generic type/script writer; 32 door slots and distinct five-child slot allocation must be displayed as separate capacity diagnostics; preserve 4-4b's special linkage. Do not enable add/delete simply because a new list fits in an HTML array.

**Safety principle:** byte-preserving editing, no forced relocation unless every consumer is traced; checksum and allocator behavior must be tested on owner's actual WHDLoad environment. Exporting a syntactically valid Disk.1 is not proof of working runtime game data. Use source-backed original actor graphics rather than distorted bitplane-guess sheets for the eventual sprite editor.

See `visuals_P08/06_edit_capacity_and_relocation.png` and the source-specific proof in the Disk/Entities/Code Wiki pages.

---

# P07 original-record editing gate (13 October 2026)

Type `$03` native door/generator lists and their script descriptors are **read-only research inputs** in this pass. No edit/export has been added to the P03 browser app. The game allocates at most 32 door slots per stage, and the descriptor stream contains source-to-RAM fix-ups not yet reconstructed for writing. Preserve the existing P03 map-only, byte-preserving Disk.1 export contract. Entity displays must not overlay invented warp markers or mark zero header coordinate pairs as locations. Future UI uses top load/export, left navigation/overlays, central edit canvas, right palette/properties, tooltips rather than explanatory panels.

---

# P05 — documented future entity-overlay integration (not implemented)

Research-only pass. **The live HTML5 application has not changed from P03.** Future app modes should follow the established three-column Indy Heat-inspired layout: top bar for disk loading, import/export and history; left for level navigation and visibility, centre for the tile-accurate map, right for tools/tiles/objects. Interface text must be minimal, with concise tooltips instead of explanatory panels. New source-derived actor overlays should be **read-only until the 68000 handler, type ID and list-size/export constraints are proven**. Do not silently label arbitrary `$03` records as enemies, and do not change unrelated map bytes during export.

The research manifest `research/entity_manifest_disk.json` now provides true 21-map object overlays: `$00` = candidate normal start (once/map), `$01` = candidate ordinary exit (16 maps), `$02` = candidate boss objective (5 maps), `$03` and other IDs = unknown; header `+$0E/+10` must remain an independently toggled annotation. Always retain a clear way to distinguish confidence tiers in visuals.

---

# App Editing and Export

**P02 — 12 October 2026.** Three-column editor with Disk.1-native graphics previews/decoder.

- **Load:** 901,120-byte disk with `DOS` signature, 21 raw map slices, 16 native graphics banks decoded from on-disk RLE into 16×16 four-bitplane tiles. See [Maps and Tiles](02-maps-and-tiles.md). Any unexpected graphics header/length rejects the load without partial state mutation.
- **Preview without load:** cached maps and prebuilt tile atlases generated from the same verified supplied Disk.1; no dependence on the old `Tiles PNG.zip` files.
- **Edit:** map tile IDs 0..255; 64×64 cell map, y=0 in storage at bottom. Unknown/out-of-bank references display diagnostic hatches but retain the original byte. Undo/Redo is per level.
- **Export map:** exactly 4,096 bytes in original bottom-up byte order.
- **Export Disk.1:** exact copy of imported image with changed map slices replaced; **no other bytes modified**. If the user changes nothing, output is byte-identical.
- **Map offsets:** `3_4` is `$46280` (not the wrong P01 `$4BA80`); `5_3` remains `$79080`, but now displays bank 14 from native disk RLE rather than misnumbered reference art.
- **Export graphics:** deliberately **not available**. Native compressed tile bank editing/repacking remains pending 68000 compatibility verification. Sprite, enemy, player start, exits, warp and collision editing are not yet supported.

Developer tests: `node tests/test-core.js /path/to/Disk.1` verifies 21 maps, 16 graphics bank decompressions and exact native tile-pixel hashes, plus unchanged/single-cell Disk.1 export invariants. Live WHDLoad acceptance is still required for edited games. UI favours short labels/tooltips and does not place binary offsets or debug text in the ordinary control panels.

## P03 controls and write restrictions

**Level bounds** (checked by default): dim rows outside each header's declared map height (without deleting or locking the underlying 64×64 map). **Header point** (off by default): show a yellow read-only question marker at the unclassified header coordinates. Both switches are display-only; neither creates/edits monsters, player positions or warp links. Palette swatches are decoded from bank metadata. Header words, sprites, inter-map records and compressed graphic resources are never written to `Disk.1`.

---

# P10 — Pickup and sprite authoring write barriers (13 October 2026)

**Do not enable writes for the new candidate pickup classes `$1F/$20` just because they have been located.** The fourth byte of `$20` is stock-limited to `$00–$05`, and its native handler manipulates bits of global gameplay state; arbitrary parameter changes may break collection logic. Type `$1F` uses at least seven parameter values, including `$40`-flagged variants. Both reference native animation/control word streams rather than proven raw bitmap pointers. Sprite bitmap dimensions, mask/planes and source bank placement must be derived from the game renderer before importing editable art. 

Potential future safe milestones: (1) source-backed **read-only** placed-object and generator palette, (2) same-count, same-size *coordinate changes only*, independently validated in native gameplay, (3) encoded variable-size list relocation with all stage and special 4-4b references adjusted, (4) independently verified animation- and bitmap-resource repack, (5) load-time sidecar support if WHDLoad memory/lifetime contracts allow it. The 32-generator and five generated-child-slot constraints remain as previously documented; type `$20` and `$1F` are not guaranteed to use those same pools.

## Read-only P11 browser — production write boundary

The updated `app/index.html` includes the new `nzs-entities.js` **view-only** object overlay and right-hand inspector. The original `app.js`, `nzs-core.js`, `nzs-graphics.js`, `nzs-level-headers.js`, maps and tile assets are unchanged: the existing 901,120-byte map-only export remains the only permitted Disk.1 writer. The entity decoder reads original placement records from documented `START[i]+2+j*4` and loads native ordinary warps by decompressing exactly 108 physical bytes `[0x84B14,0x84B80)` to 160 logical bytes; it never writes them back. An editor may show source and `−16 px` candidate Y positions side-by-side, but the stock coordinates stay immutable. All image/state controls for unproved actors, generators, warps, sprites and palettes remain disabled.

To install: copy `app/index.html` and `app/nzs-entities.js` from the ZIP into the **existing** P03 `app/`. Do not delete other P03 files. Keep both pages complete. Test via `node tests/test-entities-p11.js /path/to/Disk.1`; this uses only Node's standard library. Open the disk through the usual toolbar after loading the page to populate read-only actor data. Choose **Inspect entities** to suspend painting while clicking overlays; choose it again to return to painting. The viewer is not a binary editor for actor scripts.

**Unproved items:** native frame index to pixel-data lookup, genuine sprite sizes/palettes/masks/hotspots, object `+$1F/$20` identity and exact contact effects. The coordinates compared in `wiki/images/p11_native_backdrop_anchor_*.png` are visual experiments only, not native code confirmation. Do not promote the `−16px` setting to a permanent correction without an Amiga rendering trace.
### P11.1 read-only coordinate inspection and compact World navigation

The new drop-in module `app/nzs-world-navigation.js` groups P03's existing `#levels` rows into native HTML `<details>`/`<summary>` elements. Only one World is normally expanded; summaries are keyboard operable and show the number of maps (including special 4-4b). The five labels are **World 1 - Auckland**, **World 2 - Rotorua**, **World 3 - Waitomo Caves**, **World 4 - Strait Cook**, **World 5 - Mt. Cook**. Names are UI metadata, **not a change to any stage number or disk address**. It keeps the three-column toolbar/left/navigation/canvas/right inspector arrangement and avoids any modification of the production P03 `app.js`.

Read-only `app/nzs-entities.js` now anchors direct actors and type `$03` generator placement points to the native source-code conversion `Xtile×16+4, Ytile×16`, with stage-height adjustment for the full 64×64 canvas. Separate dropdowns for X and Y each offer `−16`, `0`, `+16` pixels, default **zero**. The **Show source anchor** checkbox draws an independent white cross at the exact decoded point while preview adjustment shows a separate colour marker. Offsets affect **only display projections of native actor placements**, never the underlying four-byte `{type,x,y,parameter}` fields, the MAP writer, objective stage indexing, compressed warp data or sprite source blocks. Original bitmap hotspot alignment is not yet proven: do not treat one of the nine candidate marker positions as a confirmed gameplay sprite location.

Regression: Node module checks include all five canonical World labels and 21 level mappings, immutable 599-record/12-transition source parsing and ±16px X/Y projection; Python independently checks exact 14-byte native-coordinate instructions at both loader addresses in the original disk and hash-verified `Stage 1_1.uss`. No native writes beyond P03's map-only export are introduced. Browser UI is intended for additional owner visual acceptance; passing the decoder and metadata tests is not proof of actual rendered BOB sprite alignment.

## Canonical illustrated evidence (P11 handover curation)

![native actor capacities and relocation risks](images/p08_06_edit_capacity_and_relocation.png)
