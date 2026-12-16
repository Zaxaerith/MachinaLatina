# ELAPHROS E32 — ABI G1 and checked lowering
> Phase LXIV · DRAFT / NOT CANON. Ordinary local scalar ABI distinct from service interface and Nova ABI. No compiler or linker implementation.
R0 constant zero, R1..R6 up to six scalar args, R1 return, R1..R15 and R31 volatile, R16..R29 callee preserved, R30 stack pointer restored, R31 link. SP grows down, 8-octet aligned at entry/call/return, no red zone; 4-byte little-endian save slots. Nonleaf saves link before another call. NAT8/16/24/32 zero-extended, signed equivalents sign-extended by contract, pointers u32 valid live aligned object; no aggregate/float/varargs/unwind. CALL R31 uses signed16 word displacement from next PC; range -131072..131068 octets, no wrap. A future logical relocation RELCALL16 checks original word CALL R31,0 (3BE00000), complete aligned target and range, writes low16 only, serializes little-endian. No actual object format or shared Nova linkage.
FI-S1 private helper G-H1: prevalidated NAT24 in R1, returns R1 result R2=0 or R1=0 R2=1 failure (not valid logical return); wrapper must convert failure to source-level overflow. Ordinary public by-value records not supported. Build 00FFFFFF via ALTA 255 and NVM 65535 then OR; compare by subtraction, branch if equal, otherwise add one. Scratch R3/R4 volatile. At helper base VA1020 or other aligned address:
|Offset|Word|Assembly|
|---|---|---|
|00|086000FF|ALTA R3,255|
|04|0480FFFF|NVM R4,65535|
|08|18632000|OR R3,R3,R4|
|0C|10811800|SVB R4,R1,R3|
|10|34800004|SI0 R4,4|
|14|04600001|NVM R3,1|
|18|0C211800|ADD R1,R1,R3|
|1C|04400000|NVM R2,0|
|20|3C1F0000|RET R31|
|24|04200000|NVM R1,0|
|28|04400001|NVM R2,1|
|2C|3C1F0000|RET R31|
SI0 at offset10 targets24 using next offset14+4*4. Inputs 66051->66052/0, 16777214->16777215/0, 16777215->0/1. 48 bytes, no extra opcodes, 32-bit arithmetic with validated domain. Not executed. External SPECIMEN remains 12 34 A5 01 02 03; candidate E32 native layout separately defined here only for illustrative record: aligned NAT16 at offset0 little endian 34 12; NAT8 at2 A5; zero padding at3; NAT24 stored in zero-extended u32 slot at4..7 as 03 02 01 00. Logical native size8, alignment4, padding not logical field. No LEG16 in base; compiler uses safe byte accesses; full native record ABI not defined. Explicit serialization required.
