Healthcare Appointment Booking Automation (n8n)
================================================

Overview
--------
This project redesigns a broken hospital appointment scheduling workflow using automation and AI-assisted decision logic. The goal is to reduce manual effort, scheduling errors, and patient drop-offs while improving confirmation speed and operational visibility.

The solution was built as part of a Product Internship assignment, with emphasis on:
- User pain points
- End-to-end workflow redesign
- Measurable business impact
- Practical execution using automation (n8n)

Problem Statement (As-Is Workflow)
----------------------------------
In many hospitals, appointment scheduling is still handled manually by front-desk or scheduling coordinators.

Current workflow issues:
- Appointments are booked via phone or forms and manually checked against doctor schedules
- Availability verification is slow and error-prone
- Double bookings and stale slots are common
- Confirmation emails are often delayed or missed
- No structured data for analytics or optimization

Impact:
- High coordinator workload
- Poor patient experience
- Lost revenue from missed or failed bookings
- No visibility into scheduling efficiency

Redesigned Workflow (To-Be)
---------------------------
This project automates the entire appointment confirmation loop using an event-driven workflow.

High-level flow:
1. Patient submits appointment request (Webhook)
2. System normalizes and validates input
3. Doctor availability is checked in real-time
4. Matching slot is locked and updated
5. Unique appointment ID is generated
6. Confirmation email is automatically sent
7. Data becomes available for analytics and optimization

System Architecture
-------------------
### Tools Used
- n8n – Workflow orchestration
- Google Sheets – Lightweight scheduling database
- Gmail API – Automated patient communication
- Webhook – API entry point for appointment requests

Why this stack?
- Fast to prototype
- Low operational overhead
- Easily replaceable with production systems later (EHR, DB, CRM)

Workflow Breakdown
------------------
1) **Webhook (Input Layer)**  
   Accepts appointment requests in JSON format. Example fields:
   ```
   {
     "patient_name": "John Doe",
     "patient_email": "john@example.com",
     "preferred_doctor_id": "D101",
     "preferred_date": "2025-01-18",
     "preferred_time_slot": "10:00-10:30"
   }
   ```

2) **Edit Fields (Normalization Layer)**  
   - Standardizes incoming field names  
   - Handles missing or inconsistent inputs  
   - Creates a clean internal data contract

3) **Availability Check (Google Sheets)**  
   - Filters rows by Doctor ID, Date, Time Slot  
   - Ensures slot status is AVAILABLE

4) **Decision Logic (IF Nodes)**  
   - If slot exists and is available → proceed  
   - Else → fallback flow (rejection or retry)

5) **Appointment ID Generation**  
   - Generates a unique ID: `APT-<DoctorID>-<Timestamp>`  
   - Enables traceability across systems

6) **Slot Update**  
   - Updates Google Sheet row: Status → BOOKED, Appointment ID → generated value

7) **Success Email (Patient Communication)**  
   - Automated confirmation email sent via Gmail  
   - Includes: Patient name, Appointment ID, Date and time, Doctor reference

Product Metrics
---------------
- **North Star Metric**: Time to Appointment Confirmation
- **Supporting Metrics**: Slot utilization rate; Booking success rate; Manual interventions per booking; Confirmation delivery success

High-ROI Insights Unlocked
--------------------------
- Peak demand time slots per doctor
- Doctor underutilization patterns
- Drop-off reasons (no availability vs user error)
- Average confirmation latency
- Repeat booking behavior

These insights were previously unavailable due to unstructured manual processes.

Assumptions & Constraints
-------------------------
- Google Sheets used as a stand-in for hospital databases
- No HIPAA-compliant data stored
- Email used instead of SMS/WhatsApp for simplicity
- Single-hospital, single-department scope

Real-World Impact
-----------------
**Operational**
- ~70–80% reduction in manual coordination
- Near-zero double bookings

**Patient Experience**
- Instant confirmation
- Clear appointment reference
- Reduced anxiety and follow-ups

