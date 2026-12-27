# lab-tools

A collection of small, self-contained offline HTML utilities for routine lab data checking.

All tools run entirely in the browser: no server, no external libraries, no data upload.

## Tools

### `hitom-result-tool.html` — Hi-TOM result organizer

Works with official Hi-TOM output (`result.xls` / `report.xls`, including nested `-result.tar.gz` packages).

Features:
- Unpacks nested `.tar.gz` archives purely in JavaScript (`DecompressionStream`).
- Parses the official 9-column `result.xls` format and per-well `report.xls` (GBK auto-detected, exported as UTF-8).
- Configurable gene exclusion list (default placeholder: `GeneA, GeneB, GeneC`).
- **Mandatory** reference-sequence verification: a FASTA reference file must be loaded before final output can be generated; gene IDs are matched after name normalization, and WT consensus sequences are checked against the reference.
- Interactive filtering by well, gene, or non-WT edited clones.
- Exports dated final `result.xls` and `report.xls` without altering the official column structure.

Usage: open `hitom-result-tool.html` in a modern browser (Edge / Chrome), drop in the result package, load a reference FASTA file, then generate and download the final tables.

---

Author: Solace
