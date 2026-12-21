# ClinicFlow AI – System Features

This document describes the main features and functional capabilities of ClinicFlow AI.

## 1. AI-Powered Patient Interaction

ClinicFlow AI provides an AI-powered assistant through Telegram.

Patients can communicate naturally in Arabic or English without needing to understand the internal booking system.

**Capabilities:**
- Understand patient booking requests.
- Collect missing appointment information.
- Answer appointment-related questions.
- Check availability.
- Provide booking confirmations.
- Handle appointment management requests.

## 2. Dynamic Doctor Schedule Management

Google Sheets is the official source of truth for the doctor's schedule.

The AI Agent retrieves schedule information before checking availability or processing a booking.

**Schedule information includes:**
- Working days.
- Working start time.
- Working end time.
- Appointment duration.

**Current configuration:**

| Setting | Value |
|---|---|
| Working days | Saturday – Thursday |
| Working hours | 10:00 AM – 8:00 PM |
| Appointment duration | 60 minutes |
| Day off | Friday |
| Time zone | Africa/Cairo |

The system uses the retrieved schedule instead of relying on hardcoded availability assumptions.

## 3. Appointment Availability Calculation

Google Calendar stores booked appointments only.

The system calculates available slots dynamically using:

1. Doctor's working schedule from Google Sheets.
2. Appointment duration.
3. Existing bookings from Google Calendar.
4. Current Cairo date and time.

The system generates possible appointment slots and removes any slot that overlaps with an existing booking.

**Overlap condition:**

```text
slot_start < existing_event_end
AND
slot_end > existing_event_start
```

Only valid future slots within working hours are displayed to patients.

## 4. Secure Appointment Booking

The booking process uses a dedicated n8n sub-workflow:

**ClinicFlow - Safe Booking**

This workflow is responsible for securely creating confirmed appointments.

### Booking Process

1. The AI Agent checks the requested slot.
2. The patient receives the appointment details.
3. The patient explicitly confirms the booking.
4. The AI Agent invokes the secure booking workflow.
5. Supabase attempts to create a booking lock.
6. Google Calendar creates the appointment event.
7. Supabase updates the lock status to `BOOKED`.
8. The workflow returns the booking result.
9. The AI Agent confirms the appointment only if `success = true`.

### Google Calendar Event Structure

**Summary:**
```text
Appointment - Patient Full Name
```

**Description:**
```text
Patient Name: [Full Name]
Telegram Chat ID: [Current Telegram Chat ID]
Doctor: Dr. Ahmed
```

This information supports appointment ownership verification.

## 5. Concurrent Booking Protection

ClinicFlow AI uses Supabase to prevent duplicate bookings caused by simultaneous booking requests.

### Supabase Table: booking_locks

| Column | Type | Purpose |
|---|---|---|
| id | int8 | Primary key |
| slot_start | timestamptz | Appointment start |
| slot_end | timestamptz | Appointment end |
| telegram_chat_id | text | Patient identifier |
| status | text | Booking status |
| created_at | timestamptz | Lock creation timestamp |

### Unique Constraint

A unique constraint named:

```text
unique_booking_slot
```

is applied to:

```text
slot_start
```

This ensures that only one booking lock can be created for a specific appointment start time.

### Booking Lock Lifecycle

**Successful booking:**

```text
PROCESSING → BOOKED
```

**Failed calendar creation:**

```text
PROCESSING → Lock Deleted
```

**Lock creation failure:**

```text
UNAVAILABLE
```

### Why This Matters

Two patients may check the same appointment before either booking is created.

The initial calendar availability check alone cannot prevent this race condition.

The Supabase unique constraint provides database-level protection against two successful lock creations for the same slot.

## 6. Patient Appointment Management

Patients can manage their own appointments through Telegram.

### View Appointments
- Retrieve appointments from Google Calendar.
- Compare the Telegram Chat ID in the event description with the current user's Telegram Chat ID.
- Display only appointments belonging to the requesting patient.

### Cancel Appointments
- Identify the exact appointment.
- Verify ownership.
- Request confirmation when required.
- Cancel only the verified appointment.
- Confirm cancellation only after the cancellation operation succeeds.

### Reschedule Appointments
- Identify the original appointment.
- Verify ownership.
- Validate the new date and time.
- Check the new slot's availability.
- Request explicit confirmation.
- Update the existing calendar event rather than creating a duplicate.
- Confirm only after the update succeeds.

## 7. Patient Ownership Verification

Telegram Chat ID is the primary identifier used to verify appointment ownership.

The system compares:

```text
Current Telegram Chat ID
```

with:

```text
Telegram Chat ID stored in the Google Calendar event description
```

A patient cannot cancel or reschedule another patient's appointment.

The system never relies on the patient's name alone for authorization.

## 8. Administrator Management

A separate Admin Workflow handles administrative commands.

**Supported operations:**
- Administrator authentication.
- View clinic appointments.
- Cancel appointments.
- Notify patients after successful administrative cancellation.

The administrator workflow verifies the authorized Telegram Chat ID before executing administrative operations.

Administrative commands are not handled as ordinary patient requests by the AI Agent.

## 9. Automated Appointment Reminders

A scheduled n8n workflow checks upcoming appointments periodically.

**Reminder capabilities:**
- Retrieve upcoming appointments.
- Identify appointments requiring reminders.
- Send Telegram notifications.
- Log sent reminders to help prevent duplicate notifications.

## 10. Error Handling and Reliability

The system includes separate handling for important booking outcomes.

| Situation | Expected behavior |
|---|---|
| Schedule retrieval fails | Inform patient that schedule is unavailable |
| Calendar returns no events | Treat date as having no existing bookings |
| Calendar request fails | Do not assume availability |
| Supabase lock creation fails | Do not create the calendar event |
| Calendar event creation fails | Attempt to delete the booking lock |
| Booking succeeds | Return `success = true` |
| Booking fails | Never confirm the appointment |

The AI Agent must inspect the actual booking tool result before confirming a booking.

## 11. Security and Privacy

- Patient ownership is verified using Telegram Chat ID.
- Patients cannot cancel or reschedule other patients' appointments.
- Administrative operations require administrator authorization.
- Appointment confirmations depend on successful tool execution.
- Credentials must be configured securely inside n8n.
- Real patient information and access tokens must not be published in the repository.

## 12. Planned Improvements

The following improvements are planned and should not be considered completed features until implemented and tested:

- Release booking locks after successful cancellations.
- Update booking locks during rescheduling.
- Safely recover stale `PROCESSING` locks.
- Improve failure recovery and monitoring.
- Add automated tests for simultaneous booking requests.
