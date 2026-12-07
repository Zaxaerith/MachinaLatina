# Nova Magna M64 — ATOM-R1 integer atomic operations
> Phase LXIII · DRAFT / REVIEW CANDIDATE / NOT CANON. Optional M64 extension for SC-R1. Four previously unused opcode assignments in common 32-bit format; unsupported in base R1 and M32. No existing encodings changed.

OP bits31:24, D23:20, A19:16, B15:12, I11:0. All register operands sampled before any write, even if registers alias. Effective address = old R[A]+signed12(I), mathematical without wrap, aligned 8, full installed span. M64 user requires readable AND writable 8-byte span under translation; supervisor only within trusted permitted RAM. RMW is one indivisible event relative to all other memory events. Fault validation including next PC precedes effects; failed CAS is a successful instruction with no store, not a fault; invalid encoding/mode is cause3 in protected variant, bad address/access cause4. No MMIO.
| OP hex | Name | Fields | Operation |
|---|---|---|---|
|40|XCHG64|D,A,B,I|old=BE64[addr]; BE64[addr]=old R[B]; R[D]=old|
|41|CAS64|D,A,B,I|old=BE64[addr]; if old==old R[D], store old R[B]; R[D]=old regardless|
|42|ADDA64|D,A,B,I|old=BE64[addr]; store (old+old R[B]) mod 2^64; R[D]=old|
|43|FENCE|none|no memory or GPR effects; all operand bits zero; order point in SC|
CAS comparison uses exact 64-bit bits, no spurious failure; caller preserves expected value separately if needed. No flag register or extra success output. For R[D]=expected=0 and R[B]=1, CAS acquires a zero-valued lock only if returned old value is zero. For ADDA64 the returned value is BEFORE addition. FENCE redundant for hardware ordering in SC-R1, not cache flush, persistence barrier, GPU completion or a general guarantee for future weaker profiles. Compiler must preserve defined atomic operations/order; no MODVLA concurrency semantics established yet.

Paper examples: with R2=0x2000, R1=1, R3=0 and BE64[2000]=0, CAS64 R3,[R2+0],R1 = 41321000 sets memory=1, R3=0. Another core with same expected/new operands returns R3=1 and memory remains1 if no intervening store. XCHG64 R3,[R2],R1 = 40321000; ADDA64 R3,[R2],R1 = 42321000; FENCE=43000000. ADDA64 on FFFFFFFFFFFFFFFF with delta1 returns max and writes zero. Misaligned 2001, read-only protected page or missing mapping faults without changing destination register or RAM. No instruction execution.

Suggested lock pattern in SC: CAS expected0/new1; compare returned old to zero via SI0, on failure reset expected and retry (no bounded wait/fairness guarantee). Release by owner using ordinary aligned PON64 of zero, sufficient for SC at machine level. No owner tracking in hardware, robust mutex, reentrancy, blocking wait or safe reclamation. CAS alone does not solve ABA. No source-level lock API or language memory model implied.
