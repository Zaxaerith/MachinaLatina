# Nova Minor M8 — Compact integer ISA candidate
> Phase LVI · DRAFT / NOT CANON · 2026-12-01. New 1981–1984 candidate, not implementation, historical shipment, cycle-accurate model or N1/Maior compatibility. CPU core and platform map are separate.

## State and semantics
A: writable 8-bit accumulator; X,Y: 16-bit byte address registers; SP: 16-bit downward stack pointer; PC: 16-bit byte address; Z,C: one-bit flags. No fixed register zero. Reset clears A,X,Y,Z,C, selects platform reset PC/SP and bank 0, clears halted/fault state. Byte-addressed big-endian. Instruction bytes may start at any address, are fetched in order from executable RAM/ROM only. No execution from device registers. PC and address arithmetic for accesses/branches/stack are mathematical, reject overflow rather than wrap; X increment is modulo 65536, A arithmetic modulo 256. Validate entire encoding, next PC (except FIN), and accessed span before effects; next sequential fetch mapping is checked at the next fetch, taken targets must be executable mapped. Invalid opcode, unmapped access, wrong access kind, or stack violation stops with diagnostic, leaving state unchanged except fault indication. No interrupts, DMA, bus timing or concurrent memory mutation during instruction. Device operations in specified console adapter are pure reads or single-byte validated writes; no speculative effects.

## Opcodes (hex)
Operands u8, u16 big-endian or signed two's-complement rel8 as shown. No implicit operands except A/X/Y/SP/flags. Unlisted opcode invalid. Instructions not expressly setting flags preserve them. Loads/immediate A and INX set Z from result, preserve C; ADD sets C on carry, SVB sets C on borrow. Z is result zero at operation width. Compare changes flags as subtraction without changing A.
| OP | Mnemonic | Following bytes | Effect |
|---|---|---|---|
|00|FIN|none|halt, PC unchanged|
|01|NOP|none|advance|
|10|NVM|u8|A=imm, Z|
|11|ADDI|u8|A=A+imm, Z,C|
|12|SVBI|u8|A=A-imm, Z,C|
|13|CMP|u8|compare A-imm, Z,C|
|14|ANDI|u8|A=A AND imm, Z|
|15|ORI|u8|A=A OR imm, Z|
|20|LEG|u16|A=read byte, Z|
|21|PON|u16|write A|
|22|LEGX|none|A=read [X], Z|
|23|PONX|none|write A at [X]|
|24|NVMX|u16|X=imm|
|25|INX|none|X=(X+1) mod 65536, Z|
|26|NVMY|u16|Y=imm|
|27|LEGY|none|A=read [Y], Z|
|28|PONY|none|write A at [Y]|
|30|SALTA|rel8|PC=nextPC+rel8|
|31|SIZ|rel8|branch if Z=1|
|32|SINZ|rel8|branch if Z=0|
|33|SIC|rel8|branch if C=1|
|34|SALTAA|u16|absolute jump|
|35|CALL|u16|push nextPC as BE u16, jump|
|36|RET|none|pop BE u16 target, jump|
|40|BANCA|u8|select installed bank on Minor PC platform only|
|41|PVSH|none|push A byte|
|42|POP|none|pop A, Z|
|43|NVMSP|u16|set SP within platform stack interval including exclusive end|
Total 28 assigned opcodes; 228 reserved. Stack accesses use fixed RAM only in declared platform interval [start,end), not bank, ROM or device. SP may equal end as empty stack. Push n validates [SP-n,SP), writes big-endian and subtracts n; pop n reads [SP,SP+n), adds n. CALL/RET validate target and all stack effects before commit. Stack bounds are fixture hardware/host policy, not production guard page. Untaken conditional branch ignores relative target. BANCA rejects high nibble nonzero or unavailable bank; unsupported on console. Y increments can be added later; no multiply, interrupts, I/O timing or full compiler.

## Minor PC fixture (DOMESTICA D1)
Fixed RAM 0000–7FFF; 8000–BFFF selected 16 KiB RAM bank; C000–FFFF ROM. One to sixteen installed banks, 0-based contiguous. BANCA is instruction-controlled selector, no MMIO address assigned, preserving full bank window. All three regions executable, ROM read-only. PC reset C000; SP=8000; stack interval [0000,8000). Initial 48 KiB RAM = 32 KiB + one bank; max 288 KiB RAM with 16 banks, 16 KiB ROM separate. RAM initially zero in fixture; ROM supplied exact bytes. Separate D1 video store not exposed by this CPU map yet.
Paper vector at C000: 10 FF 11 01 21 00 10 00. Expected A=00, Z=1, C=1, RAM[0010]=00, halt PC=C007. Two-bank fixture: 10 2A 40 01 21 80 00 40 00 20 80 00 00 => bank1[0]=2A, bank0[0]=0, A=0, Z=1. With only bank0 installed, BANCA 01 faults at C002, no selector change. The zero RAM assumption is explicit; no execution performed.

See [family](Nova-family-evolution-study.md), [Media](Nova-Media-M16-R1.md), [console adapter](LVDVS-I-platform-R1.md).
