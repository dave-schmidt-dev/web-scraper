# Invariants — Web Scraper Collection

The root README describes schedule-extraction and visualization tools. Their tracked implementation files are currently deleted in the owner working tree; this charter neither restores them nor qualifies other untracked material. Area mapping must be extended when an implementation is accepted.

Charter adoption records required behavior; it does not certify runtime compliance.

### INV-1 — Documented extraction and schedule results retain their source meaning
area: ["README.md"]
gate_test: manual: compare sanitized source fields with any accepted extractor and generated schedule, preserving class numbers, dates and meeting times; current implementation and automated coverage are unavailable
threshold: 3
rationale: Documentation must not turn missing fields or generated rankings into live registration, availability or benefit-eligibility claims.

### INV-2 — Collected data remains scoped and private where required
area: ["README.md", ".gitignore"]
gate_test: manual: review accepted inputs, outputs and effective exclusions before adding or publishing collected data; automated privacy coverage is not implemented
threshold: 3
rationale: A scraping portfolio is not authorization to publish credentials, private account data or personal course records.

### INV-3 — Accepted scraping and optimization runners expose blocking progress
area: ["README.md"]
gate_test: manual: map this contract to accepted runner files and verify visible browser/search progress, bounded waits and terminal errors; current runner mapping and automated coverage are unavailable
threshold: 3
rationale: Future or restored network and combinatorial work must remain observable; no current runtime compliance is asserted.
