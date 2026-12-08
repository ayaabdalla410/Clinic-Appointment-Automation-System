# Al Shifa Clinic: Booking & Patient Follow-up Assistant

An AI-powered booking assistant built with **n8n**. Patients chat to book, reschedule or cancel appointments. The system then reminds them, follows up, and collects feedback, with safety rules enforced in code and not only in prompts.

Capstone project of the **DEPI AI & Automation (n8n)** track.

## Demo video

[Watch the 3-minute demo](https://drive.google.com/file/d/1d8evJNzr6gUpta8OBJjTXZM7VIZpKzWj/view?usp=drivesdk)

## The problem

Clinics in Egypt manage bookings by phone and WhatsApp, and no-shows are common. A booking assistant with reminders and confirmations reduces missed appointments and frees staff from repetitive calls.

## Features

- **Chat booking** in Arabic or English: book, reschedule, cancel, and ask about prices, location and hours.
- **No double booking:** availability is checked against Google Calendar before every booking.
- **Rules enforced in code:** a validation tool rejects Fridays, past dates, out-of-hours slots and invalid times.
- **Confirmation emails** from a fixed template. The weekday is computed from the date in code, never written by the AI.
- **Reminders** 24 hours and 2 hours before the visit, with a one-click confirmation link.
- **Follow-up** for patients who have not confirmed (confirmed patients are skipped).
- **Post-visit feedback** request and a **weekly summary** email for the clinic manager.
- **Emergency detection** (Arabic and English keywords): alerts clinic staff and shows the 123 emergency number.
- **Error alerts:** a separate workflow emails the team if any step fails.

## Architecture

```mermaid
flowchart LR
  P[Patient] --> C[Web chat]
  C --> E{Emergency keywords?}
  E -- yes --> A[Alert staff and show 123]
  E -- no --> G[AI Agent - Gemini]
  G --> V[validate_slot code tool]
  G --> K[Google Calendar]
  G --> S[Google Sheets]
  G --> M[Gmail]
  S --> R[Schedulers: reminders, follow-up, feedback, weekly summary]
  R --> M
  M --> L[Confirm link]
  L --> W[clinic confirm webhook]
  W --> S
```

## Workflows

| Workflow | Purpose |
|---|---|
| `clinic booking` | Chat agent (booking, rescheduling, cancellation), reminders, follow-up, post-visit feedback, weekly summary |
| `clinic confirm` | Webhook behind the confirmation link. Marks the booking as confirmed in the sheet |
| `clinic error alert` | Error workflow. Emails the team when another workflow fails |

## Agent tools

| Tool | Type | Use |
|---|---|---|
| `validate_slot` | Code | Rejects invalid slots and returns the real weekday |
| Get availability / Get many events | Google Calendar | Check free slots and find a patient's appointment |
| Create / Update / Delete event | Google Calendar | Manage appointments |
| Append row / Mark booking cancelled | Google Sheets | Store and update bookings |
| Send message / cancellation / reschedule email | Gmail | Patient emails from fixed templates |

## Data model

Google Sheet `Sheet1` (bookings):

`Name | Phone | Email | Appointment start | Status | Event ID | Reminder 24hr sent | Reminder 2h sent | Followup sent | Feedback sent | Confirmed`

Optional `Waitlist` tab: `Name | Phone | Email | Wanted start | Status`

## Safety and privacy

- The assistant never gives medical advice or interprets symptoms. It hands over to clinic staff.
- Urgent messages ("chest pain", "bleeding", ...) show the emergency number and alert staff.
- A booking is cancelled only after the patient's name and phone match the booking.
- Patient data is limited to what booking needs (name, phone, email, appointment). The sheet is restricted to clinic staff.
- No credentials are stored in this repository.

## Setup

1. Install and run [n8n] (self-hosted).
2. Create the Google Sheet with the columns above and share it only with clinic staff.
3. In n8n, import the files from `workflows/` (Workflow menu, **Import from file**).
4. Create credentials for Google Gemini, Google Calendar, Google Sheets and Gmail, then select them on each node.
5. Select your Sheet and Calendar on the Google nodes.
6. In `clinic booking` settings, set **Error Workflow** to `clinic error alert`.
7. Publish `clinic confirm` and `clinic booking`.
8. For the confirmation link in reminder emails, use your n8n public webhook URL (for example behind a tunnel or a server).

## Testing

| Scenario | Result |
|---|---|
| Normal booking (Calendar event, sheet row, confirmation email) | Pass |
| Same slot booked twice | Rejected, alternatives suggested |
| Friday, past date, outside working hours | Rejected |
| Emergency keywords | Staff alert sent, 123 message shown |
| Reminder email with confirmation link | Pass |
| Confirmation link updates the sheet | Pass |
| Follow-up skips confirmed patients | Pass |
| Cancellation updates Calendar and sheet | Pass |
| Rescheduling updates Calendar and sheet | To re-run before submission |
| Post-visit feedback email | To re-run before submission |
| Weekly summary email | To re-run before submission |

## Limitations and next steps

- Public webhooks (the confirmation link) need a reachable URL. Free tunnels have request limits, so use a server for real deployments.
- The FAQ lives inside the system prompt. A vector store would suit a larger knowledge base.
- Waiting list (stretch goal): offer a freed slot to the first patient on the list.
- Add WhatsApp as an extra channel.

## Repository structure

```
.
├── README.md
└── workflows/          exported n8n workflows (.json)
```
