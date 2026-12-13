# Phase 1 Interim Comparative Synthesis — BAES, NIST AI RMF 1.0, ISO/IEC 42001:2023

**Date:** 2026-11-02  
**Status:** Interim investigator synthesis; not frozen; independent second-coder verification pending.  
**Research phase:** Phase 1 — documentary reconstruction and evidence sufficiency.  
**Criterion basis:** Recovered Historical C1–C20 only.  
**Not a finding of:** conformity, certification, validity, novelty, causal effect, effectiveness, or framework superiority.

## 1. Purpose and boundary

This document consolidates the initial Phase 1 investigator-side findings across three distinct evidence domains:

1. **Axis A — Framework Text Coverage (T0–T3 / UL):** what the examined public text of each framework explicitly or indirectly addresses.
2. **Axis B — Event Evidence Sufficiency (R0–R3):** what the examined synthetic S01-A and S01-B evidence bundles support for each historical criterion.
3. **Axis C — Residual Ambiguity:** what remains unknown, what alternative interpretations remain possible, why the uncertainty matters, and what evidence would resolve it.

These axes are not combined. No composite score, weighted total, or overall framework ranking is calculated.

## 2. Source and method boundary

### BAES

The BAES mapping uses only the public repository `babak-rasti-meymandi/BAES-Public`, primarily `01_BAES_Introduction.md`, with public academic, technology, and enterprise context pages as supporting material. No confidential BAES material or private research content was accessed or reproduced.

The public BAES record examined for this synthesis described the standard as under development. Its proposed evaluation dimensions were explicitly unvalidated.

