# ARCHIVVM A1 — Small copy-on-write volume
> Phase LXI · DRAFT / REVIEW CANDIDATE / NOT CANON. B1 paper volume, not a complete ORDO-N filesystem or implemented format. All numeric disk fields unsigned big-endian, independent of CPU endian. Fixed bytes are not encoded text.

## Geometry and roots
Block 0 and 1: root records. Blocks 2 and 3: corresponding metadata tables. Blocks 4..63: 60 data blocks (30 KiB). No allocation bitmap on disk; compute used set from extents of retained valid roots. A1 has only seven explicit objects plus implicit root directory ID 1. No links, sparse files, compression, permissions on disk, timestamps, directory indexing, online formatting, deletion, creation, rename, mounts or persistent named snapshots. Offline fixture supplies initial tree; file IDs nonzero unique u32, >=2, stable for volume lifetime. Volume ID nonzero u64 supplied at format, not a cryptographic identity or global collision guarantee.

Each root record occupies one 512-octet block:
| Offset | Bytes | Field |
|---:|---:|---|
|0|4|magic D7 41 52 01|
|4|2|version 1|
|6|2|block size 512|
|8|4|block count 64|
|12|8|volume ID|
|20|8|generation g, nonzero|
|28|2|metadata block 2 + slot|
|30|482|zero|
Slot = (g-1) mod 2. Blank root all zero. Initial fixture root 0 generation 1, root 1 blank. No generation wrap; refuse further mutations at max u64.

Metadata block: header 64 octets: magic D7 4D 41 01 (0..3), generation u64 (4..11), volume ID u64 (12..19), count u16 (20..21), zeros (22..63). Then seven 64-octet entries; first count used, remainder entirely zero. Entries in ascending ID. Entry layout:
| Offset | Bytes | Field |
|---:|---:|---|
|0|1|kind 1 regular, 2 directory|
|1|1|name length 1..31|
|2|2|zero|
|4|4|object ID|
|8|4|parent ID|
|12|4|file length in octets|
|16|2|first data block|
|18|2|extent block count|
|20|31|exact CVL-68/RC1-L name bytes then zero padding|
|51|13|zero|
Names follow ORDO-N I/R1: uppercase classical letters (41..57 hex), digits, underscore, period using CVL ledger; not ASCII for the letters. Reject dot, dot-dot, duplicates under same parent, bad parent, cycles, paths >255 octets. All parents directory or implicit root; directory entries have length/first/count zero. For empty file all three zero. Nonempty file length <=16384, count=ceil(length/512), first>=4 and first+count<=64. All extents within one generation disjoint. Tail bytes after EOF zero. Entire metadata validates before exposure. File content is opaque octets, no implicit codec or terminator. Allocation union includes both retained matching generations; identical/overlapping extent ranges across generations allowed only for unchanged entries (same object ID, length, first/count), otherwise reject. For A1 mutation unchanged entries identical; changed file gets fully disjoint new extent. No arbitrary physical allocation hint or filesystem access through raw volume IDs.

## File access and limits
Resolve ORDO-N absolute path against root then parent/name pairs. /ACTA bytes 2F 41 43 53 41. File identity = (mounted volume instance, object ID); open handle and cursor remain process-local, permissions external as in ORDO-N. The small A1 backend limit 16 KiB is stricter than ORDO-N I maximum 16 MiB; report LIMIT for capacity/contiguity refusal before writes. Only overwrite/append existing regular file, no holes; at most 4096 octets per call, zero count no mutation. Copy entire modified file to new contiguous extent even for a one-byte edit; keep original intact until root publication. No free-space reservation guarantee if fragmented or both roots retain data. Successful durable write advances handle offset only after commit acknowledged. Definite pre-admission failures leave file and offset unchanged. Uncertain I/O during commit cannot honestly return ordinary R1 all-or-nothing failure; halt affected volume service and invalidate its live handles, remount/reconcile before access. No changes to R1 syscall numbers; a future OS integration must specify recovery reporting explicitly.

## Initial fixture
Volume ID 1, g=1, metadata block 2, count=1, object ID 2 parent 1 name ACTA bytes 41 43 53 41, length 11, first 4, count 1. Block 4 begins 52 41 4B 54 45 20 8A 8E 82 8E 91, followed by 501 zero octets. Root slot1 and metadata3 zero. 59 data blocks unused. See [B1](DISCVS-B1-block-study.md), [recovery](ARCHIVVM-A1-recovery-study.md), [ORDO-N](ORDO-N-I-R1.md), [CVL](CVL-68-RC1.md).
