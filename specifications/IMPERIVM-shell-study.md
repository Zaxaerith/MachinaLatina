# IMPERIVM — Candidate command composition study
> Phase XLVII · DRAFT / NOT CANON. A bounded 2026-era paper notation; not a historical shell release, grammar for all system utilities, parser, terminal protocol, process ABI or filesystem implementation.

## 1. Read-only paper subset
One line, one or more stages separated by space-delimited |. No expansion, globbing, variables, substitution, redirects, quoting, implicit external command lookup or hidden I/O. Tokens are editorial uppercase Latin spellings. For the fixture, paths use the exact ORDO-N I/R1 absolute-path rules. Service and object aliases are supplied by a trusted fixture environment, not executable strings. Decimal integers unsigned; hex output is display only. Full lexical encoding and escaping remain open. A stage must match input/output type before any stage executes. First stage must be a source; later stages must accept the preceding type; final stage must be OSTENDE. The entire invocation has an illustrative cumulative input budget of 4096 octets, not a per-kernel-call guarantee. If over limit, fail without display of partial result.

| Stage | Input | Output | Meaning |
| --- | --- | --- | --- |
| LEGE path | none | OCTETI | read one existing authorized regular file, bounded by budget |
| DECODIFICA CVL68 | OCTETI | TEXTVS_CVL | strict declared CVL-68/RC1-L decode to code identities |
| HEX | OCTETI | TEXTVS_DISPLAY | format each octet as two hex digits separated by spaces |
| OSTENDE | text or record scalar/record | display | render result, no write or publish |

LEGE uses APERIRE mode 1, repeated bounded LEGERE, CLAVDERE; detect EOF or read beyond budget via an additional bounded read. Return all bytes or error; close handle on success/failure. No guarantee of file snapshot under a future concurrently mutable store. DECODIFICA checks declared codec, rejects invalid input, does not normalize or replace characters. OSTENDE renders text without treating controls as executable terminal commands; rendering policy for controls and combining marks is separate. No claim that a shell process/terminal exists under R1.

## 2. Worked ORDO-N fixture
Existing /ACTA contains 11 octets 52 41 4B 54 45 20 8A 8E 82 8E 91, declared CVL-68/RC1-L in the fixture. The user has read access.

    LEGE /ACTA | DECODIFICA CVL68 | OSTENDE
    SALVE ΛΟΓΟΣ

    LEGE /ACTA | HEX | OSTENDE
    52 41 4B 54 45 20 8A 8E 82 8E 91

Wrong-stage example: LEGE /ACTA | DECODIFICA CVL68 | HEX | OSTENDE is rejected before file access: HEX expects OCTETI, not decoded text. A missing grant returns DENIED, no partial display. No output format is claimed to be a byte-exact reserialization of rendered text.

## 3. MINISTER typed extension study (different host)
    PETE SPECIMINA 2 1 | CAMPO NVMERVS | OSTENDE

PETE is a candidate console source operation, not CVSTOS PETE or kernel MITTE syntax. SPECIMINA resolves to a bootstrap-granted endpoint of the [PARTES record service](PARTES-record-service-R1.md), object 2 revision 1. Client request body is 12 octets; reply success body 18 octets including 6 record octets 12 34 A5 01 02 03. Decode using schema 1/revision 1/op 1. CAMPO selects a declared field, produces NAT24 66051; OSTENDE formats it in decimal. Transport error, service status and schema errors abort composition distinctly. This pipeline can be evaluated in a single client with sequential pure stages; no process spawning, pipe syscall, endpoint transfer or cross-server call is required or claimed. Real console/terminal and client wrapper remain unimplemented.

## 4. PORTA capability study (different host)
    ELIGE DOCUMENTVM
    [trusted chooser selects object 42, revision 3]
    TESSERA 9
    LEGE 9 EX 6 LONGITVDO 5 | DECODIFICA CVL68 | OSTENDE
    ΛΟΓΟΣ

The display uses the [CVSTOS I fixture](CVSTOS-I-R1.md), including process-local handle 9, valid grant and declared codec. LEGE is a different host adapter, invoking LEGERE(handle,offset,count,destination). ELIGE launches the trusted picker, not a file search; cancellation yields no handle. A different process cannot use 9 as authority. Revocation before delivery causes error; after delivery the data cannot be recalled. No directory enumeration, writes, root bypass or grant transfer.

## 5. Later command vocabulary, not grammar
INDICA (list), LOCVS (current location), INTRA (change directory), EXSEQVERE (run), EXEMPLA (copy), MOVE (move), DELE (delete), PERMITTE (propose grant), REVOCATIO (revoke via trusted policy), STEMMA (revision tooling), FASCICVLVS (package tooling), MENTIS (assistant). These need later system interfaces. A command name alone is neither consent nor authority. Mutating multi-stage commands, shell scripts, environment variables, pipe concurrency, escape sequences, signals, terminal security, globbing, remote transport, executable resolution and native filesystem formats are not specified.
