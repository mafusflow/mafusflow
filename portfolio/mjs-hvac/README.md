# MJS HVAC — AI Voice Receptionist & Appointment Automation

**Portfolio status:** Five appointment workflows previously reported published and tested. Full telephony, conversational voice integration and production readiness are not independently verified.

## Business problem

HVAC service businesses receive customer calls for availability, new bookings, rescheduling and cancellations. Manual coordination can interrupt technicians and office staff. This portfolio project separates appointment operations from the conversational interface so scheduling logic can be tested and maintained independently.

## High-level architecture

The diagram is conceptual. It illustrates the intended voice integration and the documented appointment workflow family; it is not a live workflow export.

```mermaid
flowchart TD
    A[Customer call] -. Intended voice interface .-> B[Vapi or Twilio integration]
    B -. Tool request .-> C[n8n appointment routing]
    D[Test request] --> C
    C --> E[Check Availability]
    C --> F[Find Appointment]
    C --> G[Book Appointment]
    C --> H[Reschedule Appointment]
    C --> I[Cancel Appointment]
    E --> J[Google Calendar]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Structured result]
    K -. Intended voice response .-> B
```

Dashed links represent intended voice-side behavior, not a verified end-to-end call path.

## Workflow responsibilities

| Workflow | Responsibility |
|---|---|
| Check Availability | Inspect calendar availability for a requested appointment window |
| Find Appointment | Retrieve the relevant appointment for lookup or subsequent changes |
| Book Appointment | Create a calendar appointment after validating request details |
| Reschedule Appointment | Change an existing appointment to a requested available slot |
| Cancel Appointment | Cancel the identified appointment following confirmation |

## Technology and integration boundaries

| Technology | Role |
|---|---|
| n8n | Appointment orchestration and webhook-based workflow interfaces |
| Google Calendar | Test calendar and appointment records |
| Vapi | Intended conversational voice-agent interface; full integration pending verification |
| Twilio | Intended telephony and SMS integration; full outbound flow pending verification |
| Gmail / Google Workspace | Supporting notification and business tools within the project scope |

CRM synchronization, reminders, call transfer, FAQs and emergency routing are intended extensions or capabilities requiring separate validation. They are not represented as confirmed production features.

## Example interaction

This synthetic scenario illustrates the desired booking behavior, not a recorded customer call.

1. A caller requests an AC maintenance appointment.
2. The interface collects the required appointment details and requested time.
3. Check Availability returns a result.
4. The caller confirms an available slot.
5. Book Appointment creates an event in the test calendar and returns the result.
6. The intended voice interface communicates the confirmed booking only after a successful workflow response.

## Validation and safeguards

Previous project work reported publication and successful testing of the five appointment workflows. Fresh execution logs and current integration health have not been inspected for this public case study.

| Acceptance scenario | Expected behavior |
|---|---|
| Available time window | Return eligible slots using the correct business timezone |
| Occupied time window | Do not offer an unavailable slot |
| Valid new booking | Create one appointment and return a confirmation |
| Ambiguous appointment lookup | Request clarification rather than selecting an unrelated record |
| Rescheduling | Confirm the new slot before modifying the identified event |
| Cancellation | Confirm the target appointment and avoid unintended removal |
| Repeated request or integration failure | Avoid duplicate side effects and communicate the failure clearly |
| Potential emergency or safety issue | Escalate according to an approved business protocol; do not provide unsafe repair advice |

These are documented acceptance criteria, not newly executed tests. Production deployment requires separate verification of concurrent booking behavior, idempotency, authentication, call routing, notification delivery, privacy and recording consent, timezone handling and fallback procedures.

## Business value

The system is intended to reduce routine scheduling work, improve consistency of calendar operations and support responsive customer service. No numerical savings, call-handling rates or actual client outcomes are claimed.

## Portfolio and contact

- [MafusFlow visual portfolio](https://www.behance.net/mafus_flow)
- [Return to technical portfolio](../README.md)
- [Publishing standards](../../docs/portfolio-publishing-standards.md)

This sanitized case study excludes real customer details, phone numbers, calendar identifiers, credentials, live webhook URLs and private workflow exports.
