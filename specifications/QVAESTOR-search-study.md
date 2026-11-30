# QVAESTOR — Bounded multilingual search study
> Phase LI · DRAFT / NOT CANON. A small exact-match paper model, not a crawler, search API, ranking product or new COS allocation.

## Index boundary
Input is a finite authorized snapshot of validated NODVS documents in one declared COS registry release, identified by externally established authority, resource and actual nonzero revision. Each logical identity occurs once; reject conflicting contents. Index known title, heading and paragraph text, not opaque attachments or executable data. Preserve original record IDs and zero-based CID positions. No automatic following of links, fetching private documents, Unicode mapping, normalization or case folding. For an actual service, check visibility at query and delivery, remove inaccessible entries from responses and snippets, and isolate caches by access context. Snapshot availability is not a perpetual access grant.

## Paper exact search
Query is a nonempty declared CID sequence, at most 64 CIDs. A match is an exact contiguous subsequence within one text record; overlaps count, no crossing record boundaries. Score each document by 3 times title match count + 2 times heading match count + paragraph match count. Return only positive scores, descending; tie by authority, resource, revision ascending. Return record and CID spans from the actual indexed edition. Bounds: at most 100 documents and 100000 total CIDs in this illustrative subset; exceed limit => error, no claimed partial completeness. This scoring is only a worked example, not an optimal ranking algorithm or search standard.

Fixture (same declared legacy mapping, sandbox registry as appropriate; symbolic document identities all authority 1):
- resource 10 revision 1: title record 1 SALVE, paragraph record 2 SALVE ΛΟΓΟΣ.
- resource 20 revision 2: title record 1 ΛΟΓΟΣ, paragraph record 2 SALVE.
- resource 30 revision 1: title record 1 ACTA, paragraph record 2 ΛΟΓΟΣ ΛΟΓΟΣ.

For ΛΟΓΟΣ, scores are 1, 3, 2 respectively; rank 20, 30, 10. Resource 10 paragraph match starts at CID 6, length 5; resource 30 paragraph matches at 0 and 6, length 5 each. For SALVE, scores 4, 1, 0; rank 10, 20. Latin A CID 010041 differs from Greek Α CID 010080. A search for A cannot match Greek Alpha merely because it looks the same.

## Future discovery
Language-dependent tokenization, inflection, transliteration and accent-insensitive queries may expand searches as explicit modes, preserving original spans. A future Greek morphology tool may relate λόγος and λόγου; do not claim exact search does so. Chinese segmentation, Arabic shaping/search, bidirectional display and other scripts need separate language-aware work. Cross-language semantic ranking may supplement, not silently redefine exact matching. Relevance, recency, popularity, source credibility and commercial placement are different signals; distinguish sponsored entries.
A MENTIS answer pins retrieved editions in evidence records, marks unavailable sources and distinguishes generated claims from source support. Search results are not proof of fact, authenticated origin or scientific validity. No secure directory, public crawler protocol, tokenizer, complete registry, embedding model or implementation introduced.
