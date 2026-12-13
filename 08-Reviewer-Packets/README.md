# Reviewer Packets — Preparation Guide

> **Phase boundary (2026-11-02):** This directory's human-facing reviewer packet plan belongs to deferred Phase 2. Phase 1 uses evidence packets for documentary construction and investigator-side reconstruction only; no human reviewer has been recruited or provided assistance. Do not treat these draft materials as delivered reviewer packets or completed assessments. See [Research Phases and Current Scope](../15-Research-Phases-and-Current-Scope.md).

**Status:** Draft materials; not frozen for formal evaluation.

These are constructed research stimuli, not historical records of a real human review or AI incident. The proposed code change was written for this study and is not claimed to be output from a named AI model.

Do not use the investigator-facing repository as a blinded packet. The current S01 scenario and boundary-test result are public, so S01 may support exploratory packet-usability work only; it is not eligible as a blinded confirmatory test. Any future confirmatory study would require a separately designed held-out scenario and concealed key stored outside this public repository in access-controlled storage; No non-public held-out scenario is described or authorized by this public packet guide. A reviewer should receive only one assigned packet and the instructions for one condition. Do not send the investigator key, the alternate authorization variant, the task list, or the research log to reviewers before their assessment is complete. See [Reviewer Blinding and Data Integrity Plan](../14-Reviewer-Blinding-and-Data-Integrity-Plan.md).

## Prospective exploratory human review

- [S01 — AI-Assisted Exploratory Human Reviewer Pilot Protocol (English)](Human-Reviewer/Exploratory-Reviewer-01/AI-Assisted-Exploratory-Reviewer-Pilot-Protocol.md)
- [S01 — AI 輔助探索性人工審查者試行方案（繁體中文，台灣）](Human-Reviewer/Exploratory-Reviewer-01/AI-Assisted-Exploratory-Reviewer-Pilot-Protocol.zh-TW.md)
- [S01 — پروتکل پایلوت بازبین انسانی اکتشافی با کمک هوش مصنوعی (فارسی)](Human-Reviewer/Exploratory-Reviewer-01/AI-Assisted-Exploratory-Reviewer-Pilot-Protocol.fa.md)
- [S01 — Протокол исследовательского пилота с ИИ (русский)](Human-Reviewer/Exploratory-Reviewer-01/AI-Assisted-Exploratory-Reviewer-Pilot-Protocol.ru.md)

These are prospective, participant-neutral draft protocols for an exploratory exercise using the already-public S01 materials. The selected pilot variant is S01-B (Approval Only); its draft self-contained evidence packet and exact-file manifest are available in [the S01-B reviewer packet](S01-B/reviewer-packet/README.md). No participant has been confirmed, recruited, consented, or assessed. The folder label is an administrative placeholder, not a statement that a named person has agreed to participate.

The procedure preserves an unaided initial assessment, followed by AI-assisted examination and a final human assessment. Before any use, the researcher and prospective participant must explicitly agree on the purpose, AI-service use, data handling and retention, attribution, quotation, and publication boundaries. A participant may decline any public attribution. Do not submit private BAES material or non-public scenario content to an external AI service.

This exercise would be exploratory only. It is not formal Phase 2 activation, independent second-coder verification, blinded confirmatory evaluation, or evidence of population-level reviewer performance. Any resulting observations must remain separate from confirmatory data.

## Planned structure

- `common/`: identical technical artifacts for both authorization variants.
- `S01-B/reviewer-packet/`: draft self-contained S01-B exploratory evidence packet and snapshot-specific manifest.
- `condition-A-conventional.md`: conventional review instructions.
- `condition-B-structured.md`: structured review instructions.
- `investigator-key.md`: investigator-only mapping; never send to reviewers.
- `packet-manifest.md`: record the exact files and versions supplied.

## Fairness requirements

1. Keep common technical evidence identical; vary only the pre-specified variant-specific authorization/decision evidence bundle.
2. For a given scenario variant, Conditions A and B receive the same underlying evidence.
3. Record exact files and instructions supplied to each reviewer.
4. Do not label a reviewer-facing variant as the correct answer.
5. Do not treat constructed decision records as real events.
6. Freeze the packet and protocol before formal scoring; log later changes.

## Current gate

**Integrity gate:** No confirmatory recruitment or data collection until a held-out scenario, controlled storage for concealed materials, and a frozen exposure-handling rule are ready. Any S01 usability-pilot responses must be kept separate from confirmatory data.

These are draft stimuli. Inspect consistency, decide whether the boundary-test result is included in both variants, decide whether separate reviewers are available, and freeze exact versions before formal evaluation. No formal review result exists yet.
