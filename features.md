# ClinicFlow AI — Features

ClinicFlow AI automates clinic appointment management through a Telegram bot and an n8n workflow.

## 1. Patient Features

### Appointment booking
- Patients can describe the appointment they need in natural language.
- The AI Agent interprets the requested date, time, and patient details.
- The workflow checks the doctor's working schedule in Google Sheets.
- The workflow checks Google Calendar for existing appointments before creating a booking.

### Availability checking
- Uses the clinic's configured working days and hours.
- Checks booked calendar events to avoid scheduling conflicts.
- Uses the `Africa/Cairo` time zone.

### Appointment cancellation
- Patients can request cancellation of their own appointments.
- The workflow uses the Telegram Chat ID to verify appointment ownership.
- A patient must not be able to cancel another patient's appointment.
- If ownership cannot be verified, the workflow must not delete the event.

### Appointment rescheduling
- Patients can request a change to their own appointment.
- The workflow must verify ownership before updating an event.
- The new time must be checked against the schedule and existing bookings.
- The patient should receive confirmation only after the update succeeds.

## 2. Administrator Features

- Admin commands are routed separately from ordinary patient messages.
- The administrator's Telegram Chat ID is checked before admin actions are allowed.
- The administrator can view upcoming appointments.
- The administrator can cancel any appointment.
- After a successful admin cancellation, the patient associated with the event is notified through Telegram.

## 3. Automated Reminders

- A Schedule Trigger checks for appointments approaching the reminder window.
- The workflow sends a reminder approximately 24 hours before the appointment.
- A Google Sheets reminder log records sent reminders.
- The log helps prevent the same reminder from being sent repeatedly.

## 4. Integrations

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and routing |
| AI Agent / LLM | Understands natural-language requests |
| Telegram Bot API | Patient and administrator communication |
| Google Sheets | Doctor schedule and reminder log |
| Google Calendar | Appointment storage and availability checks |
| Simple Memory | Conversation context |

## 5. Current Schedule Example

- Working days: Saturday–Thursday
- Working hours: 10:00 AM–8:00 PM
- Appointment duration: 60 minutes
- Time zone: `Africa/Cairo`
- Friday: Closed

## 6. Important Authorization Requirement

The AI Agent's instructions are not sufficient to secure cancellation or rescheduling. The n8n workflow must compare the requesting user's Telegram Chat ID with the Telegram Chat ID stored in the appointment event before deleting or updating it. Admin actions must pass a separate administrator identity check.
