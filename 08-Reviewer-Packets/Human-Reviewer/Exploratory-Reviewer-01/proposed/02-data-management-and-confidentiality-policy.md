# Data Management, Confidentiality, Retention and Deletion Policy

**Project:** Human–AI Authorization Evaluation  
**Pilot:** S01-B — Approval Only  
**Document ID:** S01-ERAP-DMP-01  
**Version:** 0.2 — Proposed draft  
**Status:** Not approved for implementation  
**Owner:** Independent researcher  
**Date:** 13 December 2026

## 1. Purpose

This policy proposes controls for information collected during the S01-B exploratory human-reviewer pilot. It covers collection, minimization, separation, storage, access, external processing, retention, withdrawal, deletion, incident handling, and publication.

This draft does not establish that safeguards have been implemented or that legal or ethics requirements have been satisfied.

## 2. Principles

1. Collect only information necessary for the pilot.
2. Store identity/contact data separately from review responses.
3. Do not submit identifiable participant information to external AI services.
4. Do not collect confidential employer, client, or third-party information.
5. Restrict raw-data access to the researcher unless a disclosed, justified arrangement says otherwise.
6. Do not publish raw records or describe pseudonymized data as anonymous.
7. Make no retention, deletion, or provider-processing promise that has not been verified.

## 3. Data inventory

| Category | Examples | Proposed handling |
|---|---|---|
| Contact details | Email for invitation/follow-up | Collect only if necessary; store separately |
| Consent record | Signed form or documented consent | Separate, restricted storage |
| Identity-code key | Participant identity linked to code | Separate protected file; never submit to AI |
| Initial assessment | Unaided answers | Store under participant code |
| AI interaction record | Prompts/responses, if logged | Store under code; minimize before any permitted transfer |
| Final assessment | Human-authored post-assistance answers | Preserve separately from initial assessment |
| Process notes | Timing, issues, deviations | Avoid unnecessary identifying details |
| Publication extracts | Selected quotations/summaries | Review for indirect identification and consent scope |

Do not request government ID numbers, home addresses, dates of birth, sensitive personal information, or unrelated professional information. If volunteered, do not propagate such information into the research dataset; redact/delete it where feasible and document the action without reproducing the sensitive content.

## 4. Participant coding and separation

Assign a non-identifying code such as R-001. Use it on assessments, process notes, and AI logs.

Keep the identity-to-code key and consent/contact records separate from research responses. Limit access to the researcher. Never place the key in the public repository, reviewer packet, AI conversation, or publication.

Pseudonymized records remain personal data if re-identification is possible through the key or contextual details.

## 5. Storage and security

Complete this implementation record before recruitment:

- Primary storage location and account/device ownership: [ ]
- Encryption at rest and verification: [ ]
- Device/account access controls and MFA: [ ]
- Backup location and encryption: [ ]
- Authorized persons (proposed default: researcher only): [ ]
- Secure transfer method: [ ]
- Temporary files and local copies handling: [ ]
- Incident contact: [ ]

Minimum proposed safeguards:
- use an encrypted device or storage volume;
- use strong unique authentication and MFA where available;
- keep operating systems and relevant software updated;
- avoid public/shared computers and unrestricted synchronization folders;
- restrict file permissions and access links;
- keep identifiable participant data out of the public Git repository;
- record material access, transfer, export, and deletion events.

Do not collect participant data until the arrangement is implemented and tested.

## 6. External AI and other processors

The AI service is not fixed by this draft. Before use, record:
- provider/product and model/version: [ ];
- account type and relevant settings: [ ];
- data categories submitted: [ ];
- provider retention/deletion terms: [verified];
- whether prompts/responses may be used for training or service improvement: [verified];
- material processing locations/subprocessors: [verified where available];
- relevant contractual/account protections: [verified];
- participant disclosure and agreement: [record].

Do not submit names, email addresses, consent forms, identity keys, withdrawal messages, or unrelated personal/confidential information to an external AI service.

Only the minimum necessary, reviewed task materials and participant text may be submitted after the provider's actual terms and participant-facing disclosure have been checked. Removing a name alone does not guarantee anonymization.

