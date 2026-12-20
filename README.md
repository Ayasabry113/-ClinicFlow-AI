# ClinicFlow AI 🏥

**AI-Powered Clinic Appointment Booking & Management System**

ClinicFlow AI is an automated clinic appointment management system built with **n8n**. Patients interact with an AI-powered Telegram bot to request appointments, check availability, cancel or reschedule their own bookings, and receive reminders. An authorized administrator can view and manage clinic appointments.

## Project Overview

The workflow connects Telegram, an AI Agent, Google Sheets, and Google Calendar to automate the clinic's appointment process.

- **Telegram** is the patient and administrator communication channel.
- **n8n** routes messages and coordinates the automation.
- **AI Agent** interprets natural-language patient requests.
- **Google Sheets** stores the doctor's working schedule.
- **Google Calendar** stores booked appointments and is used to check availability.

## Features

### Patient features
- Request an appointment using natural language.
- Check appointment availability against the doctor's schedule and existing bookings.
- Cancel only appointments associated with the patient's Telegram Chat ID.
- Request to reschedule an existing appointment, subject to ownership verification and the workflow's confirmation process.
- Receive booking responses and appointment reminders through Telegram.

### Administrator features
- Verify administrator identity before processing admin commands.
- View upcoming appointments.
- Cancel appointments.
- Automatically notify the affected patient after an administrator cancellation.

### Automation
- Send an appointment reminder approximately 24 hours before the appointment.
- Record sent reminders in a Google Sheets reminder log to help prevent duplicate reminders.
- Use Google Calendar as the booking calendar and Google Sheets as the schedule source.

## Doctor Schedule Configuration

The current example configuration is:

| Setting | Value |
|---|---|
| Working days | Saturday–Thursday |
| Working hours | 10:00 AM–8:00 PM |
| Appointment duration | 60 minutes |
| Time zone | Africa/Cairo |
| Day off | Friday |

Update these values in your own Google Sheet if you use a different clinic schedule.

## Architecture

1. A patient sends a message to the Telegram bot.
2. Telegram Trigger passes the message and the sender's Telegram Chat ID to n8n.
3. n8n routes patient messages to the AI Agent and administrator commands through an authorization check.
4. The AI Agent uses the schedule in Google Sheets and booked events in Google Calendar to handle appointment requests.
5. Before a patient cancellation or rescheduling is performed, the workflow must verify that the Telegram Chat ID belongs to the appointment.
6. Telegram sends the appropriate response or notification.
7. A scheduled branch checks upcoming appointments, consults the reminder log, and sends eligible reminders.

## Repository Structure

```text
ClinicFlow-AI/
├── README.md
├── .gitignore
├── workflow/
│   └── clinicflow-workflow.json
├── screenshots/
│   ├── workflow-overview.png
│   ├── booking-demo.png
│   ├── cancellation-demo.png
│   └── reminder-demo.png
└
├── system-architecture.png

```

The folders and screenshot names above are suggested. Include only files that you have actually created.

## Setup

1. Export the n8n workflow as a JSON file and place it in the `workflow/` folder.
2. Import the workflow into your n8n instance.
3. Configure your own Telegram Bot credentials.
4. Connect your Google Sheets and Google Calendar credentials.
5. Select the correct schedule spreadsheet and appointment calendar.
6. Configure the AI model and memory connection.
7. Set the authorized administrator's Telegram Chat ID in the authorization condition.
8. Review all node expressions and timezone settings.
9. Test booking, availability checking, patient ownership checks, administrator cancellation, patient notifications, and reminders using test data.

## Security & Privacy

- **Never commit API tokens, bot tokens, OAuth credentials, private keys, or `.env` files.**
- Do not publish real patient names, phone numbers, email addresses, Telegram Chat IDs, calendar event IDs, or private appointment details.
- Review the exported workflow JSON before publishing. Remove credential data and replace private IDs or account-specific values with placeholders.
- Configure credentials inside your own n8n instance.
- Patient cancellation and rescheduling must be protected by workflow-level ownership checks. A system prompt alone is not an authorization mechanism.

## Screenshots

Add screenshots of your actual n8n workflow and Telegram bot interactions to the `screenshots/` folder. Use dummy patient data and hide sensitive information.

## Author

**Aya Sabry**

AI / Machine Learning & Automation Enthusiast

---

*This repository is a portfolio project. The person deploying it is responsible for configuring credentials, validating authorization paths, and testing the workflow in their own environment.*
