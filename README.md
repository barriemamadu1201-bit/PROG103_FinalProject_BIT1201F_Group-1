## PROG103_FinalProject_BIT1201F_Group-1
# CLINIC QUEUE MANAGEMENT SYSTEM 
# OVERVIEW
This is a desktop application built with Python and Tkinter (no database, no web server, no OOP classes — purely procedural). It manages patient queuing at a medical clinic, from arrival to discharge.
# ARCHITECTURE
All data lives in in-memory Python lists and dicts — nothing is saved to disk between sessions. When the app closes, all patient data is gone. The five core data stores are:
•	patients — list of all patient records for the day
•	doctors — the 5 doctors and their statuses
•	USERS — login accounts
•	audit_logs — every action ever taken
•	dept_counters — queue number counters per department

# USER ROLES & LOGIN
There are 3 roles, each with different access:
**•Administrator** — full access to everything including Settings, Audit Log, and User Management
**•	Receptionist** — can register patients and view reports
**•	Doctor** — read-only access to queue, search, and monitor
The login screen supports a "Remember Me" toggle and a password show/hide button. After login, a splash screen plays and the main layout builds.

# SYSTEM SCREENS 
**1. Dashboard** — summary stat cards (total patients, waiting, serving, completed, emergencies, avg wait time, available doctors, max capacity), a visual queue progress bar, a recent patients table, and a doctor availability grid.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223659" src="https://github.com/user-attachments/assets/8195530e-b9fc-44b7-afcc-5b217fc759eb" />

**2. Register Patient** — form to admit a new patient. Collects name, age, gender, phone, address, department, priority (Normal / Elderly / Emergency), and notes. On submit it assigns a queue number (e.g. G001 for General, P001 for Pediatrics), auto-assigns the best available doctor, makes a voice announcement via text-to-speech, and offers to print a PDF ticket.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223728" src="https://github.com/user-attachments/assets/33766c94-5fda-4d70-a249-9c467bb22115" />

**3. Queue Manager** — the main operational screen. Shows today's queue sorted by priority (Emergency first, then Elderly, then Normal). Staff can:
<img width="1366" height="720" alt="Screenshot 2026-12-05 223752" src="https://github.com/user-attachments/assets/47dfe421-33c9-4b76-be5d-ae1fc993f9b4" />

*Call Next* — calls the top waiting patient by voice
*Mark Serving* — moves patient to "Serving", marks doctor as Busy
*Mark Completed* — ends the visit, frees up the doctor
*Cancel* — removes patient from active queue
*Filter* by status or department, sort by any column, export a ticket

**4. Search** — search patients by name, queue number, phone, or department. Shows full patient details on selection.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223816" src="https://github.com/user-attachments/assets/e1d4ff3f-d35f-4892-8520-fbbd608f7eff" />

**5. Live Monitor** — a big-screen display (can go fullscreen) showing the currently-called queue number, next patient up, total waiting count, and a live clock. Refreshes every 2 seconds automatically. Designed to be displayed on a waiting room TV.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223835" src="https://github.com/user-attachments/assets/1a518eda-2072-4455-8bab-b8c4cbe45150" />

**6. Doctors** — shows each doctor's status (Available / Busy / Offline), patients served count, and active patients. Staff can manually change a doctor's status via dropdown. Below is a per-doctor patient list.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223900" src="https://github.com/user-attachments/assets/c87a389c-a4e9-4e39-80e4-0057a646ea7d" />

**7. Reports** — two tabs: Daily Report (summary stats + department breakdown, exportable as CSV, PDF, or TXT) and Doctor Report (patients served per doctor).
<img width="1366" height="720" alt="Screenshot 2026-12-05 223922" src="https://github.com/user-attachments/assets/7d24869a-20ff-44df-8abe-02150a118a76" />

**8. Audit Log (Admin only)** — every action logged with timestamp, user, role, action type, and detail. Exportable as CSV.
<img width="1366" height="720" alt="Screenshot 2026-12-05 223957" src="https://github.com/user-attachments/assets/4ef68407-1845-447d-a0a8-ad136ed134fe" />

**9. Settings (Admin only)** — edit clinic name, max daily patients, open/close times, font size, high contrast mode, queue number prefixes per department, and voice engine settings (enable/disable, volume, speed). Also has a full User Management section to add/delete users and force-logout sessions.
<img width="1366" height="720" alt="Screenshot 2026-12-05 224029" src="https://github.com/user-attachments/assets/74dbbb03-517c-4914-aa70-a990e3001fe4" />

# KEY FEATURES
Text-to-speech announcements when patients are called (uses pyttsx3, optional)
PDF ticket export for each patient (uses reportlab, optional) — includes queue number, name, department, doctor, and time
Priority queue sorting — Emergency patients always jump to the front, then Elderly, then Normal by arrival time
Dark/Light theme toggle that rebuilds the entire UI on the fly
Keyboard shortcuts — Ctrl+D (dashboard), Ctrl+R (register), Ctrl+Q (queue), Ctrl+S (search), Ctrl+T (toggle theme), F11 (fullscreen)
Demo data seeded on startup — 7 sample patients across different departments and statuses so the app looks populated immediately
