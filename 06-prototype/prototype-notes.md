# Low-Fidelity Prototype

## Journey
The journey I chose is a student booking an appointment, from choosing a service to getting a confirmation (UC01 and AD01). I picked it because booking is the main problem in the scenario. The prototype explores FR01 to FR05 and FR08, and checks NFR03 (labelled controls, not relying on colour) and NFR06 (only asking for what's needed). I wanted to find out what the student needs to see at each step, whether the process is easy to follow, whether any requirements are missing and whether the prototype shows problems with the requirements.

## Screens
![Screen 1](Prototype_Screen_01.png)
![Screen 2](Prototype_Screen_02.png)
![Screen 3](Prototype_Screen_03.png)
![Screen 4](Prototype_Screen_04.png)
![Screen 5](Prototype_Screen_05.png)
![Screen 6](Prototype_Screen_06.png)

All six screens are also in `Prototype_Screens.pdf`.

## Review findings
| Review method | Finding or question | Action / status |
|---|---|---|
| Self-review (author reading the screens against UC01/AD01) | Screen 3: the requirements do not say whether a student chooses a staff member or only a time. | Candidate requirement CR03 and question Q07 added to 1.5; confirm with support staff. |
| Self-review | Screen 4: the information to collect is unknown, and asking for too much conflicts with the privacy aim (NFR06). | Placeholders kept; Q04 stays open. Optional reason field marked as candidate only. |
| Self-review | Screen 6: the word “Confirmed” assumes no staff approval; the scenario does not say. | Q06 kept open; wording to change if approval is required. |
| Self-review | Screen 1: listing services alone may not help students who are unsure which to choose (G1). | “Help me choose” shown as a candidate (CR02); confirm what guidance is wanted. |
| Self-review | Screen 6: a “Cancel or change” link is needed to complete the journey, but no cancellation rules exist (Q01). | FR06 and FR07 stay “Should” and proposed; no screen drawn for them yet. |
| Self-review (candidate rule) | Screen 5 shows a message when a slot is taken; the scenario does not say how a clash is reported. | Kept as candidate behaviour from FR05; confirm wording with staff. |

## What the review showed
I reviewed the six screens myself, going through them in order against UC01 and AD01 and asking what the student needs to see and do at each step. No classmate or stakeholder took part in this review, so none of it counts as stakeholder validation. The review showed three gaps the written requirements hadn't covered: whether students choose a staff member (Q07, CR03), what extra information gets collected (Q04, NFR06) and how a booking is described once it's made (Q06). I added CR03 and Q07 to Section 1.5 but didn't change any agreed requirement, because each finding depends on information the scenario doesn't give. Still unconfirmed: the booking information, staff choice, whether approval is needed, cancellation rules and reminders.
