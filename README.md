
---

### 🟦 Project 5 – Healthcare Appointment Analytics

**Repo:** `healthcare-appointment-analytics-pbi`

```markdown
# Healthcare Appointment Analytics – Power BI

## 📌 Overview
Dashboard to analyze patient appointments, cancellations, and no-show patterns.

## 🎯 Objectives
- Track total appointments and no-show rate
- Identify patterns by day, time, and doctor
- Improve scheduling and resource planning

## 🧰 Tech Stack
- Power BI
- Power Query
- DAX

## 🧮 Key DAX

```DAX
Total Appointments = COUNT(Appointments[AppointmentID])

NoShow Count =
CALCULATE(
    COUNT(Appointments[AppointmentID]),
    Appointments[Status] = "No-Show"
)

NoShow Rate =
DIVIDE([NoShow Count], [Total Appointments])
