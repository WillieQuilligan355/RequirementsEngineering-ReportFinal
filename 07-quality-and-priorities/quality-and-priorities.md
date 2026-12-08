# Quality Requirements and Prioritisation

## Quality requirements
| NFR ID | Why relevant? | Measurable / verifiable quality criterion |
|---|---|---|
| NFR01 (security / privacy) | The scenario says student and appointment information must be protected. Support appointments (e.g. learning support) can reveal personal matters, so wrong access could harm students and their trust in the service. | Try to open an appointment as an unrelated student and as staff from another service; both must be refused. Who counts as “authorised” is unconfirmed (Q03, Q05). |
| NFR03 (accessibility) | The scenario says accessibility must be considered. Some students use a keyboard only or a screen reader, and they must be able to book independently. | Keyboard-only walkthrough of the booking journey (FR03–FR04) plus a checklist against WCAG 2.2 AA. Full conformance needs a fuller assessment than a walkthrough; the target level is proposed. |
| NFR04 (usability) | Students are currently unsure which service to contact. If the system is hard to use they will go back to email and phone, and the benefit is lost (G1). | Usability walkthrough: at least 4 of 5 test students book without help within 5 minutes. These figures are proposals, not agreed. |
| NFR05 (performance) | Slow availability searches would discourage use, especially at busy times such as the start of term (assumption). | Timed test: 95% of availability searches show results within 3 seconds at the expected load. The expected load is unknown and must come from the college. |

I chose these four because they follow the concerns in the scenario (protection, accessibility, ease of use), plus performance, which affects whether students keep using the system. BR01 and NFR06 cover reliability and wider privacy points. There's a trade-off to sort out: tight access limits (NFR01) have to fit with administrators who may need to change appointments (FR12). Accessibility (NFR03) and usability (NFR04) shaped the prototype, which uses text labels and doesn't rely on colour alone.

## Prioritisation (MoSCoW)
Priorities use MoSCoW. Must means essential for the first release, Should means important but there's a workaround, and Could means nice to have if there's capacity. These are my proposals until stakeholders confirm them. Won't have this time (left out of the first release on purpose, not ruled out forever): online payment, video or online meetings, and links to other college systems.

| Req ID | Priority | Reason / trade-off |
|---|---|---|
| FR05 – Must | Must | Double-booking is a problem the scenario names, and without this check the system does not solve the main problem. Trade-off: checking slots at the moment of booking adds design effort. |
| FR06 – Should | Should | Cancellations are a named problem, but the rules are unknown (Q01) and a workaround exists: the student contacts staff, who cancel for them (FR12). So it is not essential to the first release. |
| FR14 – Could | Could | Reminders are only suggested as a question in the scenario, and non-attendance rules are unknown (Q02). Students can use their own calendars in the meantime. |
| NFR03 – Must | Must | Accessibility is explicitly raised in the scenario, and an inaccessible system would exclude students. Trade-off: extra design and testing effort. |
| NFR05 – Should | Should | Speed matters, but the target and load are unknown. It would only block release if the system were unusably slow. |
