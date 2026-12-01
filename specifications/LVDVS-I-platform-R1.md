# LVDVS I — M8 platform adapter R1 candidate
> Phase LVI · DRAFT / NOT CANON. Selects the optional Minor M8-derived CPU branch for the 1985 M05 exhibit. No actual ROM, emulator, audio, electrical bus, cycle timing or historical product. Existing [tile snapshot](LVDVS-console-study.md) remains authoritative.

## Map
16-bit visible byte addresses; M8 core excluding BANCA. RAM and cartridge executable; all other regions nonexecutable. Reset PC=8000, SP=0800, stack [0000,0800), registers/flags zero. RAM/display store initially zero, exactly 32768 cartridge bytes supplied externally, no BIOS or header. Cartridge read-only. Unmapped reads/writes/fetch fault; no mirroring. Graphics is distinct from CPU RAM, with 12288 physical octets mapped for data reads/writes.
| Hex range inclusive | Size | Role |
|---|---:|---|
|0000–07FF|2048|CPU RAM|
|0800–1FFF|6144|unmapped|
|2000–3FFF|8192|pattern store|
|4000–46FF|1792|tile map|
|4700–471F|32|BE RGB16 palette|
|4720–479F|128|sprite descriptors|
|47A0–4FFF|2144|scratch graphics store, ignored by renderer|
|5000|1|controller 1 read-only|
|5001|1|frame sequence low byte read-only|
|5002|1|controller 2 read-only|
|5003–7FFF|12285|unmapped|
|8000–FFFF|32768|cartridge ROM|
Controller bits 0 up,1 down,2 left,3 right,4 action A,5 action B; active high, bits 6–7 zero. Opposite direction bits allowed, game decides behavior. At reset controller bytes/frame sequence zero. No cartridge mapper or save RAM.
A host frame boundary is explicit, external to CPU instruction timing: between instructions, latch both supplied controller masks, increment frame sequence modulo 256, copy exactly first 10144 display octets, validate existing tile/sprite reserved flags (including disabled sprites) and render if valid. Invalid snapshot reports display error to host, not CPU trap; input/frame still advance, last valid display remains (initially none). No rendering side effects on CPU registers or RAM. Palette uses RGB565 (bits 15:11 red,10:5 green,4:0 blue) as optional adapter choice, preserve original BE RGB16 snapshot storage. Frame count is not time, no 50/60 Hz guarantee; polling can miss 256 boundaries. Host may deliver a boundary even after FIN; no simultaneous memory mutation. No VBlank interrupt, scanline, DMA, sound, controller electrical protocol, video output or CPU clock. Audio direction for a future adapter: square-wave channel with declared period and amplitude, separate clock; no register or timing assigned here.

## Paper input-to-sprite fixture
Initialize via host fixture before instruction run: pattern 2 all nibbles 2, palette entry 2 F800, sprite0 x=28,y=36,pattern=2,flags=1; other descriptors and map zero. This is not the reset state; an actual ROM must write its own assets. Controller1 latch RIGHT=08 via boundary. Cart at 8000:
    20 50 00       ; LEG 5000
    14 08          ; ANDI 08
    31 08          ; SIZ +8 -> 800F
    20 47 20       ; LEG sprite0.x
    11 01          ; ADDI 1
    21 47 20       ; PON sprite0.x
    00             ; FIN
If right pressed: x=29, y=36 unchanged, halt PC=800F. If not: x=28, branch to FIN; other bytes unchanged. After next boundary red sprite covers [29,37)x[36,44) in pressed case (unflipped opaque pattern); pixel (28,36) background index0, (29,36) index2. This is a manually evaluated one-shot routine, not a game loop or real controller timing. Cartridge bytes other than the shown 16 octets can be zero. A write to 8000 or 5000 faults before effects. No implementation or real ROM distributed.
See [M8](Nova-Minor-M8-R1.md), [console generations](../docs/games/console-generations.md), [preservation](LVDVS-preservation-study.md).