If the service terms, data boundary, or participant agreement are uncertain, do not submit participant data. Omit the AI component or postpone the pilot.

## 7. Retention schedule

The operational retention schedule for this pilot is:

| Record category | Retention period | Deletion/action |
|---|---|---|
| Contact details | Until 30 calendar days after the participant's individual session and resolution of any withdrawal request | Securely delete |
| Identity-to-code key | Until 30 calendar days after the participant's individual session and resolution of any withdrawal request | Securely delete; do not retain a recoverable copy |
| Consent record | 12 months after pilot closure | Securely delete; store separately from research responses |
| Initial/final assessments and process notes | 12 months after pilot closure | Securely delete local research copies and scheduled backups |
| Locally held AI interaction logs | 12 months after pilot closure, or shorter if no longer necessary | Securely delete local copies and scheduled backups |
| External AI-provider copies | According to the provider's verified retention/deletion terms | Do not promise deletion unless the provider's controls permit it |
| Irreversibly anonymized aggregate findings | May be retained for research reporting | Retain only after a documented re-identification-risk review |

**Pilot closure** means completion of the last participant session. The 30-calendar-day withdrawal period is calculated separately from each participant's session date. A withdrawal request received within that period must be resolved before deleting the identity-to-code key.

These periods are the researcher's chosen operational schedule for this exploratory pilot, not a statement of legal minimums. Before recruitment, verify whether applicable law, ethics review, contractual terms, or publication requirements require a different period. If a binding requirement conflicts with this schedule, revise the participant information and this policy together before collecting data.

## 8. Withdrawal and deletion

The consent form sets the withdrawal deadline at 30 calendar days after the participant's individual session. A request received within that period must be handled before the identity-to-code key is deleted.

Upon a valid request, the researcher should:
1. acknowledge the request;
2. use the identity-code key only as needed to locate records;
3. delete or exclude linkable participant records where feasible and within the disclosed scope;
4. identify records that cannot be removed, such as irreversibly anonymized aggregates or already-published material;
5. address local exports, backups, and provider copies according to verified controls;
6. document the action and completion date without retaining unnecessary personal details.

After the 30-calendar-day withdrawal period and resolution of any pending request, securely delete the identity-to-code key and contact details. Explain that the researcher may then be unable to locate an individual's coded records for later withdrawal. Do not promise deletion from an AI provider unless the provider's process permits it and the researcher can carry it out. Explain limitations before consent.

## 9. Access, sharing, and publication

Raw identifiable and pseudonymized records are restricted to: [Specify; proposed default is the independent researcher only.]

Do not place raw participant data in the public repository. Do not share raw responses or AI logs unless sharing is necessary, disclosed, appropriately protected, and within consent and applicable requirements.

Before publication:
- remove direct identifiers;
- review contextual details for indirect identification;
- check quotations against consent;
- obtain separate permission for attribution or identifiable quotations;
- distinguish participant statements, AI outputs, and researcher interpretations;
- do not present one exploratory participant's experience as population-level evidence.

## 10. Data incident procedure

For suspected loss, unauthorized access, or accidental disclosure:
1. contain the incident where possible;
2. identify affected data categories and approximate scope;
3. preserve a factual incident record without duplicating exposed data unnecessarily;
4. assess likely consequences for participants;
5. determine whether notification or other action is required;
6. document remediation and lessons learned.

Assess applicable notification obligations before recruitment. This draft is not a substitute for that assessment.

## 11. Accountability and approval gate

The independent researcher is responsible for implementation, the data inventory, access review, withdrawal requests, and keeping participant disclosures aligned with actual practice.

Before approval:
- [ ] storage/security implementation completed and tested;
- [ ] AI service assessed, or AI use excluded;
- [ ] provider retention/training/deletion terms verified;
- [ ] final retention schedule and withdrawal deadline set;
- [ ] applicable data-protection and ethics requirements assessed;
- [ ] consent form aligned with actual data practices;
- [ ] access-control and deletion procedures tested.

**Approved by:** [Independent researcher]  
**Approval date:** [Pending]