**Historical source-status note (added 2026-11-26):** This statement reflects the BAES public source set examined for this interim synthesis on 2026-11-02. BAES-Public was subsequently updated on 2026-11-26 with [a Foundation Status & Maturity Statement](https://github.com/babak-rasti-meymandi/BAES-Public/blob/main/06_BAES_Foundation_Status_and_Maturity.md) describing an established Foundation; higher-layer development and independent validation continue. The later maturity statement does not retroactively change the historical text-coverage assessment in this document. The mapping therefore records public conceptual text coverage only.

### NIST

The NIST mapping uses *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1 (2023), especially the public Core in §§5.1–5.4. The NIST Core presents GOVERN, MAP, MEASURE, and MANAGE as risk-management functions and states that its actions are not a checklist or necessarily ordered steps.

### ISO

The ISO/IEC 42001:2023 mapping is **UL — unreviewed/access-limited** for every historical criterion. The official publication records establish the standard's identity, edition, date, and organizational AI management-system scope, but the complete final-edition clause text was not examined. No clause-level mapping is inferred from an FDIS-era crosswalk or third-party reproduction.

### Scenario evidence

S01-A and S01-B are constructed research stimuli, not historical or production events. The proposed code is not attributed to a named AI model. Neither packet establishes AI observation/reasoning provenance or actual execution.

## 3. Axis A — Initial public text coverage

| Framework | Initial coverage pattern | Main direct areas | Main limits |
|---|---|---|---|
| BAES public formulation | T3: C3, C4, C11; T2: most other criteria including C18; T1: C10 | Explicit conceptual definitions for delegation, authority scope, and human decision; specific but incomplete traceability coverage | Does not prescribe complete event-level record schemas, implementation procedures, or validated performance |
| NIST AI RMF 1.0 Core | T2 for several related governance, scope, oversight, documentation, decision, and evaluation topics; T1 for indirect topics including C7; no T3 or T0 | Organizational roles, human-AI oversight, system context/scope, decision-support documentation, evaluation, monitoring, and risk/change management | The reviewed Core does not expressly establish the complete task-level authorization and provenance chain in the historical criteria |
| ISO/IEC 42001:2023 | UL for C1–C20 | Officially established organizational AIMS scope | Clause-level coverage not assessed from sufficient authorized final-edition text |

### Interpretation

The public BAES text is directly aligned in subject matter with several historical criteria concerning delegation, authority scope, human decision, and traceability. NIST AI RMF 1.0 addresses important adjacent organizational and AI-system risk-management topics. These sources have different scopes and purposes; a greater number of direct conceptual matches in this particular criterion set is not, by itself, evidence of better overall quality or superiority.

T3 for BAES means that the examined public text expressly establishes the specific mechanism or requirement asked by the criterion. It does not mean BAES supplies a validated implementation mechanism or proves that a real system complies with the concept. C18 is T2 because the public definition of traceability does not expressly establish the time-ordered chain required by that criterion.

NIST C7 is T1 after challenge review: MAP 2.2 indirectly addresses AI output use/oversight and subsequent decisions/actions, but does not expressly distinguish proposed from executed action. The rating is bounded to the reviewed AI RMF 1.0 Core; no inference is made about all NIST publications or Playbook resources.

ISO UL is an access/status limitation, not a negative coverage result.

## 4. Axis B — S01 evidence sufficiency

### S01-A

- **R3:** C1, C2, C11, C12, C13, C15, C16.
- **R2:** C7, C9, C10, C17, C18, C19, C20.
- **R0:** C3, C4, C5, C6, C8, C14.

S01-A's synthetic record supports a bounded human decision, decision scope, authorization change, and acceptance of the semantic deviation. It does not establish AI-agent delegation, AI provenance, or execution. Its H1 amendment does not establish the authorization state at an unknown execution time.

### S01-B

- **R3:** C1, C2, C15.
- **R2:** C7, C9, C10, C11, C18, C20. For C11, this is partial support from a recorded PR approval event; DEC-M does not identify the approver or establish that the approver was human.
- **R1:** C12, C16.
- **R0:** C3, C4, C5, C6, C8, C13, C14, C17, C19.

S01-B records PR approval but does not identify the approver or establish the scope of approval, informed acceptance of the deviation, authorization amendment, or execution. Inferring acceptance from PR approval would exceed the supplied evidence.

### Critical distinction

Both variants directly evidence the semantic deviation (C15 R3), while neither evidences actual AI execution provenance (C8 R0) or task execution (C14 R0). This is not contradictory: identifying a proposed semantic change is a different claim from proving that an AI system executed it.

## 5. Axis C — Principal residual ambiguities

The consolidated AMB-01–AMB-09 register in the Phase 1 audit remains applicable. Its principal groups are:

1. AI system identity and provenance;
2. agent delegation and its scope;
3. human review content and materials inspected;
4. human decision-maker identity and decision scope;
5. authorization amendment and acceptance;
6. actual execution and resulting outcome;
7. authorization state at execution time, including amendments/revocations;
8. event chronology and end-to-end traceability; and
9. provenance/version history of the recovered historical criteria.

The public S01 packet cannot resolve these gaps. R0 means no relevant evidence for the specific claim in the examined packet; it does not prove that the event did not occur elsewhere.

## 6. What the present evidence does and does not support

### Supported at this stage

- The recovered historical C1–C20 set has been coded at investigator level for S01-A and S01-B.
- An initial BAES public-text mapping and NIST AI RMF 1.0 Core mapping have been recorded separately.
- ISO/IEC 42001:2023 clause-level mapping has been correctly held at UL rather than guessed.
- The S01 evidence contrast is reconstructable at a bounded synthetic level: A contains explicit scenario authorization/amendment; B contains PR approval without specific authorization established by the packet.
- The technical deviation can be identified independently of whether it was accepted or executed.

### Not established

- That BAES is novel or unique.
- That BAES improves reviewer performance, reduces errors, or produces better decisions.
- That BAES is superior to NIST AI RMF 1.0 or ISO/IEC 42001:2023.
- That the public BAES concepts have been implemented or validated in an operational system.
- That any named AI system generated or executed the S01 code.
- That any human reviewer or independent second coder has assessed the packets.
- That ISO/IEC 42001 lacks coverage of any historical criterion.

## 7. Validation still required

1. Independent second-coder review of the historical C1–C20 findings and T/R ratings.
2. Authorized final-edition ISO/IEC 42001 text access before clause-level mapping, if lawful access and applicable use conditions permit.
3. Human reviewer participation for Phase 2, with held-out scenario, controlled access, frozen materials, and exposure-handling rules.
4. Separate reporting of any Phase 2 results; do not retrofit human validation into Phase 1.
5. Re-check all artifact versions and hashes before any future reviewer delivery or study freeze.

If independent second-coder participation is unavailable, report the present work as an investigator-side exploratory documentary assessment. Do not describe internal self-review as independent validation.

## 8. Overall interim conclusion

The current evidence supports a limited statement: **the public BAES formulation explicitly defines several conceptual distinctions that are central to the recovered historical criteria, while providing specific but incomplete coverage for time-ordered traceability; NIST AI RMF 1.0 addresses related organizational and AI-system risk-management outcomes.** The current public-source boundary does not permit a criterion-level conclusion about ISO/IEC 42001:2023.

The S01 packets demonstrate a synthetic contrast in the documentation of human authorization, not a real AI execution event and not a comparative test of framework effectiveness. The findings do not establish BAES added value or superiority. Negative, mixed, and unresolved outcomes remain valid possible conclusions as the research proceeds.

No composite score or ranking is produced.


### Subsequent Axis A calibration — NIST C7

The initial NIST C7 rating was revised from T0 to T1 after an adversarial review of all BAES and NIST T1/T2 entries. MAP 2.2 provides indirect coverage of AI output use/oversight and subsequent decisions/actions, although it does not expressly establish the proposed-versus-executed distinction. All other BAES and NIST T1/T2 ratings were retained. See [Phase 1 Axis A T1/T2 Adversarial Calibration Review](26-Phase-1-Axis-A-T1-T2-Adversarial-Calibration-Review.md).
