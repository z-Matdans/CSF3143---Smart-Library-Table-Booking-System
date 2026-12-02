# Smart Library Table Booking System (UMT)
**Course:** CSF3143 Basics of Software Engineering (Academic Session 2026/2027 - Sem I)

---

## 1. Project Background

### 1.1 Problem Statement and Justification
Currently, the libary at PSNZ still using a FIFO concept for the use of study seats and study booths. There is no manual oR digital system for students to check avaibility or to book a seat in advance.

As a result, student often have to walk from one floor to another just to find a empty seat, which waste time and cause a frustration, especially during peak periods such as examination weeks and assignment submission weeks. At the same time, libary satff have no real-time method to monitor the total number of students entering, or to know whether the zone has been full.

This also leads to other issues such as seats being empty but reserved with bags, and student not knowing how long booth can be used. Without accurate usage data, staff also find it difficult to manage the seating capacity efficientlu.

Therefore, there is a need for Smart Libary Booking System that allows students to view real-time seat avaibility, book a seat in advance, and allows staff to monitor seat usage and sensor status through an Admin Dashboard.

---
### 1.2 Proposed System Overview

The *Smart Library Table Booking System (UMT)* is a campus facility and study-space management system designed to improve how Universiti Malaysia Terengganu (UMT) students reserve and utilize library tables while enabling library staff to monitor occupancy and manage space allocation more effectively. By providing real-time table availability, structured time-slot reservations, and automated occupancy tracking, the system addresses common operational challenges such as seat shortages during peak academic periods, unmonitored table holding, and lack of visibility into floor utilization.

#### Core Modules
* *Table Search and Slot Booking (Module 1):* Enables authenticated UMT users to browse library zones, filter tables by seating capacity, power outlet availability, or study area type, and reserve available time slots without overlapping bookings.
* *Check-In and Occupancy Management (Module 2):* Supports user check-in upon arrival and automatically releases unclaimed reservations after a defined grace period so tables return to the available pool.
* *Reservation Management and Notifications (Module 3):* Allows users to view active and past bookings, cancel or modify reservations within policy constraints, and receive booking reminders or expiration notices.
* *Administration and Utilization Reporting (Module 4):* Provides library staff and administrators with functions to configure tables and zones, manage policy exceptions or user violations, and generate usage reports to support resource planning.

#### Beneficiaries and Operational Value
* *UMT Students and Researchers:* Reduces time spent searching for available study tables, enforces clear reservation rules, and supports fairer access during high-demand periods.
* *Library Staff and Administrators:* Improves oversight of seating availability, reduces disputes over unattended tables, and supplies occupancy data for space and peak-period management.

---
### 1.3 Team Structure & Module Roles

Each group member is responsible for managing the requirements, use case modeling, and UI design for one core module:

| No. | Member Name | Matric No. | Assigned Core Module / Function | Key Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| 1 | MUHAMMAD ZAIDAN HARITH BIN ZALATEF | S86355 | 
| 2 | MUHAMMAD AZRUL NAUFAL BIN MOHD AZIZI | S85072 |
| 3 | MUHAMMAD AQIL DANISH BIN YUSOFF | S87290 |
| 4 | MUHAMMAD HAZIQ HAIKAL BIN ZAIDI | S85722 |
---
#### 1.3.1 Project Timeline & Milestones

| Week / Date | Milestone / Activity | Status |
| :--- | :--- | :--- |
| WEEK 3: 22/10/2026| PROJECT TITLE & CREATE GITHUB REPOSITORY | DONE|
| WEEK 5: 5/11/2026 |MILESTONE 1: REQUIREMENTS & USE CASE| -|
| WEEK 7: 19/11/2026 |MILESTONE 2: SYSTEM DEISGN |-|
|WEEK 12: 24/12/2026| FINAL REPORT SUBMISSION |-|
---

## 2. System Requirements
---
### 2.1 Stakeholder Identification & Requirement Gathering
---
### 2.2 Functional Requirement
Functional requirements define the actions the system must take in accepting and processing inputs, and processing and generating outputs, based on validated stakeholder needs.

