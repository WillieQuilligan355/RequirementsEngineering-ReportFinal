# Conceptual Class Diagram (Domain Model)

![Class diagram](CD01_Class_Diagram.png)

This is a conceptual model of the important things in the problem and how they connect, not a software design, so it has no methods or database tables. Attributes marked * are candidates because the scenario doesn't mention them. The table below explains each multiplicity and flags the ones that rest on assumptions.

## Associations and multiplicities
| Association / feature | Requirement evidence | Open question / assumption |
|---|---|---|
| Student 1 — makes — 0..* Appointment | FR04, FR08; scenario (students arrange appointments) | Assumes each appointment has exactly one student (A01). Is there a limit on appointments per student? Not stated. |
| Appointment 0..1 — occupies — 1 Availability Slot | FR03, FR05 (a slot cannot be double-booked) | Slot is a new concept found while modelling. Could an appointment ever need more than one slot (e.g. longer appointment types)? Not stated. |
| Staff Member 1 — sets — 0..* Availability Slot | FR09; scenario (staff have different availability) | Q05: do staff set their own availability, or does an administrator? |
| Appointment 0..* — is of type — 1 Appointment Type | FR02, FR04 | UC01 assumes the student picks the type before the time. |
| Staff Member 1..* — offers — 0..* Appointment Type | FR10; scenario (different staff have different appointment types) | Q04: which types exist, and can a type be offered by several staff? |
| Support Service 1 — has — 1..* Staff Member | FR01; scenario (range of services) | Assumes each staff member belongs to one service (A03). Not stated; some staff may work across services. |

