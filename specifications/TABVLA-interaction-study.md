# TABVLA — Candidate workspace and interaction study
> Phase XLVIII · DRAFT / NOT CANON. Paper semantics only, no serialized event protocol, native API, compositor, font engine, accessibility API or implementation.

## 1. Separate layers
Input device -> trusted event routing -> application/document model -> text/geometry layout -> authorized surfaces -> presentation. A document revision and a window surface are independent. Window ID and surface ID are local names, not transferable authority. Input mode selects newly typed identities; it does not change stored source. IMAGO has no text parser or windowing protocol. FIGVRA is a distinct raster profile.

## 2. Small opaque window example (1986 candidate)
Use integer pixel coordinates, origin upper left; rectangle extents half-open. A 640×480 INDEX4 frame occupies 153600 octets at stride 320. Each IMAGO transfer requires matching formats and palettes. Suppose A covers [20,220)×[40,160), and B above it covers [120,300)×[80,200). Repaint A's visible region only:
- [20,220)×[40,80)
- [20,120)×[80,160)
Visible A area = 8000 + 8000 = 16000 pixels; total A area = 24000, obscured = 8000. At 4 bits/pixel the visible regions contain 8000 packed octets if stored tightly, excluding stride/metadata. The actual framebuffer is still 153600 octets. For an opaque composition, a host may fill or transfer the two clipped rectangles from authorized sources; IMAGO does not calculate occlusion. No alpha, text masks, atomic scanout or tearing guarantee. Repainting after move/close needs retained or regenerated underlying content. Palette conflicts require a later conversion policy.

A pointer at (150,100) is within both rectangles; route to the topmost eligible B, not both. At (220,100) A is excluded by its half-open right edge. These are geometric examples, not an event ABI. Trusted system dialogs may override ordinary routing. Pointer capture, keyboard focus, multi-touch and accessibility dispatch are open; focus cannot grant file rights.

## 3. Text handling case
CVL-68 candidate λόγος uses AA AE B8 A2 AE 98: six octets, five base letters. Proposed visual cursor stops before/after each base-plus-mark cluster, six boundary positions including start/end. Editorial offsets 0,1,3,4,5,6; B8 follows AE. An explicit mark-editing mode may access the internal boundary separately. No universal normalization, final sigma rewrite, or modern Unicode mapping is inferred. Unsupported sequences must be diagnosed or preserved, not silently modified. Latin A (41) and Greek Α (80) stay distinct. Later COS editing requires its own script-aware segmentation profile, not this small CVL example.

## 4. Trusted document selection (CVSTOS)
A trusted chooser displays the document identity, revision and requested read scope. In existing CVSTOS I fixture, object 42 revision 3 grants process-local handle 9; offset 6 count 5 returns Greek bytes. Cancel returns no grant; a lookalike window cannot create one. Revocation checks at delivery boundary; already delivered bytes cannot be recalled. No write, enumeration or network rights implied. A visible permission badge is evidence only if trusted UI actually binds it to verified broker state. No secure-attention mechanism is defined.

## 5. Later accessibility and composition
Propose semantic controls (role, accessible name, state, action and focus relation) separately from raster output; localized labels and icon artwork are not identity. Later scale-aware layout, clipboard format negotiation, drag/drop, multiwindow, transparent composition, font metrics, bidirectional text, input event security, surface ownership, fences, device isolation and cross-process object transfer require independent contracts. No full event grammar or new IMAGO opcode introduced.
