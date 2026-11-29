# DE IMPERIIS ET SCRINIIS (1954–2026)
## Phase XLVII · 命令行、Shell 与文件系统文明史

> DRAFT / NOT CANON · 2026-11-29. All new names, dates, shell notation and filesystem layouts are fictional candidates, not shipping products or implemented standards. This study does not modify kernel contracts, add code or restore CI. Latin technical terms are provisional.

## 1954–1978: from operator console to job decks
XXXVI operator panels address 36-bit words, not byte files. Paper and tape labels, program images and print spools are different objects. A job deck becomes a way to declare input, target, output and limits rather than a language for arbitrary process orchestration. The existing Ordo Operum P0–P2 host experiments illustrate LABOR, FONTE, EDE, LIMES and FINIS. Their modern UTF-8 control cards and OMR1 containers do not establish historical physical media formats or an in-guest OS.

## 1979–1995: three traditions emerge
Ordo Interactive can add a terminal interpreter on successors with sufficient memory and device support. Candidate IMPERIVM becomes a later ORDO-N user-space shell, organizing paths, process invocation and byte-stream tools. Slash-separated absolute paths already occur in ORDO-N I/R1; this world need not copy DOS drive letters or Unix directory conventions. R1 supports existing regular files, administrative read/write policy and local handles; no directory listing, create/delete, launch, pipes, mounts or on-disk format is specified. A 1990s interactive shell therefore requires further OS facilities.

PARTES develops the candidate MINISTER service console. A client selects a configured service endpoint and issues a typed operation. The kernel transports bounded messages; the service interprets records and enforces object access. An archive is not necessarily a directory, and a record identity is not a process handle. PARTES I/R1 bootstrap, fixed queues and synchronous calls limit the early model. Discovery, bulk data and storage remain open.

## 1996–2005: international names and network boundaries
COS encourages a later logical filename profile. Preserve original identity sequences and registry revisions, distinguish glyph clusters from identifiers, reject separator/control identities, and reject or explicitly map incompatible names when exporting to the early Latin-only path profile. No normalization policy or native disk layout is settled. For instance Latin A and Greek Α are distinct; a warning may expose code identity, never silently overwrite the other file. Network references and local paths remain separate namespaces. RETE R1 is read-only: shell notation does not introduce authenticated network mutation.

## 2006–2015: packages, revisions and mobile tools
STEMMA brings immutable MATERIA/ACTA/EDITIO objects and named heads to developers. FASCICVLVS resolves exact publisher/package identities and target requirements. Neither a display name nor a pathname grants authority. Candidate CLI tools may propose changes and build or install plans, but protected head updates, authenticated artifacts, device trust and execution remain separate. No digest suite, network mutation, installer or shell ABI is provided by this phase.

CVSTOS introduces candidate PORTA, a restricted mobile console. An application can invoke trusted ELIGE and obtain a process-local TESSERA for one immutable document revision. Opening one item does not enumerate siblings or grant write access. Device development and owner administration may have separately authorized tools; debug mode is not universal privilege. Revocation prevents future delivery, not erasure of already delivered bytes.

## 2016–2026: byte streams and typed composition
Modern IMPERIVM could retain byte filters for raw files and add explicitly typed record pipelines inspired by PARTES and SERMO. A byte stream cannot be interpreted as text without a declared codec, and a typed record cannot silently be serialized as a native memory image. A pipe does not transmit authority unless an independent policy permits it. Proposed sequential bounded pipeline evaluation is sufficient for small records; concurrency, streaming backpressure, cancellation and transactional writes require later work. This is not a claim that all three OS families share a pipe ABI.

MENTIS may explain a failed command, suggest an explicit decode, prepare a package plan or diagnose a missing target. A suggested command is not an executed action. Source access, remote login, publication, filesystem mutation and installation are independently scoped.

## Filesystem culture
Illustrative later ORDO-N tree:
    /
      SYSTEMA/       system components
      DOMVS/         user workspaces
        LVCIVS/
          CODICES/
          ACTA/
      FASCICVLI/     software packages
      TEMPVS/        temporary work
      VOLVMINA/      attached volume views

Names and placement are proposed conventions, not reserved paths or mount semantics. Early R1 permits classical-uppercase components of 1–31 bytes, total path <=255 bytes; root is not a regular file, dot/dot-dot and empty/trailing components are rejected. Later current directories, relative paths, links, creation and deletion need separate rules. The example directories are not asserted to exist in the R1 fixture.

Filename suffixes may be convenient conventions (TRF, M36, NVI have earlier research precedents, whereas MOD, RAT, SER and NOD are proposed). A suffix cannot establish file content, encoding, executable status or target compatibility. Prefer declared metadata and validated headers. Keep native disk allocation, directory/name semantics, user-facing views, archive revisions and network references distinct.

## Three access models
ORDO-N I: path resolution plus administrator-provided read/write rights checked at open; local handle and offset; no POSIX mode bits or chmod assumed.
PARTES I: bootstrap-granted endpoint plus service access table keyed by actual sender identity; schema/op/revision validation; no global service filesystem.
CVSTOS I: installation-scoped private storage and trusted document selection; revocable process-local capability, immutable revision and bounded read.
Later ACLs, group policy, delegation, audit and durable transactions are research questions, not additions to these R1 specifications.

See [command gallery](command-gallery-1970-2026.md), [shell composition study](../specifications/IMPERIVM-shell-study.md), [Ordo Operum](../specifications/ORDO-P0.md), [ORDO-N](../specifications/ORDO-N-I-R1.md), [PARTES](../specifications/PARTES-I-R1.md), [CVSTOS](../specifications/CVSTOS-I-R1.md), [developer workbench](officina-programmatorum-1954-2026.md).

Suggested XLVIII: TABVLA graphical desktop and human-computer interaction, distinct from OS kernel, storage and rendering contracts.