## Module 1: Table Discovery & Slot Booking
|No. | Requirement Description |
| :--- | :--- |
| 1 | The system shall authenticate UMT users and verify their eligibility before allowing table reservations. |
| 2 | The system shall accept filter inputs (zone, seating capacity, power outlet availability, study area type, date, and time slot) and display matching tables with real-time availability status. |
| 3 | The system shall validate that the selected table and time slot are available and do not overlap with existing reservations or maintenance blocks. |
| 4 | The system shall record valid bookings, generate a unique booking confirmation ID, and update the table status to reserved. |

## Module 2: Check-In, Occupancy & Release Management
| NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall allow users to submit a check-in action upon arrival and update the booking status to occupied. |
| 2 | The system shall monitor elapsed time after the reservation start time and automatically release unclaimed tables once the grace period expires. |
| 3 | The system shall log no-show or late check-in events against the user's account according to library policy and return released slots to the available pool. |

## Module 3: Booking History, Modifications & Notifications
| ID | Requirement Description |
| :--- | :--- |
| 1 | The system shall retrieve and display a user's upcoming, active, and past table reservations. |
| 2 | The system shall process cancellation or time-slot modification requests when submitted before the policy cut-off time and update slot availability accordingly. |
| 3 | The system shall generate and send timely notifications for booking confirmations, upcoming session reminders, grace-period warnings, and automatic releases. |

## Module 4: Administration & Utilization Reporting
| NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall allow authorized library staff and administrators to add, update, or deactivate library zones, tables, operating hours, and booking rules. |
| 2 | The system shall allow authorized staff to review occupancy statuses, handle manual check-ins/releases or policy overrides, and manage user violation records. |
| 3 | The system shall process reservation and occupancy data over a selected date range to generate utilization and peak-hour summary reports

---
### 2.3 Non-Functional Requirement
| Category | Requirement Title | Description |
| --- | --- | --- |
| *Performance* | Fast Booking & Locker Response | Users should not be kept waiting—checking court availability, confirming a slot, and unlocking an equipment locker must happen within 2 seconds during normal usage. |
| *Availability* | Reliable System & Locker Uptime | The booking platform should remain accessible at least 99.5% of the time, and smart lockers must include backup alerts or manual overrides if the internet connection drops. |
| *Scalability* | Smooth Peak-Hour Traffic | The system must comfortably support many players booking slots and renting gear at the same time during busy evenings and weekends without slowing down or causing double bookings. |
| *Security* | Safe Login & Locker Access | User accounts, booking passes, and locker unlock requests must be encrypted and restricted by role (Member, Staff, Admin) so only authorized users can access their reserved facilities and equipment. |
| *Reliability* | Accurate Booking & Rental Records | Slot reservations, payment deductions, and locker checkout logs must stay properly synced so players are never charged if a locker fails to open or a slot becomes unavailable. |
| *Usability* | Easy Mobile & Self-Service Use | The booking screen and self-service locker instructions should be clear, mobile-friendly, and easy to read quickly even in bright outdoor fields or dim indoor courts. |
| *Maintainability* | Organized Code & Documentation | Project files (docs/meetings/, docs/requirements/, docs/design/) and system modules must be neatly structured and documented so each team member can update their part easily. |
| *Auditability* | Clear Activity & Locker History | Every booking update, locker unlock/return event, and admin change should be automatically logged with timestamps and user details to help resolve disputes or missing gear issues. |
| *Interoperability* | Smooth Hardware & Payment Sync | The software must communicate reliably with smart locker sensors and connect cleanly with online payment gateways without manual intervention. |
| *Data Privacy* | Protection of User Information | Personal details, booking history, and payment records of players must be kept confidential and protected against unauthorized access. |

# 4. Repository Structure
* `docs/meetings/` – Meeting minutes & discussion logs
* `docs/requirements/` – Stakeholder interview notes, survey results & requirement specs
* `docs/design/` – UML Use Case Diagrams & UI wireframes/mockups

* MUHAMMAD 
