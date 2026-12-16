# SPATIVM V1 — Small vector exchange snapshot
> Phase LXV · DRAFT / NOT CANON. Immutable bounded vector exchange, not database implementation, index, transactions or topology-sharing graph.
All multibyte integers big-endian; signed coordinates two's complement. Exact 24-byte header: magic D7 53 50 01, version u16=1, flags u16=0, frame ID u32 nonzero, object count u32 1..256, total length u32, reserved u32=0. External trusted frame definition per TOPOS T1, no embedded CRS or text. Records sorted ascending unique nonzero u32 feature ID: ID u32, kind u8 (1 point,2 polyline,3 polygon), reserved u8=0, vertex count u16, record length u32=12+8*n, then n pairs x,y signed32 mm. Point n=1, other shapes follow T1. Whole snapshot validates before exposure, exact lengths, no trailing bytes, no geometry repair. Max total 24+256*(12+256*8)=527384 octets; no attributes, spatial index, CRS transformation or edit format. Feature IDs scoped to snapshot, not persistent global ID; a future dataset/revision contract may preserve them explicitly. Bounding boxes derived, inclusive intersection is candidate filter only, not precise intersection. No R-tree assignment; potential later spatial database uses typed attributes, index, transaction and NODVS/LIGAMEN references with distinct version identity. A1 16 KiB file cap may reject large V1 files.
Fixture frame1, two records: point ID1 (3000,2000), polygon ID2 [(0,0),(6000,0),(6000,4000),(0,4000)]. Header count2, total88=24+20+44. Header hex:
 D7 53 50 01 00 01 00 00 00 00 00 01 00 00 00 02 00 00 00 58 00 00 00 00
Point:
 00 00 00 01 01 00 00 01 00 00 00 14 00 00 0B B8 00 00 07 D0
Polygon header:
 00 00 00 02 03 00 00 04 00 00 00 2C
Then four pairs, using 6000=00001770 and 4000=00000FA0. Point is interior. Both objects pass inclusive bbox query [2500,3500]×[1500,2500]. No actual serialization or database execution.
