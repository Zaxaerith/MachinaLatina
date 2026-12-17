# CONCORDANTIA — Cross-architecture record exchange fixture
> Phase LXX · DRAFT. Paper vector derived from PARTES-record-service-R1, not executed or serialized to a file.
Pregranted endpoint handle1 independently in each process, caller authorized object2 revision1; request at VA0x2000 within a mapped RW user data page, capacity64, request length36. E64 and M64 mappings may differ physically; both use their own valid process profile. Request bytes:
    00 00 00 01 00 01 00 01 00 00 00 07
    00 00 00 0C 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 02 00 00 00 01
Response bytes:
    00 00 00 01 00 01 00 01 00 00 00 07
    00 00 00 12 00 00 00 00 00 00 00 00
    00 00 00 00 00 00 00 02 00 00 00 01
    12 34 A5 01 02 03
R1 input1,R2=0x2000,R3=36,R4=64; M64 R0=0x30 trap 80000000 BE; E64 R9=0x30 trap 40000000 LE (00 00 00 40). Result R1=42, status0 in respective register. Decode logical fields 4660,165,66051. Candidate native eight-byte layouts from earlier studies: Magna 12 34 A5 00 00 01 02 03; E64 illustrative reuse of E32 scalar storage layout 34 12 A5 00 03 02 01 00, not frozen G2 aggregate ABI. Explicit field decode, not memcpy to native record. Bytes 42..63 unchanged. Caller with capacity40 returns transport6/R1=0 and unchanged buffer; denied object with valid handle returns transport0/R1=24/service status2, body empty. Invalid handle returns transport3, buffer unchanged. Invalid reserved header returns transport1. All these are separate cases with initial request restored. C1 local broker copies at least 36+42=78 logical bytes across user boundary (not measured); separate PARTES IPC reference 156 bytes includes second pair of copies; not a speed comparison. No generated executable, service run or performance measurement.
