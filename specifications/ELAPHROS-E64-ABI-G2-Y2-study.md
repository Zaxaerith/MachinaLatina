# ELAPHROS E64 — ABI G2 and EIKON Y2 / KOSMOS K2
> Phase LXVIII · DRAFT / NOT CANON. Bounded scalar ABI and paper image, no actual compiler, loader, OS or binary.
G2 keeps R30 SP, R31 link, R16..29 callee preserved, R1..15 and R31 volatile, R0 zero. R1..8 eight scalar arguments, R1 scalar return. Stack downward, 16-byte aligned entry/call/return, native save slots LE64, no red zone. Nonleaf saves link before another CALL. Unsigned narrow values zero-extended, signed narrow sign-extended, pointers valid low48 addresses in u64 slot. No aggregates/float/varargs/TLS/unwind. CALL relative range -131072..131068 octets from next PC; RET uses R31 convention. No shared G1/Magna ABI.
Y2: magic EIKN 45 49 4B 4E, version u16=2, local profile u16=2, entry u64, count u16=2, stack pages u16=1, 20 reserved zero bytes: total40. Two descriptors32 bytes each: VA u64, file offset u64, file size u32, mem size u32, flags u32 (R1/W2/X4), reserved u32 zero. BE metadata, LE native payload. First TEXT RX then DATA RW; ascending distinct 4 KiB aligned pages in low bounded fixture range 1000..6FFF. TEXT positive multiple4 mem=file; DATA positive mem>=file; each mem<=4096. Packed payload starts104, exact total<=8296, no trailing. Entry aligned inside complete TEXT instruction. Stack VA8000..8FFF, guard7000 unmapped, SP9000, other user registers zero. Validate entire immutable image before publication, private zeroed pages/tables, no kernel aliases, W xor X. Low-address-only initial Y2 subset does not exhaust E64 addressing. No heap, dynamic linking, signatures, argv or file APIs.
K2: EKKLESIS R9 service/status (distinct from K1 R8); R1..8 args, R1 return, other registers preserved on returning calls; service1 EXODOS takes full u64 diagnostic exit value and does not return. Unknown service R9=1/R1=0 at validated EPC. Timer resumes unchanged context if chosen; fault terminates diagnostic. No actual scheduler. Y1 rejected in Y2; compatibility requires separate E32 context and K1 adapter, not reinterpretation of metadata or register widths. Exact target E64/R1/P2/G2/K2/Y2 in package manifest, A1 not implied.
Fixture main loads LE64 data value 00000000FFFFFFFF from VA2000, calls private leaf add with 1, stores full result at VA2008, exits with full result as explicit test diagnostic, not normal success convention. R16 preserved by ABI and leaf. 
|VA|Word|Stored octets|Assembly|
|---|---|---|---|
|1000|06002000|00 20 00 06|NVM R16,8192|
|1004|60300000|00 00 30 60|LEG64 R1,[R16+0]|
|1008|04400001|01 00 40 04|NVM R2,1|
|100C|3BE00003|03 00 E0 3B|CALL R31,3|
|1010|64300008|08 00 30 64|PON64 R1,[R16+8]|
|1014|05200001|01 00 20 05|NVM R9,1|
|1018|40000000|00 00 00 40|EKKLESIS|
|101C|0C211000|00 10 21 0C|ADD R1,R1,R2|
|1020|3C1F0000|00 00 1F 3C|RET R31|
CALL at100C links1010 targets101C; RET at1020 targets1010. PON64 at1010 writes 00 00 00 00 01 00 00 00 (LE 0000000100000000). EKKLESIS at1018 saves EPC101C, supervisor PC100, R9=1 and user R1=4294967296. Trusted service records test exit and terminates. TEXT36 at file offset104, DATA8 at140 (FF FF FF FF 00 00 00 00), mem16, total148. Use P2 fixture. No real instruction execution or serialized file.
