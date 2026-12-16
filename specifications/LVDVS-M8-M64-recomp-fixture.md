# LVDVS I — Native translation fixture R1
> Phase LXVI · DRAFT / NOT CANON. Existing 16-octet sprite routine, no actual cartridge or native binary generated. Hex addresses.
|Guest PC|Bytes|Handler|Cost ticks|
|---|---|---|---:|
|8000|20 50 00|LEG controller1|4|
|8003|14 08|H-AND8|2|
|8005|31 08|SIZ to800F or8007|2|
|8007|20 47 20|LEG sprite x|4|
|800A|11 01|H-ADD1|2|
|800C|21 47 20|PON sprite x|4|
|800F|00|guest FIN|1|
Pressed path19 ticks, not pressed9; target8007+8=800F. Start t32768 with frame1 RIGHT latched, x28: times32772,32774,32776,32780,32782,32786,32787. A=29,Z=0,C=0,x29, PC800F halted. Frame1 old x28; idle to65536 frame2 new x29, assuming valid snapshots. No right: A=0,Z=1,C unchanged,x28, halt after9 ticks. Overflow x255 => x0,Z=C=1. Other sprite bytes unchanged.
## Base Magna helper context
Host installed RAM at least 0..2FFF; H-AND8 at1000, H-ADD1 at1100, read-only by trusted convention 64-byte lookup at2000+j value j AND 8 (j=0..63). Private R1 guest A, R2 guest Z, R3 guest C, R5=2000, others zero on entry; output R1..R3 only. AND helper domain A in0..63 after controller LEG; ADD helper A in0..255. Inputs flags0/1. All other guest state owned by driver. Host memory contains code and table, not guest memory. FIN halts helper; driver can restart new context externally. No X2 or OS syscall.
H-AND8 (28 octets) uses lookup because base M64 has no AND:
|Host PC|Word|Instruction|
|---|---|---|
|1000|13451000|ADD R4,R5,R1|
|1004|20140000|LEG8 R1,[R4]|
|1008|10200000|NVM R2,0|
|100C|30010001|SI0 R1,1|
|1010|31000001|SALTA 1|
|1014|10200001|NVM R2,1|
|1018|00000000|FIN|
H-ADD1 (48 octets) adds at full width then checks exact 256 to produce guest 8-bit wrap and carry; nonoverflow result necessarily nonzero. Scratch subtract wraps host width, zero iff equal.
|Host PC|Word|Instruction|
|---|---|---|
|1100|10400001|NVM R4,1|
|1104|13114000|ADD R1,R1,R4|
|1108|10300000|NVM R3,0|
|110C|10200000|NVM R2,0|
|1110|10400100|NVM R4,256|
|1114|14414000|SVB R4,R1,R4|
|1118|30040001|SI0 R4,1|
|111C|31000003|SALTA 3|
|1120|10100000|NVM R1,0|
|1124|10200001|NVM R2,1|
|1128|10300001|NVM R3,1|
|112C|00000000|FIN|
Expected H-AND8: A=0->0/Z1, A=8->8/Z0, A=63->8/Z0, carry preserved. H-ADD1 A=28->29/Z0/C0, A=255->0/Z1/C1. Abstract arithmetic/branch evaluation across all 64 controller masks × 4 flag combinations and 256 accumulator values × 4 flag combinations agrees with specified results; this is a small JS calculation over listed operations, not execution of serialized host words or real hardware. Total native helper code76 octets plus lookup64; no runtime code size included. Native instruction count not a performance metric. 
