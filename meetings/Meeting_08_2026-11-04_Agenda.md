# Meeting 08 Agenda — Whole-System Integration Decisions & Task 3 Component Selection

- **Module:** CHC6173 Software Engineering (Semester 1, 2026–2027)
- **Group:** L6C1-2
- **Meeting Number:** 08 (Week 9)
- **Scheduled Date & Time:** Wednesday, 4 November 2026, 19:30–20:30 (GMT+8)
- **Location:** Library Group Study Room 204
- **Agenda Published:** Monday, 2 November 2026
- **Chair:** `202318010111`
- **Minute Taker:** `202318010123`
- **Expected Attendees:** `202318010123`, `202318010110`, `202318010121`, `202318010111`

## Objectives
1. Review Week 8 lecturer verbal feedback on Task 2(a) and ratify all four cross-subsystem integration decisions for Task 2(b) (`TeamPart_L6C1-2`).
2. Lock in shared identifier conventions across Owner, ServiceDesk, Workshop, Inventory, and Billing.
3. Confirm each member's selected microservice for Task 3 Detailed Design (Class Diagram + Sequence Diagram) ahead of the Week 10 milestone.

## Agenda Items
| Time | Topic | Lead |
|---|---|---|
| 19:30–19:40 | Debrief Week 8 lecturer verbal feedback on Task 2(a) | All |
| 19:40–20:00 | Ratifying Task 2(b) integration additions: shared `Billing Service`, `IOwnerDirectory`, `IMechanicAvailability`, `findTaskByAppointment`, single-writer booking via `Booking Manager` | `202318010123`, `202318010121` |
| 20:00–20:15 | Ratifying Workshop ↔ Inventory adapter mapping (`InventoryClient`, `jobId` → `recordId`, idempotent `requestId`) and external providers (`Payment Gateway`, `External Supplier System`) | `202318010110`, `202318010111` |
| 20:15–20:25 | Selecting unique, non-trivial microservices for Task 3(a) & 3(b) | All |
| 20:25–20:30 | Assigning Week 10 Task 3 drafting milestones | `202318010111` |

## Pre-Meeting Preparation
- Review both interface mapping proposals committed to GitHub on 3 November.
