# ELAPHROS E32 — PROTECT P1
> Phase LXIV · DRAFT / NOT CANON. Optional single-core extension, base E32 R1 unchanged. No implementation, native driver, multicore, MMIO or complete kernel.

Separate user/supervisor 32-register banks (R0 fixed zero in both); current PC, mode, physical page-directory root, trap record VALID/EPC/CAUSE/BADVA/BADVA_VALID and pending timer. Reset supervisor at physical 0, banks zero, root unset, trap invalid. Fixture supplies contiguous RAM in whole 4 KiB pages within 32-bit physical address space; immutable code during instruction. Supervisor accesses physical RAM; user addresses translated. Two-level 10/10/12 split, 1024 little-endian u32 entries per 4096-byte table. Nonleaf bit0 P, bits31:12 next table base, bits11:1 zero. Leaf bits0 P,1 U,2 R,3 W,4 X, bits31:12 frame base, bits11:5 zero. Absent entry fails; present reserved bits or uninstalled full frame fail. User read/write/fetch requires P/U plus corresponding permission. Full span and alignment validated, next PC representable, taken targets executable. No TLB, huge pages, implicit accessed/dirty writes or address wrap. Kernel controls tables, must exclude privileged frames from user mappings and zero new frames; ordinary image policy W xor X, hardware may permit both.

User synchronous fault traps before effects at physical 0x100 in supervisor bank, EPC=faulting PC; service trap saves PC+4; timer saves next instruction PC. Cause1 service,2 timer,3 illegal instruction/fields,4 address/access,5 privilege. BADVA valid only cause4, low32 attempted address or first failing mapped byte. Timer external coalesced pending bit, tested before user fetch, deferred in supervisor; if arrives during instruction, synchronous outcome first. Supervisor fault stops with diagnostic; no nested interrupts. User FIN is privilege fault. Instruction encoding validation before privilege, before operand effects. User bank/root preserved on trap. RETU validates aligned executable target and directory root before entering user, clears trap validity on success; no automatic EPC restore.
|OP hex|Editorial mnemonic|Fields|Meaning|
|---|---|---|---|
|10|EKKLESIS|none|user service trap; supervisor fault|
|11|CAUSE|D|valid saved cause|
|12|EPC|D|valid saved PC|
|13|ROOT|A|set installed aligned root from supervisor R[A]|
|14|RETU|A|enter user at R[A]|
|15|GETU|D,A|supervisor R[D]=user R[A]|
|16|SETU|D,A|user R[A]=supervisor R[D]|
|17|BADVA|D|valid saved fault address|
All but 10 supervisor-only. R0 discards writes but all checks still performed. Unused fields zero. EKKLESIS word 40000000, bytes 00 00 00 40. No opcode collision with E32 base. 24 of 64 allocated across both profiles. No claims of compatibility with Nova PROTECT.

Fixture installed RAM 0..7FFF: kernel frame0, directory PA1000, table PA2000, directory entry0=00002001, leaf index1=00003017 RX, index2=0000400F RW, index8=0000500F RW. Table entry offsets 4,8,32. All other entries zero. VA2008=>PA4008 read/write; execution denied. VA7000 unmapped. Page tables and kernel frame inaccessible to user. Trap at user PC1010 from EKKLESIS saves EPC1014, cause1, physical PC100, retains user GPRs. No actual execution.
