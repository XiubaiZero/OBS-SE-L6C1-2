# Meeting 13 Agenda — Cross-Subsystem Contract, Identifier & Idempotency Audit

- **Module:** CHC6173 Software Engineering (Semester 1, 2026–2027)
- **Group:** L6C1-2
- **Meeting Number:** 13 (Week 14)
- **Scheduled Date & Time:** Wednesday, 9 December 2026, 19:30–20:30 (GMT+8)
- **Location:** Library Group Study Room 204
- **Agenda Published:** Monday, 7 December 2026
- **Chair:** `202318010123`
- **Minute Taker:** `202318010110`
- **Expected Attendees:** `202318010123`, `202318010110`, `202318010121`, `202318010111`

## Objectives
1. Perform a line-by-line contract consistency check across `TeamPart_L6C1-2` and all four individual subsystem reports (closing ISS-13).
2. Verify end-to-end shared identifiers, retry/idempotency semantics, and least-privilege access rules across the full AutoCare lifecycle (booking → assignment → repair & parts → billing → payment).
3. Prepare for the Week 15 formatting, referencing, and anonymity compliance audit.

## Agenda Items
| Time | Topic | Lead |
|---|---|---|
| 19:30–19:50 | Walking through end-to-end lifecycle trace #1: Owner/ServiceDesk booking (`appointmentId`, `IOwnerDirectory`, `IScheduling`, `IAppointmentManagement`) → Task assignment (`taskId`, `IMechanicAvailability`) → Repair tracking (`IRepairStatus`, `findTaskByAppointment`) | `202318010123`, `202318010121`, `202318010110` |
| 19:50–20:10 | Walking through end-to-end lifecycle trace #2: Workshop parts request (`jobId` → `recordId`, `requestId`, `IInventoryCatalog`, `IPartsFulfilment`) → Inventory fulfilment & supplier ordering (`IStockTransaction`, `ISupplierOrdering`) → Billing & Payment (`IInvoiceFinalisation`, `IServiceBillingRequiredAPI`, `IPaymentChargeRequiredAPI`) | `202318010110`, `202318010111`, `202318010123` |
| 20:10–20:20 | Reviewing final `TeamPart_L6C1-2.png` visual legibility and legend completeness | `202318010111` |
| 20:20–20:30 | Setting formatting checklist for Meeting 14 (Spec Section 4.2) | `202318010123` |

## Pre-Meeting Preparation
- Bring full draft individual reports (Tasks 1–4) and the latest `TeamPart_L6C1-2` draft for live cross-referencing.
