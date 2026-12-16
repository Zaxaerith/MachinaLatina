# EIKON Y1 — E32 protected native image and KOSMOS service fixture
> Phase LXIV · DRAFT / NOT CANON. Independent Greek-oriented OS candidate KOSMOS (working name; not a complete OS, not ORDO-N port). No actual executable or loader. E32 PROTECT P1, ABI G1, service K1 only.

File fields unsigned big-endian as an independent interchange convention; machine code and initialized native data little-endian. Magic literal 45 49 4B 4E (editorial EIKN). Header32: magic4, version u16=1, local profile u16=1, entry u32, count u16=2, stack pages u16=1, remaining16 zero. Two 24-byte descriptors: VA u32, file offset u32, file size u32, memory size u32, flags u32 (R1/W2/X4), reserved u32 zero. Exactly TEXT RX then DATA RW, ascending distinct page-aligned VA in 1000..6FFF. TEXT positive multiple4, mem=file; DATA mem positive, file<=mem; each mem<=4096. Packed payload offsets start80, exact length <=8272, no trailing bytes. Entry aligned inside complete declared TEXT instruction. Stack VA8000..8FFF RW, guard7000 unmapped, R30=9000 (exclusive top), remaining user registers zero. All checks before publish; authorized launcher snapshots file, allocates zeroed private frames and tables, copies only payload, zeroes remaining page, keeps kernel/table frames inaccessible, no W+X. No argv, heap, dynamic linking, signatures, creation API, arbitrary mapped files or actual image generation. File identity cannot grant rights.

K1 service trap EKKLESIS, R8 service/status, R1..R6 args, R1 result if returns, other regs preserved by future kernel. Service1 EXODOS: R1 u32 exit status, no return; unknown services return R8=1/R1=0 at validated EPC. User faults terminate with distinct diagnostic, timer may resume same saved context; no file services or scheduling defined. ORDO-N port would require separate service ABI and loader target, no substitution. KOSMOS naming provisional.
Paper program, initial R1=R2=0: main calls leaf sum(7,5), then exits with status12 (an explicit test result, not a standardized success status):
|VA|Word|Stored octets|Assembly|
|---|---|---|---|
|1000|04200007|07 00 20 04|NVM R1,7|
|1004|04400005|05 00 40 04|NVM R2,5|
|1008|3BE00002|02 00 E0 3B|CALL R31,2|
|100C|05000001|01 00 00 05|NVM R8,1|
|1010|40000000|00 00 00 40|EKKLESIS (service trap)|
|1014|0C211000|00 10 21 0C|ADD R1,R1,R2|
|1018|3C1F0000|00 00 1F 3C|RET R31|
CALL at1008 ->1014, link100C. RET at1018 ->100C. EKKLESIS at1010 -> supervisor PC100, EPC1014, R8=1 R1=12; trusted service records exit12 and does not return. TEXT28 bytes, offset80; DATA file4 bytes 78 56 34 12 at offset108 VA2000, mem16, initial logical 12345678; remaining zero. Total112 bytes; header entry1000. Use P1 physical mapping fixture, private stack, no actual machine run. X2 cannot load Y1; FASCICVLVS must match E32/P1/G1/K1/Y1 explicitly. No claim that either format is production-ready.
