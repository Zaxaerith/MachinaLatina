# FI-S2 — Typed scalar results and bounded cross-target lowering
> Phase LXIX · DRAFT. Extends research beyond FI-S1 without changing it. Editorial IR, not serialized object code.
NAT64 checked successor takes full unsigned value, returns logical SUM(RECTE NAT64, ERROR OVERFLOW). No sentinel as logical success; zero can be valid for other routines. IR: s=ADD.WRAP.64(x,1); if s==0 return ERROR(OVERFLOW); else return RECTE(s). This equivalence holds for increment by exactly1, not arbitrary addition. Public sum-type ABI is not defined; private helper uses R1 value, R2 status 0 success/1 overflow; R1=0 on failure is invalid logical result. Wrapper must branch on R2 before publication. Both S1 and G2 R1/R2/R3 volatile; helper preserves other registers including link/SP, valid executable link required. No native memory effects. No general aggregate ABI.
|Offset hex|Magna word|E64 word|Editorial assembly|
|---|---|---|---|
|00|10200000|04400000|NVM R2,0|
|04|10300001|04600001|NVM R3,1|
|08|13113000|0C211800|ADD R1,R1,R3|
|0C|30010001|34200001|SI0 R1,1|
|10|330F0000|3C1F0000|RET link|
|14|10200001|04400001|NVM R2,1|
|18|330F0000|3C1F0000|RET link|
Magna link R15, SI0 uses A field; E64 link R31, SI0 uses D field. At offset C taken branch targets14, fallthrough10. Seven words =28 octets each; serialize Magna BE and ELAPHROS LE. Inputs 0->1/0, FFFFFFFF->100000000/0, FFFFFFFFFFFFFFFE->FFFFFFFFFFFFFFFF/0, FFFFFFFFFFFFFFFF->0/1. Arithmetic checked with BigInt sample vectors, not actual instruction execution. FI-S2 also proposes explicit MOVE, LOAN.BEGIN/END, DROP and typed branch effects for later lowering; no allocator, ownership representation, full IR verifier or optimizer. No language guarantee supplied by a native ABI alone.
