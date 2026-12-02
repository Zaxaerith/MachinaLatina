# FORMA INTERMEDIA — FI-S1 typed lowering study
> Phase LVII · DRAFT / NOT CANON · 2026-12-02. Paper subset, no parser, compiler, runtime or new ISA. Editorial notation is not source syntax or a serialized IR.

## Separation
Source decoding and grammar, typed logical values, control flow, target layout, machine code and native calling ABI are distinct. MODVLA-I/R1 checked NAT8/16/24/32 addition must not silently become wrapping hardware arithmetic. TRANFOR floating contracts must retain format, operation order and rounding; FI-S1 does not implement them. SERMO, RATIO, regional frontends and binary translation require their own semantic mappings. No assumption of an existing common backend.

## Bounded IR
FI-S1 is a paper notation for single-entry acyclic functions, typed unsigned scalar inputs/constants, record field projection from a supplied logical value, checked ADD, explicit return and typed failure. Each value defined once before use; exact width, no implicit promotion. ADD.CHECKED.w(x,y) returns mathematical sum if <=2^w-1, otherwise terminates invocation with OVERFLOW; no result in failure case. ADD.WRAP.w is a separate candidate primitive for explicit low-level/guest semantics, modulo 2^w, not a MODVLA-I syntax addition. External record decoding validates complete length and explicit big-endian fields before constructing logical values. No native pointers, mutable memory, calls, float, exceptions, loops, phi or serialized IR defined here.
SPECIMEN external bytes 12 34 A5 01 02 03 decode to 4660,165,66051. Existing source SEQVENS(R: SPECIMEN): NAT24 returns R.NVMERVS + 1. Logical IR: v0 = FIELD R,NVMERVS : NAT24; v1 = ADD.CHECKED.24 v0,1; RETURN v1. Result 66052 (010204); input 16777215 => OVERFLOW. The native 8-octet Nova-B layout is distinct from six-octet external representation.

## First M64 lowering
Scope: private scalar helper, prevalidated zero-extended NAT24 input R1. Not the public by-value record ABI, which S1 does not support. R1=result and R2=0 success; on overflow R1=0 and R2=1, with R1 not a logical result. This is a new private helper protocol, not MAGNA-ABI-S1 public return or OS ABI. An eventual wrapper must turn R2=1 into source-level invocation failure and not continue as if a result existed; full wrapper and runtime unresolved.
Construct max=0xFFFFFF with existing NVM/SHL/ORI. Subtract it from input in 64-bit width; zero iff input=max, given the validated input domain. Branch on zero. Non-max input plus 1 fits NAT24. This avoids inventing comparison opcodes or claiming generic checked addition can lower identically. Code at helper virtual/physical byte address 0x1020:
| Offset | Word | Assembly |
|---:|---|---|
|00|10300FFF|NVM R3,0xFFF|
|04|1233000C|SHL R3,R3,12|
|08|11330FFF|ORI R3,R3,0xFFF|
|0C|14413000|SVB R4,R1,R3|
|10|30040004|SI0 R4,4|
|14|10300001|NVM R3,1|
|18|13113000|ADD R1,R1,R3|
|1C|10200000|NVM R2,0|
|20|330F0000|RET R15|
|24|10100000|NVM R1,0|
|28|10200001|NVM R2,1|
|2C|330F0000|RET R15|
The branch at offset 0x10 uses next PC offset 0x14 + 4*4 = 0x24. R3/R4 volatile, SP and callee-preserved registers unchanged. Only the helper's accepted input domain is supported. Tests on paper: 66051 => R1=66052 R2=0; 16777214 => R1=16777215 R2=0; 16777215 => R1=0 R2=1. Invalid precondition is outside the contract, not a guaranteed diagnostic. No execution. Other constant additions, generic comparisons, native record passing and public error handling remain open.

## Cross-target boundaries
M8 can represent NAT24 using multiple bytes and explicit carry/borrow logic; existing M8 subset has conditional branches but no general carry-add, so multiword lowering must be designed separately. M16 can use multiple 16-bit values but lacks a full compare/carry and pointer-save convention. XXXVI and Sextaria can hold NAT24 in a native word, not assume compatible instruction/ABI; N1 has its own accumulator model. Backends must refuse unsupported operations rather than fabricate instructions. A source port and a guest binary translator are different: M8 ADDI requires A modulo 256, Z and C update, exact guest PC/device behavior. FI-S1 alone does not model guest memory, bank switching or I/O. See [MODVLA](MODVLA-I-R1.md), [ABI](Nova-M64-ABI-study.md), [M8](Nova-Minor-M8-R1.md).
