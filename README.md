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
* *Table Discovery & Slot Booking (Module 1):* Enables authenticated UMT users to browse library zones, filter tables by seating capacity, power outlet availability, or study area type, and reserve available time slots without overlapping bookings.
* *Check-In, Occupancy & Release Management (Module 2):* Supports user check-in upon arrival and automatically releases unclaimed reservations after a defined grace period so tables return to the available pool.
* *Booking History, Modifications & Notifications (Module 3):* Allows users to view active and past bookings, cancel or modify reservations within policy constraints, and receive booking reminders or expiration notices.
* *Administration & Utilization Reporting (Module 4):* Provides library staff and administrators with functions to configure tables and zones, manage policy exceptions or user violations, and generate usage reports to support resource planning.

#### Benefit and System Capabilities
* *UMT Students and Researchers:* Reduces time spent searching for available study tables, enforces clear reservation rules, and supports fairer access during high-demand periods.
* *Library Staff and Administrators:* Improves oversight of seating availability, reduces disputes over unattended tables, and supplies occupancy data for space and peak-period management.

---
### 1.3 Team Structure & Module Roles

Each group member is responsible for managing the requirements, use case modeling, and UI design for one core module:

| No. | Member Name | Matric No. | Assigned Core Module / Function | Key Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| 1 | MUHAMMAD ZAIDAN HARITH BIN ZALATEF | S86355 | Module 1: Table Discovery & Slot Booking | Main focus on Requirements: Ran the student survey and PSNZ staff interviews, wrote Functional & Non-Functional Requirements (focused on Module 1), and helped out with other parts of the report. |
| 2 | MUHAMMAD AZRUL NAUFAL BIN MOHD AZIZI | S85072 | Module 2: CheckIn, Occupancy & Release Management | Main focus on Requirements: Helped with staff interviews, went through the survey results, wrote Functional & Non-Functional Requirements (focused on Module 2), and pitched in on documentation. |
| 3 | MUHAMMAD AQIL DANISH BIN YUSOFF | S87290 | Module 3: Booking History, Modifications & Notifications | Main focus on Use Case & Design: Built Use Case Diagrams, Use Case Descriptions, and UI/System Design (focused on Module 3), while helping with other modeling work. | 
| 4 | MUHAMMAD HAZIQ HAIKAL BIN ZAIDI | S85722 | Module 4: Administration & Utilization Reporting | Main focus on Use Case & Design: Built Use Case Diagrams, Use Case Descriptions, and UI/System Design (focused on Module 4), while helping with other design tasks. |
---
#### 1.3.1 Project Timeline & Milestones

| Week / Date | Milestone / Activity | Status |
| :--- | :--- | :--- |
| WEEK 3: 22/10/2026| PROJECT TITLE & CREATE GITHUB REPOSITORY | DONE |
| WEEK 5: 5/11/2026 |MILESTONE 1: REQUIREMENTS & USE CASE| DONE |
| WEEK 7: 19/11/2026 |MILESTONE 2: SYSTEM DEISGN | DONE |
|WEEK 12: 24/12/2026| FINAL REPORT SUBMISSION |-|
---

## 2. System Requirements
---
### 2.1 Stakeholder Identification & Requirement Gathering

#### Stakeholder Identification
| Stakeholder Group | Role / Description | Key Needs & Concerns |
| :--- | :--- | :--- |
| **UMT Students & Researchers** | Main users who look for, book, and use study tables and booths at PSNZ. | Check live seat availability before walking from floor to floor, book slots easily on phone or laptop, check in quickly, and avoid tables being held by unattended bags. |
| **PSNZ Library Staff** | Staff on duty who monitor study floors, enforce library rules, and assist students. | See live occupancy by zone, handle manual check-ins or releases when needed, settle seat disputes, and spot unclaimed or overdue bookings easily. |
| **Project Development Team** | Group members responsible for gathering requirements, designing, building, and testing the system. | Clear user needs, well-defined module scopes, and accurate library policies so every feature works as expected. |