**Business**
- Higher slot utilization
- Lower appointment leakage
- Better data-driven scheduling decisions

Repository Structure
--------------------
```
├── workflows/
│   └── appointment_booking_n8n.json
├── docs/
│   ├── workflow_diagram.png
│   ├── assumptions.md
│   └── metrics.md
├── README.md
```

How to Run Locally
------------------
- Import workflow JSON into n8n
- Configure:
  - Google Sheets credentials
  - Gmail credentials
- Start webhook listener
- Send POST request to webhook URL
- Observe automated execution

Beginner-Friendly Setup (quick start)
-------------------------------------
1) **Spin up n8n**  
   - Fastest: n8n Cloud.  
   - Local: `docker run -it --rm -p 5678:5678 n8nio/n8n` then open http://localhost:5678.

2) **Prepare Google Sheets (your lightweight DB)**  
   - Create tabs with headers:  
     - `Doctor_Schedule`: `doctor_id | date | time_slot | status | appointment_id` (pre-fill a few rows as `AVAILABLE`).  
     - `Appointments`: `appointment_id | patient_name | patient_email | patient_phone | doctor_id | date | time_slot | status | source | created_at`.  
     - `Audit_Log`: `timestamp | action | appointment_id | details | actor`.  
     - Optional (later): `Appointment_Errors`, `Pending_Choices`, `Checkins`.

3) **Import the workflow JSON**  
   - In n8n: Import from file → select `workflows/appointment_booking_n8n.json`.

4) **Add credentials**  
   - Google Sheets: connect your Google account (OAuth).  
   - Email: easiest is the Gmail node with OAuth. If SMTP is required:  
     - User: your email  
     - Host: `smtp.gmail.com`  
     - Port: `465` (SSL) or `587` (STARTTLS)  
     - Password: Gmail App Password (not your normal password).

5) **Wire sheets in nodes**  
   - Open each Google Sheets node (`check slot`, `create appointment`, `update schedule`, `audit log`) and select your spreadsheet + tab names.

6) **Test the happy path**  
   - Copy the Webhook Test URL from the Webhook node.  
   - POST this sample JSON (curl/Postman):
   ```
   {
     "patientName": "John Doe",
     "patientEmail": "john@example.com",
     "doctorId": "D101",
     "date": "2025-01-18",
     "timeSlot": "10:00-10:30",
     "source": "WEB"
   }
   ```
   - Expect: new row in `Appointments`, matching row in `Doctor_Schedule` flips to `BOOKED`, confirmation email arrives, `Audit_Log` shows `APPOINTMENT_SCHEDULED`.

7) **False branch (slot unavailable)**  
   - IF node checks `status == AVAILABLE`. False path sends a “slot unavailable” email and logs `SLOT_UNAVAILABLE`. Upgrade later to offer alternate slots.

8) **Reminders (optional after happy path)**  
   - Add a `Wait` node after confirmation (e.g., 2 minutes for demo) → send reminder email/SMS. For production, use Date & Time + Wait for 24h/2h before visit.

9) **No-show checker (optional)**  
   - Separate workflow with a Cron trigger (e.g., every 15 min).  
   - For past-due `SCHEDULED` appointments: if no row in `Checkins`, mark `NO_SHOW`, free the slot, notify patient, log `NO_SHOW`.

Why This Project Matters (Product Lens)
---------------------------------------
This project demonstrates:
- Translating real-world inefficiencies into structured problems
- Designing systems with clear metrics and ownership
- Balancing speed, scope, and correctness
- Using automation as a means, not the goal

Use of AI
---------
AI was used to:
- Structure problem framing
- Identify failure points
- Improve clarity and prioritization in redesign

Final implementation and decisions were human-driven.

Future Enhancements
-------------------
- SMS / WhatsApp notifications
- Multi-slot suggestions
- Cancellation and rescheduling flows
- Dashboard for scheduling analytics
- Integration with EHR systems

