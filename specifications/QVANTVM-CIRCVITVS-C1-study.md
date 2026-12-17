# QVANTVM — CIRCVITVS C1 portable circuit image
> Phase LXXII · DRAFT. Exact byte layout for Q1 ideal input; no executable code, OS syscall or physical pulse program. All multibyte integers BE independent of host ISA.
24-byte header: offset0 magic exact octets 51 56 43 31 (display QVC1, not a CVL text field); offset4 u16 version=1; offset6 u16 profile=1 Q1; offset8 u16 qubit count n=1..8; offset10 u16 gate count g=0..32; offset12 u32 flags=0; offset16 u32 payload length=4*g; offset20 u32 reserved=0. Total24+4g, max152 bytes. No trailing bytes. Gate record 4 octets: opcode,target,control,reserved. Opcode 01 X,02 Z,03 H,04 S,05 CX; target 0..n-1; control FF for single-qubit gate, valid distinct index for CX; reserved00. Reject malformed, unknown, noncanonical fields before scheduling. Implicit terminal all-qubit measurement interpretation; no measurement opcode. Exact circuit description can feed ideal evaluator or independently selected physical backend through adapter; file does not choose hardware, authorization, shots or calibration. No actual artifact generated.
Bell image (32 bytes):
51 56 43 31 00 01 00 01 00 02 00 02
00 00 00 00 00 00 00 08 00 00 00 00
03 00 FF 00 05 01 00 00
GHZ image same version/profile, n3,g3,payload12, gates 03 00 FF 00 / 05 01 00 00 / 05 02 00 00; total36. Reject CX same index or n0, unsupported opcode or appended data. No real digest or trust signature. FASCICVLVS artifact identity and rights remain separate. No extension to existing X2/Y2 loader.
