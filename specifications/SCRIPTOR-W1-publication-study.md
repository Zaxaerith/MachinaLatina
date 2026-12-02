# SCRIPTOR W1 — Conditional document publication
> Phase LVIII · REVIEW CANDIDATE / DRAFT / NOT CANON. Separate application profile over FIDES S1's required external authenticated session. W1 here is a publication profile label, not the COS W1 codec. No changes to RETE-00/R1 or NODVS-98/R1. No server, transport, cryptographic implementation or production deployment.

## Wire
All unsigned integers big-endian, no padding. One outstanding request; nonzero u32 request ID unique on each connection, reset across connections. Malformed/unknown frame, flags, unexpected response or invalid framing => close, no magic scan. No early data, multiplex, compression, upload fragments or authentication fields. Header 16 octets: magic D7 52 57 01, version u8=1, opcode u8 (01 PUBLICA, 81 RESPONSVM), flags u16=0, request ID u32, payload length u32. Max request payload 16777244 octets (28 + 16 MiB), response exactly 16 octets. Session binds realm, authority, profile and account independently. Do not accept SCRIPTOR frames on RETE R1 connection.

PUBLICA payload: target authority u64 nonzero (offset 0), resource u64 nonzero (8), expected current revision u32 in 1..FFFFFFFE (16), operation sequence u64 nonzero (20), complete NODVS document (28 onward). NODVS revision must equal expected+1, resource must match, all fields and records validated against permitted codec and installed registry. FFFF sandbox only under explicit paper fixture; no production repertoire exists here. Require full document length and no trailing bytes. New edition must preserve unknown optional records of prior edition at same ordinal position and exact bytes/ID; this is conservative lossless-edit policy, not general merge. No create resource, delete, restore head, patch or cross-authority publication in W1. Revision numbers never wrap or reuse; at max u32 a resource becomes non-writable in W1. Invalid request body closes without state change. Authority mismatch returns generic denial after syntactic validation.

RESPONSVM payload: status u16, reserved u16 zero, echoed operation sequence u64, revision u32. Status 0 COMMITTED (revision = expected+1); 1 CONFLICT (revision = head observed when decision recorded); 2 DENIED (revision=0, includes nonexistent/inaccessible resource); 3 SEQUENCE (revision=0); 4 DIFFERENT (revision=0, same last sequence but different payload bytes); 5 POLICY (revision=0, e.g. lossless rule/declared capacity). Request ID echoed in header. Client checks status/fields/operation against request; success acknowledges recorded commit, not latest head. CONFLICT reports the historical observed head, possibly stale on replay. No implicit retry or overwrite.

## Authorization, ordering and durable state
Require authenticated account with both current latest-read and publish permission for exact target resource; deny without revealing head, existence or ledger. Recheck at commit or replay delivery boundary under server serialization. Use one durable sequence ledger per (realm, authority, account), initially highwater=0. A client coordinates its own writes across devices, one logical operation in flight per account; account creation/recovery and sequence reconciliation outside W1. A new operation must have seq=highwater+1; reject lower or skipped numbers with SEQUENCE, except seq=highwater>0: compare exact previously accepted payload bytes (not frame/request ID). If identical, return recorded outcome; different => DIFFERENT. Do not execute again. Replay checks current authorization first. A sequence cannot wrap; exhausted account needs separately defined migration. No trust in caller-supplied account number.

For fresh authorized operation with valid sequence, compare expected revision against current head inside a single durable atomic transaction. If mismatch, record CONFLICT and observed head; if match, evaluate lossless policy/limits, either record POLICY or append exactly one immutable edition and update head, recording COMMITTED. Atomically persist exact accepted request payload, status/revision and new highwater together with any document/head change. Conflict and committed policy outcomes consume sequence; DENIED, SEQUENCE and DIFFERENT do not. No partial visible state on crash. If storage cannot guarantee transaction/receipt, close and do not claim definitive success/failure; retry same operation under same account and current authorization. Retain highwater and last exact payload/outcome across reconnects/restarts; older operation returns SEQUENCE, not proof whether it committed. Retain ledger for account lifetime; never reuse identity or reset counter on credential rotation. Storage may impose disclosed admission limits; must refuse new work rather than evict required ledger. No general exactly-once delivery guarantee: this is at-most-one mutation per accepted sequence given durable trusted server state, and only the last receipt is recoverable. No cross-server transaction, multi-resource batch, distributed failover protocol or clock-ordering semantics.

## Paper fixture
Authority 1, resource 42, head=3, account 17 authorized; highwater=0. A new W1-coded NODVS title-only revision 4 using sandbox FFFF has 45 octets:
    D7 4E 44 01 01 00 FF FF 00 00 00 00 00 00 00 2A
    00 00 00 04 00 00 00 2D 00 01 00 00
    01 01 00 00 00 00 00 01 00 00 00 05
    52 41 4B 54 45
Title SALVE; old fixture contains no unknown optional records. Request ID 1, operation seq 1, payload length 73 (0x49), frame length 89:
    D7 52 57 01 01 01 00 00 00 00 00 01 00 00 00 49
    00 00 00 00 00 00 00 01
    00 00 00 00 00 00 00 2A
    00 00 00 03
    00 00 00 00 00 00 00 01
    [45 octets above]
Success response 32 octets:
    D7 52 57 01 01 81 00 00 00 00 00 01 00 00 00 10
    00 00 00 00 00 00 00 00 00 00 00 01 00 00 00 04
If response lost, exact retry on new authenticated connection returns same recorded outcome without revision 5. Account 18 authorized, own seq 1, expected 3, different valid proposed revision 4 -> CONFLICT observed head 4, no append. Account 17 seq 2 expected 4, valid revision 5 -> COMMITTED if permission remains and policy passes. Revocation before commit/delivery denies; previous commits remain. Reader can use existing RETE FETCH revision 3 or 4 if authorized and retained. No actual network exchange or durable storage test.
See [RETE](RETE-00-R1.md), [NODVS](NODVS-98-R1.md), [FIDES](FIDES-S1-session-study.md).
