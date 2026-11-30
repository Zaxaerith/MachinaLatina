# ARCADIA / LVDVS — Five generations of game hardware
> Phase L · DRAFT. Representative dates chosen within existing generational windows. Only I's illustrative hardware fixture inherits museum M05; later numerical configurations below are optional design examples, not standard minima or actual products. No clocks, performance, media standard, ISA or compatibility claims.

| Family | Existing window | Representative year | Illustrative configuration | Media direction |
|---|---|---:|---|---|
| I | 1983–1986 | 1985 | 2 KiB CPU RAM; separate 12 KiB graphics store; 256×224 INDEX4 logical snapshot; 32 KiB cartridge | cartridge |
| II | 1989–1993 | 1991 | proposed 128 KiB CPU RAM; 64 KiB separate graphics RAM; 320×224 indexed target | cartridge |
| III | 1995–2001 | 1997 | proposed 4 MiB host RAM; 2 MiB graphics RAM; 320×240 RGB16 plus depth | optical media |
| IV | 2006–2015 | 2006 | proposed 512 MiB total shared RAM; 1280×720 target | optical/digital |
| V | 2016–2026 | 2016 | proposed 8 GiB shared RAM; 1920×1080 target, later revisions may aim higher | solid-state/digital/physical options |

II–V memory figures are invented point configurations, subject to bus, cost and graphics constraints. Shared RAM is not wholly available to GPU or game. Media capacity and bandwidth are not asserted. III: a 320×240 RGB16 color buffer uses 153600 octets; two colors plus u16 depth use 460800 octets (450 KiB), before textures, geometry, command memory and alignment. No claim of frame rate. II's scrolling, extra palettes and sprite limits need new specifications. IV/V require separately defined formats, GPU ISA, DMA, synchronization and input/audio. A later engine backend may be portable at source level; binary compatibility requires matching ISA, ABI, loader, devices and firmware.

## Worked LVDVS I display
Existing snapshot: 8192 pattern + 1792 map + 32 palette + 128 sprite = 10144 octets. In 12 KiB illustrative graphics store, 2144 octets remain before hardware metadata/other uses. A raw 256×224 4-bit screen requires 28672 octets; tile reuse is essential.
Choose pattern 0 with all zero indices; pattern 1 with every row 11 11 11 11 hex (all palette index 1). Background map entries all 00 00; at row 4, column 3 write 01 00. Then [24,32)×[32,40) is index 1, otherwise index 0. Enable sprite slot 0 with x=28,y=36, pattern 2 and flags=01; pattern 2 has all indices 2. Sprite overwrites overlapping pixels, so point (28,36) is index 2; (24,32) remains index 1. Palette values can be chosen independently, e.g. 0000, 07E0, F800. All other sprites disabled. No scrolling, transparency on background, or hardware timing claimed. This manual vector uses existing LVDVS I rules without altering them.

## Controls and packaging
Candidate Latin labels INCEPTVM, CONTINVA, SERVA, OPTIONES inherit the existing study. A proposed physical controller has four directions and two action buttons for I, more inputs in later generations. Neither the electrical bus, controller packet nor frame timing is specified. Handheld variants may choose smaller panels and distinct power/graphics profiles. Use stable input action IDs separately from physical bindings and localization.
