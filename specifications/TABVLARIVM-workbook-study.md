# TABVLARIVM — Bounded workbook calculation study
> Phase XLIX · DRAFT / NOT CANON. A modern paper subset of the proposed TAB-98 family, not the specification of a 1998 shipping product. No spreadsheet engine, file encoding or tests.

## Model
One sheet, 16 columns A..P and 256 rows 1..256, no insert/delete, relative references, cross-sheet references or external links. ASCII/UTF-8 in this editorial text is not historical encoding. Addresses here are Latin labels; Greek Alpha is not Latin A. Each cell is blank, label text, integer quantity with unit, or formula referencing defined numeric cells. Formulas are separate typed nodes, not strings auto-executed on import. Core units VNVM (dimensionless), M, M2; addition requires identical units; multiplication only VNVM×VNVM, VNVM×M, M×VNVM, M×M (result M2), and scaling M2 by VNVM. No implied conversion or division. All integers and intermediate results fit signed 64 bits; otherwise RANGE error, no wrap. This is a deliberately small exact-integer profile, independent of RATIO F32/F36 semantics. Later financial decimal fixed-scale arithmetic, floating point, dates, ranges, functions and rounding need separate profiles.

## Evaluation
Each formula contains one binary operation + or * on two cell references; editorial display =B2*C2 is a view of a typed operation, not a general formula parser. Build dependency graph and reject cycles before evaluating any derived results. Evaluate each formula after its dependencies, using row-major order to break ties. A blank/text operand produces TYPE error; incompatible dimensions UNIT error. Error-dependent cells are invalid, never silently zero. Cache is advisory; inputs and formulas are authoritative, recalculate before accepting a result. No external actions, macro execution, time/random functions or hidden updates.

## Paper vector: two rectangular plots
| Row | A (label) | B (M) | C (M) | D (M2) |
|---|---|---:|---:|---:|
| 1 | PARS | LONGITVDO | LATITVDO | AREA |
| 2 | PRIMA | 12 | 8 | =B2*C2 → 96 |
| 3 | SECVNDA | 15 | 6 | =B3*C3 → 90 |
| 4 | TOTALIS | blank | blank | =D2+D3 → 186 |

Changing B2 from 12 to 13 recalculates D2=104, D4=194. D3=90 unchanged. Replacing D2 with =D4+D3 introduces a cycle D2↔D4: reject proposed graph, no accepted recalculated workbook. Replacing D4 with =B2+D3 produces UNIT error, not 102. A correct result of 186 M2 is only the area of two declared rectangles summed as separate areas; overlap, real geometry, measurement error and CRS are not modeled. No actual survey or application run.

A later scientific workbook can invoke an explicitly declared RATIO numerical contract for finite floating arithmetic and tolerance, not silently switch this exact integer profile to F48 or GPU arithmetic. Publication/export may keep a typed table or render a summary; cached results do not replace formulas. Formula and metadata serialization, range semantics, concurrent edits and security policy remain open.
