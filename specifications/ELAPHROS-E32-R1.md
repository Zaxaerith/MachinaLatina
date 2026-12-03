# ELAPHROS E32 — Independent integer architecture R1
> Phase LX · DRAFT / NOT CANON · 2026-12-03. Fictional 1992 candidate; not an implemented processor, historical release, Nova derivative, measured low-power design or full ISA.

## State
32 unsigned 32-bit registers R0..R31; R0 reads zero and discards writes (all access/encoding faults still apply). PC unsigned 32-bit byte address. No flags. Memory byte-addressed, little-endian for instructions and multi-byte data. Trusted fixture supplies disjoint aligned RAM/ROM regions, RAM initialized zero, ROM read-only, both executable, no MMIO. Reset clears registers and selects aligned installed entry. Integer arithmetic wraps modulo 2^32; addresses and next PC calculated mathematically, reject overflow, no masking. Instructions exactly four bytes, aligned 4. Whole encoding, required access spans and next-PC representability validated before effects (HALT exempt from next PC); taken targets must have a complete executable instruction span. Untaken branches ignore target. Sequential next fetch mapping checked when fetched. Fault stops with diagnostic, no partial writes, PC/registers unchanged except fault state. No interrupts, privilege, MMU, atomics, floating point, compression, cycle timing or caches.

## Encoding
Instruction word OP bits31:26, D25:21, A20:16, I15:0. RRR uses B15:11, low11 zero. All unused fields zero, unknown opcodes invalid. Imm values unsigned except s16 displacement. Shift immediate 0..31, other high bits invalid. Stores use D as source. All addresses validated even if D=0.
| OP hex | Name | Fields | Semantics |
|---|---|---|---|
|00|FIN|none|halt, PC unchanged|
|01|NVM|D,I|zero-extend u16 to R[D]|
|02|ALTA|D,I|R[D]=I<<16|
|03|ADD|D,A,B|R[D]=R[A]+R[B]|
|04|SVB|D,A,B|R[D]=R[A]-R[B]|
|05|AND|D,A,B|bitwise and|
|06|OR|D,A,B|bitwise or|
|07|XOR|D,A,B|bitwise xor|
|08|SHL|D,A,I|logical left shift, low 32 bits|
|09|LEG8|D,A,I|zero-extended byte at R[A]+s16(I)|
|0A|PON32|D,A,I|aligned LE u32 store at R[A]+s16(I)|
|0B|LEG32|D,A,I|aligned LE u32 load at R[A]+s16(I)|
|0C|PON8|D,A,I|low byte store at R[A]+s16(I)|
|0D|SI0|D,I|if R[D]=0, PC=PC+4+4*s16(I)|
|0E|CALL|D,I|R[D]=PC+4; PC=PC+4+4*s16(I)|
|0F|RET|A|PC=R[A]|
16 assigned, 48 reserved. R31 may be conventional link in future ABI, not fixed hardware. No native stack convention defined. ALTA plus NVM/OR can synthesize arbitrary constants with a scratch register. Data format distinct from CVL/COS and explicit external big-endian formats. A literal 0x12345678 stored here is 78 56 34 12; external big-endian profile still requires 12 34 56 78.

## Paper vector
RAM 0..0x3FFF, code preloaded at 0x1000 by trusted fixture. At 0x1000 through 0x1014:
| Logical word | Stored bytes | Instruction |
|---|---|---|
|04200007|07 00 20 04|NVM R1,7|
|04400005|05 00 40 04|NVM R2,5|
|0C611000|00 10 61 0C|ADD R3,R1,R2|
|04802000|00 20 80 04|NVM R4,0x2000|
|28640000|00 00 64 28|PON32 R3,[R4+0]|
|00000000|00 00 00 00|FIN|
Expected R3=12, RAM[2000..2003]=0C 00 00 00, PC=1014 hex, all other initially zero registers except R1,R2,R4 unchanged. A store to 2001 fails alignment; no effects. SI0 R3,-2 at 1010 would target 100C only when R3=0. No machine execution. E64 future direction needs distinct width, address, compatibility and OS specifications. Low-power advantage depends on implementation, fabrication and workload, not register count or ISA label.
See [Nova](Nova-Maior-Magna-R1.md), [compiler study](FI-S1-lowering-study.md).