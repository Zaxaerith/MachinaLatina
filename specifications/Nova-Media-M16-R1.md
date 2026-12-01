# Nova Media M16 — Linear address ISA candidate
> Phase LVI · DRAFT / NOT CANON. Independent 1984–1989 design; not a wider Minor decoder, N1 or Maior binary profile. No compiler, protection, devices or implementation.

## State
Eight 16-bit writable registers R0..R7, four 24-bit pointer registers P0..P3, byte PC 24-bit. P3 conventional link in this subset. Big-endian, 16 MiB architectural address ceiling. Installed RAM/ROM ranges supplied by trusted fixture, nonoverlap; ROM read-only; both executable. Reset uses declared aligned entry, clears all registers. No flags, stack, bank switching, interrupts or privilege in this subset. Integer operations modulo 65536. Addresses computed mathematically without wrap. Instruction 4-byte aligned, 4 octets big-endian. Full encoding/access/next-PC validation before effects; FIN PC unchanged, branches must target executable aligned full instruction span. Fault stops unchanged except diagnostic. All unused fields zero.

## Encoding
Ordinary format OP:8, D:4, A:4, I:16. D/A register indices must be in range for named register class. Signed I for displacement. Branch uses PC+4+4*signed(I). Special address load opcodes 40..43 encode P index in OP and full u24 immediate in remaining bits.
| OP hex | Mnemonic | Fields | Effect |
|---|---|---|---|
|00|FIN|none|halt|
|10|NVM|D,I|R[D]=u16 I|
|11|ADD|D,A|R[D]+=R[A] modulo 65536|
|12|SVB|D,A|R[D]-=R[A] modulo 65536|
|20|LEG8|D,A,I|R[D]=zero-extended byte at P[A]+s16 I|
|21|PON8|D,A,I|store low byte R[D]|
|22|LEG16|D,A,I|read aligned BE u16|
|23|PON16|D,A,I|store aligned BE u16|
|30|SALTA|I|relative branch|
|31|SI0|D,I|branch if R[D]=0|
|32|CALL|I|P3=PC+4, relative branch|
|33|RET|none|PC=P3|
|40..43|ADRA|u24|P[OP-40]=u24|
16 assigned opcodes including four ADRA variants; 240 reserved. Untaken SI0 ignores target. CALL/RET have no automatic stack; nested calls need a future pointer-save operation or explicit compiler convention, not provided. No conversion between pointers and data registers; this is a deliberately small subset.

## Paper fixture
Executable RAM 0..0x7FFFF (512 KiB, D2 example); no ROM/device in this fixture; entry 0. Instructions at 0,4,8,C,10,14,18 hex:
    40010000  ; ADRA P0, 0x010000
    10101234  ; NVM R1, 0x1234
    23100000  ; PON16 R1,[P0+0]
    22200000  ; LEG16 R2,[P0+0]
    10300001  ; NVM R3,1
    11230000  ; ADD R2,R3
    00000000  ; FIN
Expected RAM[010000..010001]=12 34, R2=1235 hex, PC=18 hex. A PON16 at P0+1 fails alignment with no write. Addresses beyond installed RAM fail even if within 24-bit ceiling. No actual execution.
D2 separate 192 KiB video memory and its controller are not part of this map. LVDVS II can license a Media-derived core with a different platform map, graphics/audio and clock contract. Neither cartridge nor game compatibility is implied.
See [M8](Nova-Minor-M8-R1.md), [family](Nova-family-evolution-study.md).
