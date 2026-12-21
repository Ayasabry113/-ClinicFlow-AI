# ClinicFlow AI – System Features

This document describes the implemented features and workflow architecture of ClinicFlow AI, based on the current n8n workflow configuration.

## 1. AI-Powered Patient Interaction

ClinicFlow AI provides an AI-powered clinic assistant through Telegram.

Patients can communicate naturally in Arabic or English. They do not need to use special commands to request normal patient services.

**Capabilities:**
- Understand natural-language booking requests.
- Collect missing appointment information.
- Answer appointment-related questions.
- Check appointment availability.
- Book appointments after explicit patient confirmation.
- Retrieve and display only the requesting patient's appointments.
- Handle cancellation and rescheduling requests through the AI Agent.

Administrative commands are handled separately from ordinary patient conversations.

## 2. Dynamic Doctor Schedule Management

Google Sheets is the official source of truth for the doctor's working schedule.

The AI Agent retrieves the schedule before checking availability or processing a booking or rescheduling request.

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

The system uses the schedule retrieved from Google Sheets rather than relying only on hardcoded availability assumptions.

## 3. Appointment Availability Calculation

Google Calendar stores booked appointments only. Available slots are calculated dynamically using:

1. The doctor's working schedule from Google Sheets.
2. The appointment duration returned by the schedule.
3. Existing bookings retrieved from Google Calendar.
4. The current date and time in the `Africa/Cairo` timezone.

The AI Agent generates valid appointment slots and removes any slot that overlaps with an existing booking.

**Overlap condition:**

```text
slot_start < existing_event_end
AND
slot_end > existing_event_start
```

Only future slots within the doctor's working hours are offered to patients.

The `get_calendar_events` tool is configured to retrieve all events for the requested calendar day.

## 4. Secure Appointment Booking

The main workflow delegates confirmed bookings to the dedicated n8n sub-workflow:

**ClinicFlow - Safe Booking**

The AI Agent is instructed to use this workflow as the only method for creating patient appointments.

### Booking Process

1. The AI Agent retrieves the doctor's schedule.
2. It checks Google Calendar for existing appointments on the requested date.
3. It validates the requested slot against working hours, appointment duration, and the current Cairo time.
4. The patient is shown the appointment details and must explicitly confirm.
5. The AI Agent calls `ClinicFlow - Safe Booking` through the `Call n8n Workflow Tool1` node.
6. The sub-workflow handles the Supabase booking lock and Google Calendar event creation.
7. The sub-workflow returns its result to the main workflow.
8. The AI Agent confirms the appointment only when the tool returns `success = true`.

### Booking Tool Inputs

| Input | Description |
|---|---|
| `slot_start` | Confirmed appointment start in ISO 8601 format with the Cairo timezone offset |
| `slot_end` | Appointment end in ISO 8601 format with the Cairo timezone offset |
| `patient_name` | Patient's full name |
| `telegram_chat_id` | Telegram Chat ID of the requesting patient |

### Google Calendar Event Information

The AI Agent's booking instructions specify the following event details.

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

The Telegram Chat ID stored in the event description is used for patient ownership verification.

## 5. Concurrent Booking Protection

ClinicFlow AI uses the Supabase `booking_locks` table as part of the secure booking process.

The table stores booking lock information, including:

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `slot_start` | Appointment start time (`timestamptz`) |
| `slot_end` | Appointment end time (`timestamptz`) |
| `telegram_chat_id` | Patient's Telegram identifier |
| `status` | Booking lock status |
| `created_at` | Lock creation timestamp |

The current booking design uses a database-level uniqueness rule on `slot_start` to prevent two requests from successfully locking the same appointment start time.

The lock lifecycle is:

**Successful booking:**
```text
PROCESSING → BOOKED
```

**Calendar event creation failure:**
```text
PROCESSING → Lock Deleted
```

**Lock creation failure:**
```text
Booking is rejected; no calendar event is created
```

This database protection provides a second layer of protection in addition to the AI Agent's availability check against Google Calendar.

## 6. Patient Appointment Management

Patients can manage their own appointments through ordinary Telegram messages in Arabic or English.

### View Appointments

- Retrieve events from Google Calendar for the requested date.
- Read the Telegram Chat ID stored in each event description.
- Compare it with the current Telegram Chat ID.
- Display only appointments belonging to the requesting patient.

### Cancel Appointments

The main AI Agent connects to the dedicated sub-workflow:

**ClinicFlow - Safe Cancel**

The AI Agent's tool description instructs it to:
- Identify the exact appointment using the event ID returned by `get_calendar_events`.
- Call the cancellation workflow only after the patient explicitly confirms the selected appointment.
- Pass the event ID and the current patient's Telegram Chat ID to the sub-workflow.
- Interpret the returned `success` and `reason` values.
- Confirm cancellation only when the sub-workflow returns `success = true`.

The cancellation sub-workflow is intended to perform the ownership check and coordinate removal of the Google Calendar event and its Supabase booking lock. Its tool description identifies outcomes such as `not_owner`, `not_found`, and `past_appointment`.

Patients do not need to send `/cancel` to request cancellation; they can explain their request naturally.

### Reschedule Appointments

The main AI Agent connects to the dedicated sub-workflow:

**ClinicFlow - Safe Reschedule**

The AI Agent's tool description instructs it to:
- Identify the existing appointment using its Google Calendar event ID.
- Verify ownership and check that the new slot is available.
- Obtain explicit confirmation from the patient before making the change.
- Pass the existing event ID, new start and end times, and the current patient's Telegram Chat ID to the sub-workflow.
- Confirm rescheduling only when the sub-workflow returns `success = true`.

