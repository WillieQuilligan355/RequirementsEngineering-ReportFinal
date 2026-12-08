# Use Case Diagram and Narrative

![Use case diagram](UC-D01_Use_Case_Diagram.png)

## Notes on the diagram
This diagram shows who uses the system and what they want to do. The student use cases come from FR01 to FR08 and the staff ones from FR09 to FR13. I've drawn the Service Administrator with dashed lines because the scenario never names that role (Q05). I left out include and extend relationships to keep the first model simple, and I treat signing in (NFR02) as a condition of using the system rather than a use case of its own.

## Use case narrative – UC01 Book an Appointment
| Field | Your content |
|---|---|
| Use case / ID | UC01 – Book an Appointment |
| Primary actor / goal | Primary actor: Student <br> Goal: to book an appointment with a suitable support service at an available time. |
| Preconditions / trigger | Preconditions: the student is signed in with a college account (A02, NFR02); a staff member has set availability for the service (FR09). <br> Trigger: the student wants to arrange support. |
| Main successful flow | 1. The student selects a support service (FR01). <br> 2. The system shows the appointment types for that service (FR02). <br> 3. The student selects an appointment type. <br> 4. The system shows the available appointment times (FR03). <br> 5. The student selects a time. <br> 6. The system asks for the information needed to book (exact fields unknown – Q04). <br> 7. The student confirms the booking. <br> 8. The system checks the slot is still free, records the appointment and marks the slot as taken (FR04, FR05). <br> 9. The system shows the student a confirmation of the booking. |
| Alternative / exception flows | A1 – No availability: the system tells the student that no times are currently available. No waiting list is assumed (open decision). <br> A2 – Slot taken meanwhile: at step 8 the system tells the student the time is no longer available and shows the remaining times (FR05). <br> A3 – Not signed in: the student is asked to sign in first (NFR02). <br> A4 – The student abandons the booking: nothing is recorded. <br> Open decision: whether staff approval is needed before confirmation (Q06). This narrative assumes immediate confirmation. |
| Outcome / postconditions | An appointment is recorded for the student and the staff member, and the slot is no longer offered to other students. The student can see it (FR08) and the staff member can see it (FR11). Only authorised people can view the details (NFR01). |
| Related requirements | FR01–FR05, FR08, FR11, NFR01–NFR03 |

