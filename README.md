# Meeting-Room-Booking-System
System Analysis and Feasibility 
Section Group : [مجموعه الخميس]
Team Members :
1. Mohamed Reda Ghareeb Madyn
2. Youssef Hamdy Ahmed Ammar
3. Mohamed Saleh Ahmed Mileak
4. Omer Emad Abdelhameed Hassab
5. Youssef Mahmoud Eshak Elhalawany

## Task 2: Methodology and Project Planning

### 1. Methodology
- **Chosen Methodology:** Agile (Scrum).
- **Justification:** Allows flexible, iterative delivery and fast adaptation to system requirements for the Meeting Room Booking System.

### 2. Case Study
- **Current System:** Manual booking sheets and phone calls cause scheduling conflicts, human errors, and lack of real-time availability.
- **Proposed System:** A web-based Meeting Room Booking System providing real-time room tracking, instant confirmations, and conflict prevention.

### 3. Task Identification
| Task ID | Task Name | Key Deliverables | Predecessor |
|---|---|---|---|
| **T1** | System Request & Feasibility Study | System Request, Technical / Economic / Organizational Feasibility Study | — |
| **T2** | Methodology & Project Planning | Methodology, Time Estimation, Task Identification, Case Study, PERT & Gantt Charts | T1 |
| **T3** | Requirements Gathering & System Report | 10 Open-ended + 10 Closed-ended Q&A, 10 Interview Questions, 10 Web Form Questions, Report | T2 |
| **T4** | Data Flow Diagram (DFD) | Context Diagram (Level 0) and Level 1 DFD | T3 |
| **T5** | Data Dictionary, Process Specification & Process Logic | Data Dictionary, Process Specification, Structured English, Decision Table, Decision Tree | T4 |
| **T6** | UML Modelling | Use Case, Class, Sequence, and Activity Diagrams | T5 |
| **T7** | ERD & Normalization | Entity-Relationship Diagram (ERD) and Normalization (1NF, 2NF, 3NF) | T6 |

### 4. Time Estimation
| Task ID | Task Name | Duration | Timeline |
|---|---|---|---|
| **T1** | System Request & Feasibility Study | 1 Week | Week 1 |
| **T2** | Methodology & Project Planning | 1 Week | Week 2 |
| **T3** | Requirements Gathering & System Report | 2 Weeks | Weeks 3–4 |
| **T4** | Data Flow Diagram (DFD) | 1 Week | Week 5 |
| **T5** | Data Dictionary, Process Spec & Process Logic | 1 Week | Week 6 |
| **T6** | UML Modelling | 2 Weeks | Weeks 7–8 |
| **T7** | ERD & Normalization | 1 Week | Week 9 |
| **Total** | **Full Project Plan** | **9 Weeks** | **Weeks 1–9** |

### 5. PERT Chart
- **Critical Path:** `T1 → T2 → T3 → T4 → T5 → T6 → T7` (Total Duration: **9 Weeks**, all tasks have `Slack = 0`)

![PERT Network Diagram (Activity on Node)](diagrams/pert_chart.png)

*(Vector source: [diagrams/pert_chart.svg](diagrams/pert_chart.svg))*

### 6. Gantt Chart
![Gantt Chart — 9-Week Project Schedule](diagrams/gantt_chart.png)

*(Vector source: [diagrams/gantt_chart.svg](diagrams/gantt_chart.svg))*

## Task 3: Requirements Gathering & System Report

### 1. Open-ended Questions
1. Q: What are the main challenges in room booking?
   - A: Real-time availability issues and booking overlaps.
2. Q: How do you handle schedule conflicts?
   - A: Through phone calls and manual negotiations.
3. Q: What features do you need?
   - A: Instant notifications and calendar sync.
4. Q: How does the lack of a system affect workflow?
   - A: Causes confusion and miscommunication.
5. Q: What details are needed before confirming?
   - A: Room capacity and equipment list.
6. Q: How are cancellations managed?
   - A: Verbally, leaving rooms vacant unknowingly.
7. Q: How can automation improve the process?
   - A: Save time and eliminate human error.
8. Q: What security measures are needed?
   - A: Restricting executive rooms to authorized staff.
9. Q: How do you track historical data?
   - A: Using manual ledgers.
10. Q: Suggestions for system adoption?
    - A: Short training and a simple dashboard.

### 2. Closed-ended Questions
1. Q: Do you frequently use meeting rooms?
   - A: Yes.
2. Q: Have you experienced booking overlaps?
   - A: Yes.
3. Q: Is manual booking time-consuming?
   - A: Yes.
4. Q: Prefer web or mobile booking?
   - A: Web-based.
5. Q: Need real-time availability alerts?
   - A: Yes.
6. Q: Need automated email reminders?
   - A: Yes.
7. Q: Need equipment details before booking?
   - A: Yes.
