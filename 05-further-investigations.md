# Further Investigations — single consolidated queue (13 October 2026)

This remains the **one** canonical open-investigation queue. Keep all evidence and illustrative figures in the seven existing Wiki pages and `wiki/images/`. `research/` and `visuals/` are temporary and can be removed after genuine migration; no extra logs or append pages.

## Graphics — native bitmap identification achieved, source compression is next

**Resolved in P12:** the actual animation interpreter RAM `$0B3F0` / Disk `$8B358`; frame index destination `$12(A5)` and command distinction; original image drawing routine RAM `$0BF94` / Disk `$8BEF4`; native directory RAM `$039AA6` of 289 valid 16-byte descriptors; RAM image pool `$022AA6`; 4-byte per-image width-in-words/height header and five plane-major bitmap bands (mask + four colour planes); signed X/Y hotspots; original 16-index preview palette. Reproduced 289 authentic loaded-stock sprite PNGs with verified dimensions, masks, visible Tiki, multiple enemy families, `$1F` fruit/items and `$20` bonus letters. Three renderer/animation code windows byte-match the original disk, every image header checked. See [Original Game Code](04-game-code-and-runtime.md) and [Object families](03-game-objects-and-entities.md), including embedded images.

**Blocking for *disk-only* sprite import or sprite editing:** follow the loader/decompressor that generates RAM `$022AA6` and `$039AA6`, identify exact packed `Disk.1` source envelope(s), encoding, source sizes and destination allocations. Document the original writer/relocator and safe output size; cannot call the graphics writable until the owner tests it in Amiga/WHDLoad. Earlier P04/P10 128-byte striped image probes are obsolete and should never be displayed as authentic art.

**Still to validate in gameplay:** full sequence-command table, native frame selection per object instance; `$1F` parameter→item, `$20` parameter→letter plus actual award/effect; generator `$03` script→spawned actor/animation; palette changes or shared index variants; blitter source and signed hotspots vs the user's real on-screen captures. After rechecking v0.3, the owner thinks present entity markers already look correct. **No assumed ±16 px correction** to either coordinate is justified; previous X/Y controls remain diagnostic and do not mutate `Disk.1`.

**Accepted editor P12 subset:** compact right-side original sprite browser, original 289 RGBA images, native frame dimensions and index/pointers; optional **off-by-default representative family art** over map placements. Markers/warps remain read-only. Full exact pose and source-encoded editor controls stay locked. Need owner browser validation of viewer layout, gallery images, correct visual placement, navigation and performance; user screenshot of any inaccurate instance can distinguish anchor/pose issues.

## Other open work

| Priority | Issue | Next proof |
|---|---|---|
| P1 | Graphics loader source disk mapping and decompression | Trace original 68000 loader/copy/packer to loaded RAM `$022AA6` / `$039AA6`, locate exact source in `Disk.1`. |
| P1 | Full image sequence commands / actor identities | Trace `$0B3F0` high-bit table; dynamic pose and per-placement parameter-to-image choice; Tiki animation update. |
| P1 | `$1F` placed fruit/other items | Correlate each of 29 records and flags with images `$B0..$BD`; effects at native handler `$0767A`. |
| P1 | `$20` bonus letters | Six parameter variants 0–5 versus six `$CA..$CF` frames; exact pickup effects, 1000-value call at `$075D8` and `$05452`. |
| P1 | 298 generator `$03` placements, 19 variants | Full `$FC` script arguments and child actor identifiers; 32 generator records and separate five-child slots. |
| P1 | Ordinary and non-table warps | Find remembered arrival in 1-3, paths excluded from 20×8 ordinary table. |
| P1 | Rescue to 4-4b | Trace trapped kiwi callback via mode flag `$26(A6)` set at `$04632`; special arrival. |
| P2 | Editable actors, sprites, graphics and transition repacking | Source-safe encoder/relocation, pointer and capacity audits; Amiga test. |
| P2 | Tile classification and level trailer | Native consumer; confirmed runtime effect for map-specific nibbles and `$580` trailers. |

## Locked baseline — do not re-investigate without counterevidence

- Original Disk.1: 901,120 bytes; SHA256 `fec7ce66934497b65745aa658599bdc697cf0ea0111d77d211fce3f48e27b416`. Original `Stage 1_1.uss` savestate SHA256 `4656b4af4322ce946cd8cf0decf843ffb5a8cf7e80fbf153df5c0a2fe317cadb`.
- 21 stock map records; 64×64 tiles stored bottom-up, declared heights 14/32/48/64; correct 3-4 `$46280`, 5-3 `$79080`; 16 verified original scenery banks.
- 599 4-byte placement entries; 298 type `$03`, 29 `$1F`, 30 `$20`; packed Disk `$8CFE4..$8D992`. Actor factory 46 descriptors RAM `$058D2`.
- Transition table 20×8 at RAM `$04B02`, 12 configured; compressed Disk `$84B14..$84B7F`, no in-place expansion; 4-4b is separate area.
- 289 loaded original graphic records indexed 0..288 (frame `$120`), directory `$039AA6`, data `$022AA6`; **source loading back to compressed disk not established**.
- **Only map-only unmodified-byte-preserving Disk.1 export is approved.** All other original data stays immutable.
