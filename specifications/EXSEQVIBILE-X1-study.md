# EXSEQVIBILE X1 — Bare fixed-address image study
> Phase LVII · DRAFT / NOT CANON. Proposed exact byte envelope for only one bare M64 test profile. Not a protected executable, signed package, OS loader or actual emitted file.

## Envelope
Header exactly 32 octets, integers unsigned big-endian. Literal magic bytes are independent of source text encoding. No optional fields.
| Offset | Bytes | Meaning |
|---:|---:|---|
|0|4|magic 45 58 45 51 (editorial EXEQ)|
|4|2|version=1|
|6|2|profile=1 (local X1: M64 base R1, BARE-R1, no extensions; not global ID)|
|8|8|TEXT base|
|16|8|entry address|
|24|4|TEXT length in octets|
|28|4|reserved=0|
|32|length|linked TEXT bytes|
Exactly one contiguous text image, no compression, trailing data, relocations, imports, data/BSS, stack metadata or signature. Base >=0x1000 and 4096-aligned; length positive, multiple of 4, <= 1 MiB. Entry aligned and within complete 4-byte span of TEXT. All arithmetic mathematical; base+length <=2^48 and <= installed physical RAM length. Loader validates exact file length, profile, reserved and bounds before modifying memory. Trusted bare fixture provides zeroed contiguous RAM, initial register state/reset policy and explicit external authorization; copy text then set PC entry. For normal X1 initial GPRs zero; the paper test harness may override R1 after load before execution to test helper. Reject unknown versions/profile, incomplete file, overflow, unaligned or outside entry. No authenticity or complete code validation by header; execution may still fault.
## Worked header
For O1 linked text base 0x1000, entry 0x1000 and 80 octets:
    45 58 45 51 00 01 00 01
    00 00 00 00 00 00 10 00
    00 00 00 00 00 00 10 00
    00 00 00 50 00 00 00 00
File length 112 octets. Payload begins 32 F0 00 07 00 00 00 00; then 24 zero padding octets and the 48 helper octets. Header and payload are paper vectors only. With installed RAM >=0x1050 (e.g. 8192 bytes), loading copies into [0x1000,0x1050). No actual binary or execution.
## Future protected profile
Separate future loader must distinguish code RX, data RW, stack guard, entry ABI, process creation, mapped virtual pages, zero fill, requested capabilities and OS termination; W xor X enforced by OS policy. M64 PROTECT-R1 supplies page/trap primitives, not full process loader or syscall ABI. Bare FIN must not be reused as user exit. FASCICVLVS manifest target must name X1 and bare runtime explicitly; package authorization/signatures independent and not defined by this envelope. Source genealogy does not authenticate executable. Dynamic linking, position independence, debug symbols, permissions, digest suite, signature and word-addressed images remain open.
