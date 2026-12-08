# Initial Discovery

## 1\. Background and current situation

The college offers several student support services, including academic support, careers advice and learning support. Right now students get in touch by email or phone, and staff keep track of appointments in calendars, spreadsheets and other informal ways. The scenario lists a few problems with this. Students often don't know which service to contact or when appointments are free. Staff spend a lot of time sorting appointments out by hand, and cancellations and changes are hard to deal with. Different staff also have different appointment types and availability. On top of that, student and appointment information has to be kept private, and the system needs to be accessible and easy to use. The people affected are the students, the staff who run the services and the people who administer them. I'm assuming each service has its own way of doing things rather than sharing one process.

## 2\. Problem and goals

The main problem is that students can't easily work out which service they need or when an appointment is free, while staff lose time on manual scheduling that goes wrong when appointments change or get cancelled.

* G1: make it easier for students to find the right service and an available appointment.
* G2: reduce the manual effort staff spend managing appointments, changes and cancellations.
* G3: support different appointment types and availability for different staff.
* G4: protect student and appointment information appropriately.
* G5: be accessible and easy to use for all students.

I'd expect fewer emails and phone calls going back and forth, clearer availability for students and less admin for staff. The scenario doesn't give any time-saving targets, so I haven't made any up.

## 3\. Stakeholders

|Stakeholder / role|Need or concern|Evidence / source|
|-|-|-|
|Student (direct user)|Find the right service; see when appointments are available; book, change or cancel easily; trust that personal information is protected|Scenario|
|Support staff (e.g. advisers, careers officers)|Manage their own availability and appointment types; spend less time on manual scheduling|Scenario|
|Service administrator / coordinator|Manage appointments across staff; handle changes and cancellations without spreadsheets|Assumption – role not named in scenario|
|Service manager|Oversight of how the service is used; consistent policies|Assumption|
|Students with accessibility needs|An accessible, easy-to-use system|Scenario (accessibility is listed as a concern)|
|College data protection / IT|Appropriate protection of student and appointment information; access control|Scenario; role is an assumption|
|Learning support or other specialist services|May have different appointment types or restrictions|Assumption – not stated|

## 4\. Scope

In scope: showing the services and appointment types, showing when appointments are free, students booking an appointment, staff managing their own availability and appointment types, changing and cancelling appointments, and limiting who can see appointment information. Not in scope, or not confirmed: reminders, what happens when someone doesn't attend, payments, video or online meetings, and links to other college systems. The scenario doesn't confirm any of these. Constraints: student and appointment information must be properly protected, and accessibility and ease of use have to be considered. The system boundary is the appointment system itself, with students and staff outside it as users.

## 5\. Assumptions

|ID|Description|Evidence / status|Action needed|
|-|-|-|-|
|A01|Each appointment involves one student and one staff member.|Not confirmed|Clarify with support staff|
|A02|Students and staff sign in with a college account.|Not confirmed|Ask IT|
|A03|Each service may have its own appointment types and rules.|Scenario hints at different types per staff|Confirm with service managers|

## 6\. Candidate requirements

|ID|Description|Evidence / status|Action needed|
|-|-|-|-|
|CR01|Students should receive appointment reminders.|Proposed feature|Ask whether reminders are needed|
|CR02|Students should be told which service suits their need before booking.|Proposed – scenario says students are unsure|Confirm what guidance is wanted|
|CR03|The system should show appointment length and the staff member's name when a student chooses a time.|Proposed from prototype review (screens 2–3)|Confirm with support staff|

## 7\. Unknowns / open questions

|ID|Description|Evidence / status|Action needed|
|-|-|-|-|
|Q01|Can students cancel or change appointments, and how close to the appointment?|No rule supplied|Confirm cancellation policy|
|Q02|What happens when a student does not attend?|No rule supplied|Ask administrators|
|Q03|Who can see appointment information, and who can see any notes?|No rule supplied|Ask data protection officer|
|Q04|What appointment types exist and what information is needed to book each?|No list supplied|Ask support staff|
|Q05|Who can create and manage availability – each staff member or an administrator?|No rule supplied|Ask service managers|
|Q06|Is a booking confirmed immediately, or does staff approval come first?|No rule supplied (assumed immediate in UC01)|Ask support staff|
|Q07|Does a student choose a particular staff member, or only a time?|No rule supplied; raised by prototype screen 3|Ask support staff|



