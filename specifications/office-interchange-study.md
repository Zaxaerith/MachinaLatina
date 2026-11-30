# Office interchange — SCRIPT / TAB / ORA / FAC
> Phase XLIX · DRAFT / NOT CANON. Four logical profile proposals, not serialized specifications, extensions, registered standards or implemented readers. Dates in names are fictional era labels. No NODVS R1 record assignments changed.

| Candidate profile | Primary model | Required preservation goal |
|---|---|---|
| SCRIPT-97 | ordered paragraphs, headings, semantic styles, inline objects | editable identities and relationships |
| TAB-98 | sheets, stable cell addresses, typed values and formula graphs | inputs, formulas, units and evaluation policy |
| ORA-99 | ordered slides, positioned objects, notes, optional transitions | editable objects, slide order and geometry |
| FAC-00 (FACSIMILE) | fixed-size pages, positioned glyph/graphic resources | fixed layout under declared rendering profile |

All share proposed metadata: format/profile revision, declared COS registry and codec, resource identity in its namespace if assigned, edition, provenance, required features and dependencies. This is a logical inventory, not a universal container or binary header. Local drafts need not have a published identity. A new published revision is assigned by the authorized host; neither file names nor application handles grant authority.

## Text and slide profiles
SCRIPT keeps semantic paragraphs and style references separately from generated line breaks. Layout needs font metrics, fallback, writing direction, script-specific shaping, units and print geometry. Unknown required objects prevent claiming full fidelity; unknown optional opaque data must be preserved for a claimed lossless round trip or editing refused. No byte encoding, style language or equation tree specified.
ORA keeps a stable slide ID independent of position in the presentation, notes independent of visible objects, and declared logical slide dimensions. Animation and speaker controls require later event profiles; embedded links do not execute content. A slide deck export to fixed pages may omit notes, transitions and editable objects; report losses explicitly.

## Fixed-page paper example
FAC proposes integer page coordinates in units of 0.01 mm, origin upper left. An A4-sized example is 21000 × 29700 units; 20 mm margins yield content rectangle [2000,19000) × [2000,27700), 170 mm × 257 mm. Positioning a text box is not itself defining glyph rasterization. Preserve positioned drawing data, required font resources or authorized outlines, text identities/reading order where available, and an explicit renderer profile. Exact layout does not imply identical device pixels or color. Font embedding requires rights. A scanned image may lack accessible text. No font format, command serialization, digital signature or print driver specified.

## NODVS export boundary
SCRIPT title/heading/paragraph maps to known NODVS R1 records only if text meets codec and registry requirements. NODVS has exactly one first TITVLVS; links refer to CIDs and must be revalidated after edits. Advanced styles and layout are not represented by the base reader. TAB workbook and ORA deck can be exported as human-readable summaries; full native data may be kept as an opaque ANNEXVM only with explicit media metadata and supported future profile; kind 0002 is merely a table family and not a normative TAB encoding. FAC may be a separate linked publication. Do not write unknown records under new presumed type IDs. Do not call an export a lossless source round trip if formulas, notes, revisions or editing semantics are discarded.

No implicit macros, executable document content, external network fetches, or grants. Links and external resources need distinct authorization. Native app installation is governed separately by FASCICVLVS and host policy. Related [NODVS](NODVS-98-R1.md), [LIGAMEN](LIGAMEN-99-R1.md), [COS](COS-97-R1.md), [TABVLARIVM](TABVLARIVM-workbook-study.md).