#### Requirement Gathering Methods
1. **Online Student Survey:** Shared a short questionnaire with UMT students to find out the main problems they face when looking for seats during busy weeks, how long they usually study, and what table filters matter most (such as plug points, table size, and quiet or discussion areas).
2. **Interview with PSNZ Staff:** Spoke with library staff at Pusat Sumber Sultanah Nur Zahirah (PSNZ) to understand how seating is currently managed, what happens during peak hours, how unattended bags are handled, and what usage data helps them most.

---
### 2.2 Functional Requirement
Functional requirements define the actions the system must take in accepting and processing inputs, and processing and generating outputs, based on validated stakeholder needs.

#### Module 1: Table Discovery & Slot Booking
|NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall authenticate UMT users and verify their eligibility before allowing table reservations. |
| 2 | The system shall accept filter inputs (zone, seating capacity, power outlet availability, study area type, date, and time slot) and display matching tables with real-time availability status. |
| 3 | The system shall validate that the selected table and time slot are available and do not overlap with existing reservations or maintenance blocks. |
| 4 | The system shall record valid bookings, generate a unique booking confirmation ID, and update the table status to reserved. |

#### Module 2: Check-In, Occupancy & Release Management
| NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall allow users to submit a check-in action upon arrival and update the booking status to occupied. |
| 2 | The system shall monitor elapsed time after the reservation start time and automatically release unclaimed tables once the grace period expires. |
| 3 | The system shall log no-show or late check-in events against the user's account according to library policy and return released slots to the available pool. |

#### Module 3: Booking History, Modifications & Notifications
| NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall retrieve and display a user's upcoming, active, and past table reservations. |
| 2 | The system shall process cancellation or time-slot modification requests when submitted before the policy cut-off time and update slot availability accordingly. |
| 3 | The system shall generate and send timely notifications for booking confirmations, upcoming session reminders, grace-period warnings, and automatic releases. |

#### Module 4: Administration & Utilization Reporting
| NO. | Requirement Description |
| :--- | :--- |
| 1 | The system shall allow authorized library staff and administrators to add, update, or deactivate library zones, tables, operating hours, and booking rules. |
| 2 | The system shall allow authorized staff to review occupancy statuses, handle manual check-ins/releases or policy overrides, and manage user violation records. |
| 3 | The system shall process reservation and occupancy data over a selected date range to generate utilization and peak-hour summary reports

---
### 2.3 Non-Functional Requirement
| Category | Requirement Title | Description |
| :--- | :--- | :--- |
| *Performance* | Fast Search & Booking Response | Filtering library tables, viewing live slot availability, confirming a booking, and checking in should finish within 2 seconds during normal library use. |
| *Availability* | Steady System Availability | The booking system should stay accessible at least 99.5% of the time during library hours, and show a clear notice if a table or zone is temporarily unavailable. |
| *Scalability* | Handling Peak Exam Traffic | The system should handle many UMT students searching, booking, and checking in at the same time during exam and assignment peaks without slowing down or double-booking tables. |
| *Security* | UMT Login & Role Control | Login details, sessions, and actions should be protected and limited by role (Student, Library Staff, Admin) so users can only access features meant for them. |
| *Reliability* | Accurate Booking & Check-In State | Reservations, check-ins, grace-period timers, and automatic releases need to stay in sync so students are not wrongly marked as no-shows or given conflicting slots. |
| *Usability* | Easy Use on Phone or Laptop | The layout should work smoothly on mobile screens and laptops so students moving around PSNZ can find or manage a table quickly without confusion. |

# 4. Repository Structure
* `docs/meetings/` – Meeting minutes & discussion logs
* `docs/requirements/` – Stakeholder interview notes, survey results & requirement specs
* `docs/design/` – UML Use Case Diagrams & UI wireframes/mockups

