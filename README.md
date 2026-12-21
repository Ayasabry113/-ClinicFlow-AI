# ClinicFlow AI 🏥

### AI-Powered Clinic Appointment Booking & Management System

ClinicFlow AI is an AI-powered clinic appointment booking and management system built using **n8n, Telegram, Google Sheets, Google Calendar, and Supabase**.

The system allows patients to interact with an AI assistant through Telegram to check appointment availability, book appointments, view their bookings, cancel or reschedule their own appointments, and receive automated reminders.

It also provides a separate administrator workflow for managing clinic appointments.

## 🚀 Key Features

### 1. AI-Powered Patient Assistant
- Understands natural-language messages in Arabic and English.
- Checks the doctor's official working schedule.
- Calculates available appointment slots.
- Books appointments after explicit patient confirmation.
- Allows patients to view their own appointments.
- Supports patient cancellation and rescheduling with ownership verification.

### 2. Secure Appointment Booking
ClinicFlow AI uses a dedicated n8n sub-workflow called **ClinicFlow - Safe Booking**.

The booking process:
1. The AI Agent checks appointment availability.
2. The patient explicitly confirms the selected slot.
3. The main workflow calls the secure booking sub-workflow.
4. Supabase creates a booking lock (`PROCESSING`) for the requested slot.
5. Google Calendar creates the appointment event.
6. Supabase updates the lock status to `BOOKED`.
7. The result is returned to the main workflow.

If the lock cannot be created, the slot is reported as unavailable. If the calendar event cannot be created, the lock is rolled back (deleted) so the slot is not blocked. The AI Agent confirms a booking only when the sub-workflow returns `success = true`.

### 3. Concurrent Booking & Overlap Protection
The system uses a **Supabase (PostgreSQL) exclusion constraint** to prevent two appointments from overlapping, including two patients trying to book at the same moment.

- `slot_start` and `slot_end` are stored as `timestamptz`.
- A `gist` exclusion constraint on `tstzrange(slot_start, slot_end)` rejects any lock that overlaps an existing one (for example, 4:30–5:30 PM is rejected if 4:00–5:00 PM is already locked).
- Back-to-back appointments (4:00–5:00 PM then 5:00–6:00 PM) are allowed.
- Only the request that successfully creates the lock proceeds to Google Calendar event creation.
- A failed booking attempt is never reported to the patient as a successful appointment.

This works as a second layer of protection on top of the AI Agent's availability check against Google Calendar.

### 4. Appointment Management
Cancellation and rescheduling are handled by dedicated sub-workflows, and ownership is verified **in the workflow itself**, not only in the AI prompt.

**ClinicFlow - Safe Cancel**
- Fetches the event from Google Calendar.
- Compares the Telegram Chat ID stored in the event description with the requesting patient's Chat ID.
- Rejects appointments that are not found, not owned by the patient, or already in the past.
- Deletes the calendar event and releases the Supabase lock.

**ClinicFlow - Safe Reschedule**
- Performs the same ownership checks, and also rejects a new slot in the past or identical to the current one.
- Creates a lock for the new slot first, then updates the existing calendar event (no duplicate event is created).
- Releases the old lock after a successful update, and rolls back the new lock if the calendar update fails.

Both sub-workflows return `success` and a `reason` code (for example `not_owner`, `not_found`, `slot_taken`) that the AI Agent translates into a clear message for the patient.

### 5. Administrator Workflow
- Separate administrator command handling (`/admin`, `/appointments`, `/cancel <event_id>`).
- Administrator identity verification by Telegram Chat ID.
- View upcoming appointments (shows a clear message when there are none).
- Cancel any appointment and release its Supabase lock.
- Notify the affected patient after successful administrator cancellation.
- Non-text messages (photos, stickers, voice) do not break the routing logic.

### 6. Automated Reminders
- Scheduled appointment reminder checks.
- Telegram reminder notifications.
- Reminder logging to help prevent duplicate messages.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| AI Agent / LLM | Natural-language understanding and decision-making |
| Telegram Bot API | Patient and administrator communication |
| Google Sheets | Doctor's official working schedule |
| Google Calendar | Booked appointment storage and availability checks |
| Supabase (PostgreSQL) | Booking locks and overlap protection |

## 🏗️ System Architecture

The system consists of a main workflow and three dedicated secure sub-workflows (booking, cancellation, rescheduling).