8. Q: Had meetings disrupted due to unreadiness?
   - A: Yes.
9. Q: Would cancellation penalties help?
   - A: Yes.
10. Q: Satisfied with current paper/phone method?
    - A: No.

### 3. Interview Questions
1. Walk me through your steps when booking a room.
2. What is your biggest frustration with manual booking?
3. How long does a room approval take?
4. Who resolves scheduling conflicts in your department?
5. What equipment do you frequently require?
6. How do you find a free room spontaneously?
7. What security concerns do you have?
8. Rate the clarity of current tracking methods.
9. What improvements would build your trust in a digital system?
10. Any final recommendations on room management?

### 4. Web Form Questions
1. Full Name and Department (Text Field)
2. Monthly booking frequency (Dropdown: 1-3 / 4-7 / 8+)
3. Rate current method ease of use (Scale 1-5)
4. Faced overlaps in past 3 months? (Yes/No)
5. Most important features (Checkboxes)
6. Preferred notification method (Email/SMS/Alert)
7. Require specialized equipment? (Yes/No)
8. Satisfied with room readiness? (Scale 1-5)
9. Prefer automated cancellation policy? (Yes/No)
10. Additional feature suggestions (Text Area)

### 5. System Analysis Report
- **Interview Opinion:** Strong dissatisfaction with manual/phone booking errors and overlaps.
- **Interview Feelings:** High frustration with wasted time, paired with strong enthusiasm for automation.
- **Current State:** Relies on paper logs and verbal comms, causing double-booking and poor visibility.
- **System Goals:** Automate reservations, provide real-time tracking, prevent overlaps, and generate accurate usage reports.

## Task 4: Data Flow Diagram (DFD)

### 1. Context Diagram (Level 0 DFD)
![Context Diagram — Level 0 DFD](diagrams/dfd_level0.png)

*(Vector source: [diagrams/dfd_level0.svg](diagrams/dfd_level0.svg))*

### 2. Level 1 DFD
![Level 1 Data Flow Diagram](diagrams/dfd_level1.png)

*(Vector source: [diagrams/dfd_level1.svg](diagrams/dfd_level1.svg))*

### 3. External Entities
| Entity | Role |
|---|---|
| **Employee / User** | Searches available rooms, creates/modifies/cancels bookings, and receives notifications. |
| **Admin / Operations** | Manages rooms, equipment, usage policies, user roles (RBAC), and views usage/audit reports. |
| **Notification Service** | External Email / SMS / Alert gateway that dispatches notifications and returns delivery status. |

### 4. Processes (Level 1 Decomposition)
| ID | Process Name | Description |
|---|---|---|
| **1.0** | Authenticate & Authorize | Validates user login credentials and manages RBAC roles and permissions. |
| **2.0** | Search & View Rooms | Displays room specifications, equipment, and real-time availability. |
| **3.0** | Manage Booking & Prevent Conflict | Processes reserve, modify, and cancel requests while enforcing capacity, policy, and overlap checks. |
| **4.0** | Send Automated Notifications | Generates confirmations, modifications, cancellations, and reminders via external gateway and in-app alerts. |
| **5.0** | Manage Rooms & Usage Policies | Allows admins to add/update room records, equipment lists, and usage/access policies. |
| **6.0** | Generate Usage & Audit Reports | Aggregates booking history and room records into utilization and audit reports. |

### 5. Data Stores
| ID | Data Store | Stored Data |
|---|---|---|
| **D1** | Users & Roles | User accounts, contact info, departments, RBAC roles, and permissions. |
| **D2** | Rooms & Equipment | Room ID, name, capacity, equipment specs, access level, and usage policies. |
| **D3** | Bookings | Booking ID, user ID, room ID, date, start/end time, attendees, status, and history. |
| **D4** | Notifications Log | Notification ID, booking ID, recipient, channel, message type, timestamp, and delivery status. |

### 6. Level 0 ↔ Level 1 Balancing Summary
| External Entity | Inbound Flow (Entity → System) | Outbound Flow (System → Entity) | Level 1 Process |
|---|---|---|---|
| **Employee / User** | Login Credentials | Auth Status | 1.0 |
| **Employee / User** | Search / Availability Request | Room List & Availability | 2.0 |
| **Employee / User** | Booking / Modify / Cancel Request | Booking Confirmation / Rejection | 3.0 |
| **Employee / User** | — | In-App Alerts | 4.0 |
| **Admin / Operations** | User Role / Permission Updates | Role Update Confirmation | 1.0 |
| **Admin / Operations** | Room, Equipment & Policy Data | Management Confirmation | 5.0 |
| **Admin / Operations** | Report Request | Usage & Audit Reports | 6.0 |
| **Notification Service** | Delivery Status | Notification Dispatch | 4.0 |
