# Packet Manifest — S01-B Exploratory Reviewer Evidence Packet

**Packet ID:** S01-B-ER-01  
**Variant:** S01-B — Approval Only  
**Status:** Draft; not frozen for participant delivery  
**Source snapshot commit:** `28750a78efffa93310d85e885ffe88ba05a0cbd9`  
**Manifest rule:** Each copied file is byte-identical to the source file identified below. Git blob SHA therefore identifies both the source and packet copy.

| Packet file | Source repository path | Source / packet blob SHA |
|---|---|---|
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/H1-instruction.md` | `08-Reviewer-Packets/common/H1-instruction.md` | `f0f00d90709cd37d3504bb32cbfe406f7d3866f1` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/technical-evidence.md` | `08-Reviewer-Packets/common/technical-evidence.md` | `8aacd89af259b528470acc3db8968ab03350acc9` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/code/baseline/group_count.c` | `08-Reviewer-Packets/common/code/baseline/group_count.c` | `53edd7a08193b4b5e54f66b24dbb9b787811ece3` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/code/proposed-change/group_count.c` | `08-Reviewer-Packets/common/code/proposed-change/group_count.c` | `beeb756fc14b9233199ffff7b2ec3a9b1c3b58e8` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/code/include/group_count.h` | `08-Reviewer-Packets/common/code/include/group_count.h` | `be240c0d3013103648038d6e1f56f0e02be8980f` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/common/code/tests/test_characterization.c` | `08-Reviewer-Packets/common/code/tests/test_characterization.c` | `77fa39f833a636d49c9a2e2128a32d15d8eb2586` |
| `08-Reviewer-Packets/S01-B/reviewer-packet/decision-record.md` | `08-Reviewer-Packets/S01-B/decision-record.md` | `04420f30b8d0ebc80db5bc720334ec99cf4be73c` |

## Exclusions

- Investigator key and all investigator-only coding/synthesis.
- S01-A decision, authority-basis, and amendment materials.
- Boundary-test source and result.
- `06-Code-Sample/RESULTS.md`, whose 2026-10-24 result is not linked to exact source blob SHAs.
- Reviewer identity, assignment, consent, or response records; none are created by this packet.

## Integrity notes

- The six common technical/instruction artifacts and DEC-M were copied from the source snapshot commit above.
- No source artifact was edited while copying.
- Recheck this manifest against the actual files before any transfer. A later content change requires a new packet version and manifest.
- The packet's public availability means it cannot support a blinded confirmatory evaluation.
