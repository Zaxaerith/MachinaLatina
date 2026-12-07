# EXSEQVIBILE X2 — Protected fixed-address image P1
> Phase LXII · DRAFT / REVIEW CANDIDATE / NOT CANON · 2026-12-07. Separate from X1 bare image. M64 PROTECT-R1 and ORDO-N II/P1 only. No assembler, linker, loader, binary artifact or implementation.

All numeric file fields unsigned big-endian. Literal magic independent of CVL. Header 32 octets:
| Offset | Size | Field |
|---:|---:|---|
|0|4|45 58 45 51|
|4|2|version 2|
|6|2|profile 2, local X2 P1 M64 protected / ABI-S1|
|8|8|entry VA|
|16|2|segment count exactly 3|
|18|2|stack pages exactly 1|
|20|12|zero|

Three 32-octet descriptors follow, in ascending VA order, exactly TEXT, RODATA, DATA:
| Offset | Size | Field |
|---:|---:|---|
|0|8|page-aligned VA|
|8|4|file offset|
|12|4|file size|
|16|4|memory size|
|20|4|flags: R=1,W=2,X=4|
|24|8|zero|
TEXT flags 5, file size=memory size, positive multiple of 4. RODATA flags 1, equal positive sizes. DATA flags 3, 0<=file size<=memory size, positive memory size. Each memory size <=4096. File payloads packed in descriptor order starting at offset128, no padding/trailing bytes, including zero-sized DATA file payload. Each occupies one distinct page in VA range 0x1000..0x6FFF; page zero unmapped. Entry aligned, full instruction inside declared TEXT (not its page padding). File length <=12416. All ranges checked mathematically; no implicit cast or overlap. Fixed stack page 0x8000..0x8FFF RW, guard page 0x7000 unmapped, initial R14=0x9000 (16-aligned), other user GPRs zero including R15. Entry is not a called procedure; EXIT required, no valid return address. No argv/env, heap, dynamic linking, relocations at load, demand paging, TLS, PIE, ASLR, executable stack, signatures or file permissions encoded. ABI-S1 for ordinary local scalar calls, separate syscall ABI. X1 not accepted.

Trusted launcher reads exact authorized file bytes into private buffer from stable mounted generation; validates all structure before allocating zeroed distinct frames and private page tables. Copy only file payloads, zero all remaining page bytes (including BSS and padding); memory-size boundary is logical, page permissions cover whole page. Kernel frames/page tables not user-mapped. Map TEXT RX, RODATA R, DATA RW, stack RW; no W+X. Allocate all resources or rollback before process becomes READY. PID assigned only on publication; authorization external; executable content cannot grant itself rights. Format validates structure, not all instructions or authorship. No persistent executable mapping back to disk; private image remains unchanged by later file edits. Kernel chooses root, MODVS, loads all 16 registers via PONREG then RETV. See ORDO-N-II-P1-study.md and Nova-M64-PROTECT-R1.md.
