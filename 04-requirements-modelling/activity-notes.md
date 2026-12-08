# Activity Diagram – Book an Appointment

![Activity diagram](AD01_Activity_Diagram.png)

## Notes on the diagram
This diagram shows the steps a student goes through to book an appointment. It matches the main flow of UC01 and requirements FR01 to FR05. The first decision covers what happens when no times are available. The scenario doesn't say what should happen then, so I've marked it as unknown and haven't assumed a waiting list. The second decision is the double-booking check from FR05. What the student has to enter is also unknown (Q04).

## Consistency between the models
UC01, AD01 and the requirements all describe the same booking process. Steps 1 to 9 of UC01 match the activities in AD01, and the slot check in step 8 and alternative flow A2 match the second decision in AD01 (FR05). Every class in CD01 traces back to at least one requirement: Student (FR04, FR08), Support Service (FR01), Appointment Type (FR02, FR10), Availability Slot (FR03, FR09), Staff Member (FR09 to FR11) and Appointment (FR04 to FR08).

Modelling also showed some gaps: (1) AD01 only covers booking. Cancelling and changing (FR06, FR07) aren't modelled yet because they depend on the rules in Q01. (2) Availability Slot isn't in the scenario. I found it from FR03 and FR09, so it needs confirming. (3) The Service Administrator is in UC-D01 as an assumed actor but has no class in CD01, because the role isn't confirmed (Q05). (4) Appointment needs a status attribute to show cancelled or attended appointments (FR06, FR13), but we don't know how that's stored. (5) It's unknown what should happen when no times are available. (6) The non-functional requirements (NFR01 to NFR06) aren't shown in these models. They're explored through the prototype and the review in Section 8.
