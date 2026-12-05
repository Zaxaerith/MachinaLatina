# ARCHIVVM A1 — Root publication and crash recovery
> Phase LXI · DRAFT / NOT CANON. Paper crash model under DISCVS B1 assumptions; no actual disk test, journal, backup, recovery utility or production guarantees.

## Commit
Single serialized writer; no access while mounting or mutating. Select highest structurally valid current root. Validate new file size and full requested write, choose lowest contiguous free extent large enough outside union of all retained valid roots (empty file needs no extent). Compute new complete file bytes in memory, zero pad. No overwrites of live data. With generation g and slot s, target other slot t=1-s, generation g+1:
1. WRITE all new data blocks; FLUSH.
2. WRITE metadata block 2+t with new generation, updated extent and all unchanged entries; FLUSH.
3. WRITE root block t with g+1, matching metadata pointer and same volume ID; FLUSH.
4. Only after final successful flush acknowledge durable commit. Previous active root and its data remain; older target root is superseded. Reconstruct allocation from matching roots. A previous generation is a recovery root, not a promised user snapshot: its metadata can be overwritten in a later transaction before publication. Orphan data from abandoned staging is not allocated once unreachable. Do not erase old blocks as part of commit; future reuse overwrites complete blocks. No secure deletion guarantee.

## Mount
Read both roots and their metadata under exclusive access. Root syntax, slot parity and same volume ID required for nonblank roots; reject malformed roots or conflicting volume IDs, I/O errors and equal or nonadjacent generations when both root headers nonblank. For the highest header, require matching valid metadata and complete structural validation; do NOT silently roll back a damaged highest root. For lower header, metadata may have matching generation (validate and retain) or generation exactly highest+1, same volume, valid structure (staged next generation, not published; ignore it). Any other mismatch => refuse mount. If blank lower slot, ignore its metadata (first commit may have staged there). No scan for arbitrary roots or inference from orphan bytes. For two matching generations verify cross-generation extent rules. Read/validate referenced blocks and zero tails; B1 excludes silent corruption; no claim that structural checks detect arbitrary damage. Choose highest published valid generation; only matching valid roots reserve data. If highest root header exists but corresponding metadata invalid, fail closed. Recovery is deterministic in the B1 failure model, not repair of damaged media.

## Worked append
Initial /ACTA g1 length 11 block4. Append two bytes 0D 0A (CVL canonical CR LF) at offset 11. New length 13. New block5 stores original 11 octets plus CR LF, then 499 zeros. Write/flush block5; write/flush metadata3 g2 with same file ID 2, parent/name, length13 first5 count1; publish root1 g2 and flush. Old root0 g1 still matches metadata2, block4 retained; free blocks=58 after commit. New file ends in CR LF, not a different document identity. A later overwrite to same length g3 chooses block6 while blocks4/5 are reserved. After g3 publish, root0 g3 and root1 g2 retain blocks6/5; block4 becomes reusable. Unpublished data may remain physically readable by privileged raw access; allocator does not expose it as file content.
| Crash point | Published file after mount |
|---|---|
|Before any writes|g1 length11|
|During data writes or after data flush|g1 length11|
|During metadata write or after metadata flush|g1 length11|
|During root write or before final flush completes|g1 or g2, depending whether whole new root persisted|
|After final successful flush|g2 length13|
Because prerequisites are durable before root write, any recovered g2 has complete metadata and data. Lost acknowledgement can leave a committed file; a retry of an append is not automatically idempotent. No automatic replay of uncertain writes. To illustrate use same block content and length check before a human/app chooses next operation; not a distributed transaction protocol.

## Future
A log-based DIARIVM alternative could write intent/redo records and durable commit markers with explicit replay rules; not defined here. Persistent snapshots need durable retained-root references and allocation lifetime rules, not merely alternating roots. STEMMA immutable objects, NODVS revisions and CVSTOS grants remain higher-layer identities; a disk generation is not a source revision, signature, ACL or backup. Native storage quotas, multi-volume mapping, larger extent trees, COS filenames, block integrity and redundant recovery need later profiles.
