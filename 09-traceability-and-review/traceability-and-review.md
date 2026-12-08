# Traceability and Final Requirements Review

## Traceability
| Need / goal | Requirement | Model / prototype | Validation / evidence |
|---|---|---|---|
| G1: students are unsure which service and when appointments are free | FR01, FR02, FR03 | UC-D01; AD01; screens 1–3 | Self-review of screens found a gap (staff choice, Q07). Validation with real students is outstanding. |
| G2: avoid double-booking and manual checking | FR05, FR09 | AD01 slot check; CD01 (slot 0..1 appointment); screen 5 | Test with two accounts booking the same slot. Stakeholder validation is outstanding. |
| G3: protect student and appointment information | NFR01, NFR02, BR01 | UC01 preconditions; UC-D01 | Access test with unrelated accounts. Review with a data protection officer is outstanding. |
| G4: accessible and easy to use | NFR03, NFR04 | Screens 1–6 (text labels, no colour-only meaning) | Keyboard-only walkthrough and usability test on a later build. Real students are needed. |

## Final review of the requirements
| Finding | Revision / Follow up | Status |
|---|---|---|
| Ambiguity: “authorised” staff is not defined (FR09, FR10, FR12, NFR01) | Requirements marked “Proposed – requires confirmation”; Q03 and Q05 raised. | Open – needs stakeholders |
| Conflict: administrators may change appointments (FR12) but NFR01 limited access to staff of the relevant service | NFR01 revised to say administrator access is proposed and needs confirmation. | Revised – confirmation outstanding |
| Unverifiable: FR14 check depends on an unknown reminder time | Kept as Could; the reminder time is to be agreed. | Open |
| Unsupported assumptions: A01 (one student per appointment) and A02 (college sign-in) underlie FR05 and NFR02 | Assumptions kept visible in 1.5 and the catalogue. | Open |
| Missing: nothing says whether students choose a staff member (found in prototype review) | CR03 and Q07 added to 1.5. | Open |

The most important improvements were: splitting the cancel/change requirement so each has one concern, replacing vague wording like “easy to use” with measurable checks, fixing the clash between NFR01 and FR12 over who can access appointments, and labelling every requirement that depends on an unknown rule instead of treating it as agreed. I did this review on my own, not with stakeholders. Still to confirm with real stakeholders: who is authorised to do what (Q03, Q05), cancellation and non-attendance rules (Q01, Q02), the booking information (Q04), whether staff approval is needed (Q06) and the targets in NFR03 to NFR05.
