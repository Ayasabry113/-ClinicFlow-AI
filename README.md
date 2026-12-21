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
4. Supabase creates a unique booking lock for the requested slot.
5. Google Calendar creates the appointment event.
6. Supabase updates the lock status to `BOOKED`.
7. The result is returned to the main workflow.

### 3. Concurrent Booking Protection
The system uses **Supabase database constraints** to prevent two patients from successfully claiming the same appointment slot simultaneously.

- Each appointment slot has a unique `slot_start`.
- A unique database constraint prevents duplicate locks.
- Only the request that successfully creates the lock proceeds to Google Calendar event creation.
- A failed booking attempt is not reported as a successful appointment.

This protects against simultaneous booking attempts that may pass the initial calendar availability check.

### 4. Appointment Management
- Check existing appointments.
- Cancel only appointments owned by the requesting patient.
- Reschedule appointments after ownership verification.
- Use Telegram Chat ID as the primary patient ownership identifier.

### 5. Administrator Workflow
- Separate administrator command handling.
- Administrator identity verification.
- View upcoming appointments.
- Cancel appointments.
- Notify the affected patient after successful administrator cancellation.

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
| Supabase | Booking locks and concurrent booking protection |

## 🏗️ System Architecture

The system consists of a main workflow and a dedicated secure-booking sub-workflow.

**Main Workflow:**
1. Telegram Trigger receives patient messages.
2. n8n routes messages to the AI Agent.
3. The AI Agent retrieves schedule information from Google Sheets.
4. Existing appointments are checked using Google Calendar.
5. After explicit patient confirmation, the AI Agent invokes the secure booking sub-workflow.

**Secure Booking Sub-workflow:**
1. Receive the confirmed appointment details.
2. Create a unique booking lock in Supabase.
3. Create the appointment event in Google Calendar.
4. Update the Supabase lock status to `BOOKED`.
5. Return the booking result to the main workflow.

**Other workflow branches** handle patient appointment management, administrator operations, and scheduled reminders.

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
│   └── clinicflow-safe-booking.json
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
2. Export the `ClinicFlow - Safe Booking` sub-workflow separately.
3. Import the workflows into your n8n instance.
4. Configure your Telegram Bot credentials.
5. Connect Google Sheets and configure the doctor's schedule.
6. Connect Google Calendar.
7. Configure Supabase credentials.
8. Create the `booking_locks` table and its unique constraint on `slot_start`.
9. Configure the AI model and memory connection.
10. Configure administrator authorization in the Admin Workflow.
11. Review node expressions, workflow connections, and timezone settings.
12. Test successful bookings, simultaneous booking attempts, cancellations, rescheduling, and reminders using test data.

## 🔐 Security & Privacy

- Never commit API tokens, bot tokens, OAuth credentials, private keys, or `.env` files.
- Never publish real patient information or private appointment details.
- Remove credential data and private account-specific identifiers from exported workflow JSON.
- Configure credentials inside your own n8n instance.
- Verify appointment ownership at the workflow level before cancellation or rescheduling.
- Use database constraints for concurrent booking protection rather than relying only on AI instructions.

## 🔄 Future Improvements

- Release or update booking locks after successful cancellation and rescheduling.
- Safely recover stale `PROCESSING` locks.
- Improve booking failure recovery and monitoring.
- Add more comprehensive automated concurrency tests.

## 👩‍💻 Author

Aya Sabry

AI / Machine Learning & Automation Enthusiast

---

This repository is a portfolio project. Anyone deploying the system is responsible for configuring credentials, validating authorization, and testing all workflows in their own environment.
