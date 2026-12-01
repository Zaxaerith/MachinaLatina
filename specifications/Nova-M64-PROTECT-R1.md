# Nova Magna M64 PROTECT — R1 candidate
> Phase LV · REVIEW CANDIDATE / DRAFT / NOT CANON · 2026-12-01. Optional single-core protected profile over Nova-Maior-Magna-R1, not a change to base R1 or M32 PROTECT-R1. No implementation, CI, multicore, device or complete OS.

## 1. State and mode
Two separate banks of sixteen 64-bit registers, USER and SUPERVISOR, shared byte PC. Supervisor always M64 and accesses installed physical RAM directly. User width M64 or optional M32 compatibility, selected by privileged entry only. Reset: supervisor physical PC 0, both banks cleared, width M64, root unset, trap invalid, timer not pending. Installed RAM is a loader-provided contiguous physical prefix within low 48 bits, sized in whole 4 KiB frames, at least one frame. Root and all page tables are physical, aligned and fully installed. No supervisor virtual addresses in this profile. This choice simplifies the first candidate at cost of kernel address-space flexibility. A future unified virtual supervisor could be distinct.
M32 compatibility uses zero-extended 32-bit addresses and existing base R1 M32 semantics; all user register writes including PONREG are truncated/zero-extended in M32. LEG64/PON64 invalid in M32. M32 uses the M64 four-level table format with high VA bits zero, not the old M32 two-level table format. A legacy M32 kernel is not directly bootable under this profile.

## 2. Translation
Virtual and physical addresses are unsigned low 48 bits; reject high bits rather than mask. User M32 additionally requires VA <= FFFFFFFF; full access span and next PC must be representable. Four levels, indices [47:39],[38:30],[29:21],[20:12], offset [11:0]. Each table holds 512 big-endian u64 entries in 4096 octets.
Directory PTE: bit 0 P; bits 47:12 next-table physical base; bits 63:48 and 11:1 zero. Leaf: bit 0 P, bit 1 U, bit 2 R, bit 3 W, bit 4 X; bits 47:12 physical base; bits 63:48 and 11:5 zero. Missing P => translation failure, do not interpret other bits. Present entry with reserved bits set or frame not fully installed => translation failure. User read requires P/U/R; store P/U/W; fetch P/U/X. W and X together permitted by hardware, kernel should use W xor X for ordinary user pages. No huge pages, accessed/dirty, TLB or MMIO. Kernel must keep all page tables and privileged frames inaccessible to user (including aliases), zero newly allocated user frames, and control root changes. Page walker is read-only. No concurrent writes during a user instruction.
Base R1 effective address and alignment rules remain. For each instruction validate all required accesses before committing state; no partial store. Taken branch/CALL/RET target must be aligned, representable and executable mapped; for supervisor it must be aligned installed physical code. Untaken SI0 ignores target. Sequential next-PC representability checked before commit; mapping checked at subsequent fetch. No hidden memory writes on exception.

## 3. Traps
Single saved record VALID, EPC, CAUSE, BADVA, BADVA_VALID. User fault saves faulting PC; successful SVCA saves representable PC+4; timer saves next not-yet-executed PC. On trap select supervisor bank, physical PC 0x100; preserve user bank, root, width and prior memory (except completed instructions). No implicit stack push. Cause 1 syscall, 2 timer, 3 invalid instruction, 4 address/translation/access, 5 privilege, inherited from M32. BADVA valid only for cause 4, stores the low 64 bits of mathematical attempted address (not guaranteed valid VA); for misaligned or out-of-range PC or effective address report attempted address, for mapping failure report first failing byte. A supervisor fault stops with diagnostic, no nested trap. User FIN privilege fault. Illegal field/unsupported opcode => cause 3 before privilege checking; syntactically valid supervisor-only opcode in user => cause 5 before operands accessed.
External timer sets single coalescing pending bit. At each user boundary, if pending, take timer before next fetch and clear bit. For a timer arriving during an instruction, finish instruction or take its synchronous fault/SVCA first; if synchronous trap occurs pending remains for next user boundary after return. Supervisor defers timer. No interrupt controller, real clock, SMP or latency guarantee. Synchronous traps preserve faulting instruction's effects as all-or-none; SVCA itself only changes trap state.
RETV verifies selected user width, root, target alignment and executable mapping before any mode/PC change; clears trap validity on success. It can start a fresh user context. EPC is not automatically reloaded, so kernel chooses retry, next PC or termination. Supervisor reads saved state only when valid. No implicit return register restore.

## 4. Instruction extension
Reuse the seven M32 protection opcodes and add two reserved base opcodes in this optional profile. Common 32-bit fields and zero unused bits. All numbers hex.
| OP | Mnemonic | Fields | Semantics |
|---|---|---|---|
|80|SVCA|none|user trap; supervisor faults|
|81|LEGCA|D|read valid saved cause|
|82|LEGPC|D|read valid EPC|
|83|RADIX|A|set aligned installed physical root from supervisor R[A]|
|84|RETV|A|enter user at R[A], with validation above|
|85|LEGREG|D,A|supervisor R[D] = user R[A]|
|86|PONREG|D,A|user R[A] = supervisor R[D], respecting user width|
|87|MODVS|I|set user width: I=0 M64, I=1 M32; other values or unsupported M32 fault|
|88|LEGVA|D|read saved BADVA if both validity bits set; otherwise supervisor fault|
All except SVCA supervisor-only. MODVS truncates all sixteen user registers when selecting M32; selecting M64 does not restore discarded bits. Kernel should save context before changing width. RADIX, MODVS do not change saved trap record. Root validation at RADIX checks frame address/range, not recursive contents; those checked on walk. Example SVCA 80000000, MODVS M32 87000001. No opcode assignments in base R1 changed.

## 5. Paper walk
VA 0000_1234_5678_9034: indices 0x024,0x0D1,0x0B3,0x189, offset 0x034.
Root 0x1000; entry 0x1120 = 0000000000002001.
Next entry 0x2688 = 0000000000003001.
Next entry 0x3598 = 0000000000004001.
Leaf entry 0x4C48 = 0000000000009007 (P,U,R).
Read byte at VA -> PA 0x9034. Store/fetch denied with cause 4. Four table pages cost 16 KiB before mapped data; 512 entries per table. M32 access to that VA rejected before walk. Page map changes are immediately observed since no TLB. No actual instruction execution.
Separate trap fixture: executable mapped user PC 0x1000 contains SVCA, user R0=1, R1=42; trap EPC=0x1004, cause=1, BADVA invalid, supervisor PC=0x100. Return to executable 0x1004 only if chosen by kernel. Service 1 here is an arbitrary fixture value, not a new OS syscall.
See [base](Nova-Maior-Magna-R1.md), [M32](Nova-M32-PROTECT-R1.md), [ABI](Nova-M64-ABI-study.md).
