# TESSELLA × LVMEN — Heterogeneous Chiplet and Optical Transport Paper Fixture

> Phase LXXIII · DRAFT / NOT CANON · 2026-12-22. Exact byte-level paper fixture connecting `ELAPHROS E64` (little-endian), `TESSELLA I1` (32-byte big-endian wire flits with Castagnoli CRC-32C), `Nova Memoria R1` ownership tickets, and Phase XLI `LVMEN Photonic R1` bounded matrix-vector verification. No executed silicon, driver, or runtime claimed.

## 1. Scenario Overview

A heterogeneous `Nova Memoria / TESSELLA` package contains:
- **DIE 1 (`ELAPHROS E64`, little-endian):** Host control chiplet holding `Nova Memoria` object `42`, generation `7` (length 12 octets of packed `LVMEN Photonic R1` input data).
- **DIE 4 (`LVMEN` optical engine):** Calibrated photonic linear algebra chiplet implementing the Phase XLI `LVMEN-photonic-R1.md` contract (`2×2` matrix `W` times `2×1` vector `x`, signed `i16/4096` fixed-point inputs, signed `i32/4096` outputs).

Before transmitting, the `ELAPHROS E64` host explicitly serializes its little-endian numeric values into big-endian external `LVMEN R1` codes:
- `W = [[2048, 2048], [4096, -4096]]` (decoded `[[0.5, 0.5], [1.0, -1.0]]`) → `08 00 08 00 10 00 F0 00` (8 bytes)
- `x = [2048, 1024]` (decoded `[0.5, 0.25]`) → `08 00 04 00` (4 bytes)
- Prefixed with 8-byte broker ticket (`ObjID = 42 = 0x0000002A`, `Gen = 7 = 0x00000007`), total payload = **20 bytes exact**, fitting in a single `TESSELLA I1` flit.

The `Nova Memoria` broker revokes DIE 1's host mapping for Object 42 Gen 7 and transitions it to `DEVICE_READ` before DIE 1 emits the flit on `VC0` (decrementing DIE 1's `VC0` credit counter from `4` to `3`).

## 2. Exact 32-Byte Flit Hex Traces (Castagnoli CRC-32C Verified)

### Flit 1 — Request (`DATA_WRITE`, DIE 1 → DIE 4, `VC0`, `seq=1`, `EOP=1`, `len=20`)
- Header (8 B): `71 01 01 04 00 01 80 14`
- Payload (20 B): `00 00 00 2A 00 00 00 07 08 00 08 00 10 00 F0 00 08 00 04 00`
- CRC-32C (4 B): `35 2B 73 19`
- Full 32-byte flit:
  ```text
  71 01 01 04 00 01 80 14
  00 00 00 2A 00 00 00 07
  08 00 08 00 10 00 F0 00
  08 00 04 00 35 2B 73 19
  ```

### Flit 2 — Credit Return (`CREDIT_RETURN`, DIE 4 → DIE 1, `VC0`, `+1` credit)
Once DIE 4 validates `CRC32C = 0x352B7319` and consumes Flit 1 from its `VC0` ingress buffer, it returns 1 credit for `VC0` (restoring DIE 1's `VC0` credits to `4`):
- Header (8 B): `71 04 04 01 00 00 00 01`
- Payload (20 B): 20 zero bytes
- CRC-32C (4 B): `A4 E5 49 B6`
- Full 32-byte flit:
  ```text
  71 04 04 01 00 00 00 01
  00 00 00 00 00 00 00 00
  00 00 00 00 00 00 00 00
  00 00 00 00 A4 E5 49 B6
  ```

### Flit 3 — Staged Candidate Response (`DATA_READ_RESP`, DIE 4 → DIE 1, `VC1`, `seq=1`, `EOP=1`, `len=20`)
DIE 4 produces the Phase XLI candidate fixed-point readings `[1537, 1022]` (`0x00000601`, `0x000003FE`) with status `0x00000000` (staged OK):
- Header (8 B): `71 03 04 01 10 01 80 14`
- Payload (20 B): `00 00 00 2A 00 00 00 07 00 00 00 00 00 00 06 01 00 00 03 FE`
- CRC-32C (4 B): `98 63 5E 54`
- Full 32-byte flit:
  ```text
  71 03 04 01 10 01 80 14
  00 00 00 2A 00 00 00 07
  00 00 00 00 00 00 06 01
  00 00 03 FE 98 63 5E 54
  ```

## 3. Independent Digital Verification and Ownership Publication

1. **Exact Digital Reference:** Computing in signed 64-bit integers without intermediate rounding yields exact reference codes `[1536, 1024]` (`[0.375, 0.25]`).
2. **Tolerance Audit:** Candidate readings `[1537, 1022]` exhibit absolute errors `[1/4096, 2/4096]`.
   - Under declared tolerance `2/4096`: **PASS** → `Nova Memoria` transitions Object 42 to `READY`, host `ACQUIRE` advances to `HOST` **Generation 8**, and old Generation 7 tickets become permanently invalid.
   - Under declared tolerance `1/4096`: **FAIL** on row 1 (`2/4096 > 1/4096`) → entire candidate output is rejected; no partial row 0 publication is permitted.
3. **Link Failure Branch:** If Flit 3 suffers >3 consecutive CRC-32C failures across the interposer (or across an extended `LVMEN L1` rack link), the broker marks the output allocation `INVALID` and quarantines backing storage until device drains complete.

## 4. Verification Summary

All byte lengths (32 B flits, 20 B payloads), Castagnoli CRC-32C checksums (`352B7319`, `A4E549B6`, `98635E54`), reference arithmetic (`[1536, 1024]`), and error bounds (`[1/4096, 2/4096]`) were independently checked by script prior to commit. Paper specification only.
