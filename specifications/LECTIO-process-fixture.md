# LECTIO — Disk-to-process integrated paper fixture
> Phase LXII · DRAFT / NOT CANON. All addresses hex unless specified. Hand-derived sample; no real disk, program execution, OS or instruction-level simulator. This is a new offline formatted A1 fixture, not an online file creation operation.

Volume ID1, generation1 root0 -> metadata2. Two records: ID2 /ACTA length11 block4; ID3 /LECTIO.EXQ length273 block5. Parent1, regular files, count1 each, zero tails, root1 and metadata3 zero. ACTA bytes 52 41 4B 54 45 20 8A 8E 82 8E 91. LECTIO.EXQ name CVL bytes 4B 45 43 53 49 4E 2E 45 55 50; file suffix no authority. Trusted launcher permitted to read executable, process granted read-only ACTA, no other file rights. 58 free data blocks.

X2 header: magic 45 58 45 51, version2, profile2, entry 0x1000, segment count3, stack pages1, reserved zero. Descriptors:
|VA|File offset decimal|File size decimal|Memory size decimal|Flags|
|---|---:|---:|---:|---:|
|1000|128|136|136|5|
|2000|264|5|5|1|
|3000|269|4|24|3|
RODATA bytes 2F 41 43 53 41 (/ACTA). DATA bytes 12 34 56 78; zero fill offsets4..23 and page tail. Buffer at 3008 length16. Total 128+136+5+4=273, disk block tail239 zeros.
64 KiB physical RAM fixture: kernel reserved frame0 (trap at PA100), additional kernel-reserved 9000..FFFF; table pages 1000,2000,3000,4000; first entry in each non-leaf links to next page with P=1 (2001,3001,4001). Leaf entries at PA4008=5017 (VA1000 RX), 4010=6007 (VA2000 R), 4018=700F (VA3000 RW), 4040=800F (VA8000 RW), all other entries zero. Thus VA3008 -> PA7008. Four table frames plus four user frames =32 KiB, excluding kernel. Each frame disjoint. Stack top9000 is exclusive; guard7000 unmapped. Initial PC1000, R14=9000, others0.
## Machine code
| VA | Word | Assembly |
|---|---|---|
|1000|10100002|NVM R1,2|
|1004|1211000C|SHL R1,R1,12|
|1008|10200005|NVM R2,5|
|100C|10300001|NVM R3,1|
|1010|10000001|NVM R0,1|
|1014|80000000|SVCA|
|1018|30000001|SI0 R0,1|
|101C|31000016|SALTA FAIL|
|1020|13510000|ADD R5,R1,R0|
|1024|10200003|NVM R2,3|
|1028|1222000C|SHL R2,R2,12|
|102C|11220008|ORI R2,R2,8|
|1030|10300010|NVM R3,16|
|1034|10000002|NVM R0,2|
|1038|80000000|SVCA|
|103C|30000001|SI0 R0,1|
|1040|3100000D|SALTA FAIL|
|1044|1040000B|NVM R4,11|
|1048|14414000|SVB R4,R1,R4|
|104C|30040001|SI0 R4,1|
|1050|31000009|SALTA FAIL|
|1054|10000005|NVM R0,5|
|1058|13154000|ADD R1,R5,R4|
|105C|80000000|SVCA|
|1060|30000001|SI0 R0,1|
|1064|31000004|SALTA FAIL|
|1068|10100000|NVM R1,0|
|106C|10000007|NVM R0,7|
|1070|80000000|SVCA|
|1074|00000000|FIN (unreachable guard)|
|1078|10100001|FAIL: NVM R1,1|
|107C|10000007|NVM R0,7|
|1080|80000000|SVCA|
|1084|00000000|FIN (unreachable guard)|
SALTA at 101C,1040,1050,1064 all target 1078. SI0 branches skip the following failure jump on success. R5 retains handle across syscalls. Read result checked equals11 via subtraction. FIN words are unreachable under valid EXIT; if executed in user mode they cause privilege fault, not normal exit.
## Expected trace
Open SVCA at1014 saves EPC1018; R0=0,R1=1, offset0 (first handle). Read at1038 saves EPC103C; R0=0,R1=11, offset11. Buffer 3008..3012 inclusive contains the eleven ACTA bytes, remaining five bytes zero from loader, not a terminator added by read. Close at105C -> EPC1060, status0, handle invalid. EXIT at1070 with R1=0 records normal exit; never resumes at1074. Any ordinary open/read/close error or wrong byte count branches to1078, exits code1; exit cleanup closes live handles. No console output: text interpretation by separate user-space decoder. Writing to VA2000 or executing DATA causes cause4; access to guard7000 causes cause4. If read destination changed to RODATA, syscall returns status2 without cursor advance, not a direct user store trap. No real execution, no machine kernel code.