**Main Workflow:**
1. Telegram Trigger receives messages.
2. n8n verifies whether the sender is the administrator and routes administrator commands separately.
3. Patient messages are routed to the AI Agent.
4. The AI Agent retrieves schedule information from Google Sheets.
5. Existing appointments are checked using Google Calendar.
6. After explicit patient confirmation, the AI Agent invokes the appropriate secure sub-workflow.

**Secure Booking Sub-workflow:**
1. Receive the confirmed appointment details.
2. Create a booking lock in Supabase (`PROCESSING`).
3. Create the appointment event in Google Calendar.
4. Update the lock status to `BOOKED`.
5. Return the booking result to the main workflow (rollback on failure).

**Secure Cancel / Reschedule Sub-workflows:** verify ownership, validate the request, update Google Calendar and Supabase, and return a result with a reason code.

## 🗄️ Database: `booking_locks`

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `slot_start`, `slot_end` | Appointment time range (`timestamptz`) |
| `telegram_chat_id` | Owner of the booking |
| `patient_name` | Patient's name |
| `status` | `PROCESSING` or `BOOKED` |

Overlap protection:

```sql
create extension if not exists btree_gist;

alter table booking_locks
  add constraint no_overlapping_slots
  exclude using gist (tstzrange(slot_start, slot_end) with &&);
```

## 🗓️ Doctor Schedule Configuration

The current example configuration:

| Setting | Value |
|---|---|
| Working days | Saturday–Thursday |
| Working hours | 10:00 AM–8:00 PM |
| Appointment duration | 60 minutes |
| Time zone | Africa/Cairo |
| Day off | Friday |

Google Sheets is the source of truth for the doctor's working schedule.

## 📁 Repository Structure

```text
ClinicFlow-AI/
│
├── README.md
├── features.md
├── .gitignore
│
├── workflow/
│   ├── clinicflow-workflow.json
│   ├── clinicflow-safe-booking.json
│   ├── clinicflow-safe-cancel.json
│   └── clinicflow-safe-reschedule.json
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── safe-booking-workflow.png
│   ├── booking-demo.png
│   ├── cancellation-demo.png
│   └── reminder-demo.png
│
└── system-architecture.png
```

Only include workflow exports and screenshots after they have actually been created and reviewed.

## ⚙️ Setup

1. Export the main n8n workflow as JSON.
2. Export the `ClinicFlow - Safe Booking`, `ClinicFlow - Safe Cancel`, and `ClinicFlow - Safe Reschedule` sub-workflows separately.
3. Import the workflows into your n8n instance.
4. Configure your Telegram Bot credentials.
5. Connect Google Sheets and configure the doctor's schedule.
6. Connect Google Calendar.
7. Configure Supabase credentials.
8. Create the `booking_locks` table (see the schema above), using `timestamptz` for `slot_start` and `slot_end`, and add the overlap exclusion constraint.
9. Configure the AI model and memory connection.
10. Set your own administrator Telegram Chat ID in the `Verify Admin ID` node (and in the AI Agent system prompt).
11. Review node expressions, workflow connections, and timezone settings.
12. Test successful bookings, overlapping and simultaneous booking attempts, cancellations, rescheduling, administrator commands, and reminders using test data.

## 🔐 Security & Privacy

- Never commit API tokens, bot tokens, OAuth credentials, private keys, or `.env` files.
- Never publish real patient information or private appointment details.
- Remove credential data, calendar IDs, administrator Chat IDs, and other private account-specific identifiers from exported workflow JSON.
- Configure credentials inside your own n8n instance.
- Ownership is verified at the workflow level (Telegram Chat ID stored in the calendar event) before cancellation or rescheduling.
- Overlap protection is enforced by a database constraint rather than relying only on AI instructions.

## 🔄 Future Improvements

- Safely recover stale `PROCESSING` locks (for example, a scheduled cleanup job).
- Validate booking inputs (dates, duration, working hours) inside the Safe Booking sub-workflow, not only in the AI Agent.
- Store the Google Calendar event ID in the lock record.
- Improve booking failure recovery, error handling, and monitoring.
- Add more comprehensive automated concurrency tests.

## 👩‍💻 Author

Aya Sabry

AI / Machine Learning & Automation Enthusiast

---

This repository is a portfolio project. Anyone deploying the system is responsible for configuring credentials, validating authorization, and testing all workflows in their own environment.