The rescheduling sub-workflow is intended to coordinate the new Supabase lock and the update to the existing Google Calendar event, while preserving the existing event rather than creating a duplicate. Its tool description identifies outcomes such as `not_owner`, `not_found`, `past_appointment`, `new_slot_in_past`, `same_slot`, and `slot_taken`.

## 7. Patient Ownership Verification

Telegram Chat ID is the primary identifier for patient ownership.

The ownership check compares:

```text
Current Telegram Chat ID
```

with:

```text
Telegram Chat ID stored in the Google Calendar event description
```

The secure cancellation and rescheduling tools receive the current Telegram Chat ID together with the selected event ID. The patient must not be authorized based only on a matching name or knowledge of another patient's appointment details.

The AI Agent is also instructed not to disclose another patient's private appointment information.

## 8. Administrator Management

Administrator commands are routed separately from patient messages.

### Administrator Authentication

The `Verify Admin ID` node checks that:
- The incoming message is a command.
- The sender's Telegram Chat ID matches the configured administrator Chat ID.

Only messages that pass this check enter the `Switch – Admin Commands` route.

### Supported Commands

| Command | Action |
|---|---|
| `/admin` | Sends the administrator dashboard instructions |
| `/appointments` | Retrieves and displays upcoming calendar appointments |
| `/cancel <event_id>` | Cancels the selected appointment |

### Administrator Cancellation Process

1. The administrator sends `/cancel` with the event ID.
2. The workflow retrieves the event from Google Calendar.
3. The workflow deletes the calendar event.
4. The workflow deletes the matching row from Supabase `booking_locks`, using the event's `start.dateTime` as the `slot_start` filter.
5. The workflow sends an administrator confirmation.
6. The workflow sends a cancellation notification to the Telegram Chat ID stored in the event description.

The administrator route is separate from the patient-facing AI Agent cancellation tool.

## 9. Automated Appointment Reminders

A scheduled n8n branch checks upcoming appointments every 15 minutes.

The reminder workflow:
- Retrieves calendar events in the approximately 24-hour reminder window.
- Checks the Google Sheets reminder log for an existing reminder key.
- Sends a Telegram reminder to the Chat ID stored in the event description when a reminder has not already been logged.
- Appends a reminder record to the log to help prevent duplicate notifications.

## 10. Error Handling and Reliability

The AI Agent and secure booking tool are instructed to use actual tool results rather than assume an operation succeeded.

| Situation | Expected behavior |
|---|---|
| Schedule retrieval fails | Inform the patient that the schedule is unavailable |
| Calendar returns no events | Treat the requested date as having no existing bookings |
| Calendar request fails | Do not assume the requested slot is available |
| Supabase lock creation fails | Do not create the calendar event |
| Calendar event creation fails | The booking workflow should roll back the lock |
| Booking tool returns `success = true` | Confirm the booking |
| Booking tool returns `success = false` | Do not confirm the booking |
| Cancellation or rescheduling ownership cannot be verified | Do not proceed with the requested change |
| Cancellation or rescheduling tool fails | Do not claim the operation succeeded |

The cancellation and rescheduling sub-workflows return a `success` result and a reason code for the AI Agent to interpret.

## 11. Security and Privacy

- Administrator commands are routed only after Telegram Chat ID verification.
- Patient ownership is based on Telegram Chat ID, not patient name alone.
- Patients may manage only their own appointments.
- The AI Agent must obtain explicit patient confirmation before booking, cancelling, or rescheduling.
- Booking, cancellation, and rescheduling success messages depend on the corresponding tool result.
- Credentials must be configured securely inside n8n.
- Do not publish real patient information, access tokens, administrator IDs, or private account identifiers in the repository.

## 12. Current Workflow Architecture

The current project contains a main workflow and dedicated sub-workflows for secure appointment operations.

### Main Workflow

1. `Telegram Trigger` receives incoming Telegram messages.
2. `Verify Admin ID` checks whether the sender is the authorized administrator sending a command.
3. Authorized administrator commands are routed to `Switch – Admin Commands`.
4. Other messages are passed to `AI Agent`.
5. The AI Agent uses Google Sheets to retrieve the doctor's schedule.
6. The AI Agent uses Google Calendar to retrieve booked appointments.
7. After explicit confirmation, the AI Agent calls the appropriate secure booking, cancellation, or rescheduling sub-workflow.
8. The AI Agent's response is sent back to the patient through Telegram.

### Dedicated Sub-workflows

- `ClinicFlow - Safe Booking`
- `ClinicFlow - Safe Cancel`
- `ClinicFlow - Safe Reschedule`

### Additional Main Workflow Branches

- Administrator appointment listing and cancellation.
- Scheduled 24-hour appointment reminders.
- Google Sheets reminder logging to help prevent duplicate reminders.

## 13. Planned Improvements

The following items should be considered planned until they are implemented and tested:

- Safely recover stale `PROCESSING` booking locks.
- Improve failure recovery and monitoring across all appointment operations.
- Add automated tests for simultaneous booking requests.
- Add end-to-end tests for patient ownership, cancellation, and rescheduling.
- Review and validate all exported workflow JSON files before publishing them.

---

This document describes the current project configuration and the intended behavior expressed in the connected tool descriptions. Each sub-workflow should be tested independently before its behavior is presented as production-verified.
