# TESSELLA I1 — Package-Level Die-to-Die Interconnect Study

> Phase LXXIII · DRAFT / NOT CANON · 2026-12-22. Bounded logical die-to-die (D2D) transport profile for 2.5D/3D chiplet packages (`INTERPOSITVS`). No physical SERDES/PHY circuit, bump pitch standard, cache-coherence protocol, hardware implementation, or CI.

## 1. Architectural Scope and Isolation Principle

`TESSELLA I1` allows heterogeneous chiplets — such as `Nova Magna M64` (big-endian), `ELAPHROS E64` (little-endian), `PRISMA MATRICES`, `Sextaria` scientific engines, `MEMORIA STRATIFICATA` controllers, and `LVMEN` optical engines — to exchange bounded byte payloads inside a single package without requiring a shared ISA, identical native endianness, or universal hardware cache coherence.

- **No raw physical DMA:** A `TESSELLA I1` flit carries external big-endian wire fields and bounded payload slices associated with a `Nova Memoria R1` brokered object ID and generation ticket. Receiving a flit never grants authority over unmapped host memory.
- **Endianness discipline:** All multi-byte header and trailer fields on the wire are big-endian. Native structures from `ELAPHROS E64` must be explicitly serialized to the declared external schema before transmission.

## 2. Fixed 32-Byte Transport Flit (`FASCIA`)

Every transmission unit on a `TESSELLA I1` link is exactly **32 octets (256 bits)**: 8-byte header + 20-byte payload + 4-byte Castagnoli CRC-32C trailer.

| Offset | Size | Field | Definition |
| --- | ---: | --- | --- |
| 0 | 1 B | `MAGIC_VER` | Exact byte `0x71` (high nibble `7` = TESSELLA family, low nibble `1` = I1). |
| 1 | 1 B | `OP` | `0x01` `DATA_WRITE`, `0x02` `DATA_READ_REQ`, `0x03` `DATA_READ_RESP`, `0x04` `CREDIT_RETURN`, `0x05` `FENCE_ACK`, `0x06` `FAULT_QUARANTINE`. |
| 2 | 1 B | `SRC_DIE` | Source chiplet identifier `0..15` (upper 4 bits must be `0`). |
| 3 | 1 B | `DST_DIE` | Destination chiplet identifier `0..15` (upper 4 bits must be `0`). |
| 4 | 2 B | `CHANNEL_SEQ` | Big-endian `u16`: bits 15..12 = Virtual Channel `VC` (`0..3`), bits 11..0 = monotonic sequence `0..4095`. |
| 6 | 2 B | `FLAGS_ARG` | Big-endian `u16`: for data ops, bit 15 = `EOP` (end of packet), bits 14..8 = reserved `0`, bits 7..0 = valid payload length `0..20`. For `CREDIT_RETURN`, bits 15..8 = `0`, bits 7..0 = returned credit count `1..64`. |
| 8 | 20 B | `PAYLOAD` | External-order data bytes; unused trailing bytes beyond valid length must be zero-padded. |
| 28 | 4 B | `CRC32C` | Big-endian `u32` Castagnoli CRC-32C (polynomial `0x1EDC6F41`, reflected `0x82F63B78`, init `0xFFFFFFFF`, final XOR `0xFFFFFFFF`) computed over bytes `0..27`. |

Malformed magic/version, nonzero reserved bits, out-of-range length (`>20`), or CRC-32C mismatch must be rejected before payload consumption.

## 3. Credit-Based Flow Control (`FIDVCIA`) and Deadlock Avoidance

1. **Virtual Channel Separation:** `VC0` carries requests (`DATA_WRITE`, `DATA_READ_REQ`); `VC1` carries responses (`DATA_READ_RESP`, `FENCE_ACK`); `VC2` is reserved for broker/quarantine control (`FAULT_QUARANTINE`); `VC3` is reserved for future extensions. Requests may never block responses on the same physical link buffer, preventing request-response cyclic deadlock.
2. **Explicit Credits:** Each receiver initializes per-VC credit counters (`1..64` flit slots). A sender decrements its local credit counter by 1 on transmitting a data flit and must stall when credits reach 0 until a `CREDIT_RETURN` flit replenishes the matching VC.
3. **Bounded Retry and Quarantine:** On a transient CRC-32C error, the receiver drops the corrupted flit and requests link-level replay from the sender's retry buffer up to $K_{\max} = 3$ attempts. If errors persist beyond $K_{\max}$ or a chiplet stops responding before timeout, the link controller emits `FAULT_QUARANTINE` to the `Nova Memoria` broker, which transitions affected allocations to `INVALID` and quarantines backing storage per `Nova-Memoria-R1.md`.

## 4. Relationship to Hardware Coherence

`TESSELLA I1` is deliberately non-coherent. A future `TESSELLA C2` profile may investigate directory-based coherence between homogeneous `Nova Magna` or homogeneous `ELAPHROS E64` compute chiplets (preserving `SC-R1` / `SC-E1` memory models), but heterogeneous accelerator and optical chiplets remain governed by explicit ownership handoff.
