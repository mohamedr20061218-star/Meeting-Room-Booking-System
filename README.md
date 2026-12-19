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

## Task 5: Data Dictionary, Process Specification & Process Logic

### 1. Data Dictionary

> **Algebraic Notation:** `=` consists of &nbsp;|&nbsp; `+` and &nbsp;|&nbsp; `[ A | B ]` either/or &nbsp;|&nbsp; `{ }` repetition &nbsp;|&nbsp; `( )` optional

#### A. Data Flows
| Data Flow Name | Composition | Source → Destination |
|---|---|---|
| **Login Credentials** | `= Email + Password` | Employee / User → 1.0 |
| **Auth Status** | `= [Authenticated | Invalid_Credentials] + User_ID + Role_Name + (Session_Token)` | 1.0 → Employee / User |
| **Verified User & Role** | `= User_ID + Role_Name + Department_ID + Access_Level` | 1.0 → 2.0, 3.0 |
| **User Role / Permission Updates** | `= User_ID + Role_Name + Access_Level` | Admin / Operations → 1.0 |
| **Search / Availability Request** | `= Booking_Date + Start_Time + End_Time + (Min_Capacity) + ({Equipment_Item})` | Employee / User → 2.0 |
| **Room List & Availability** | `= {Room_ID + Room_Name + Capacity + Equipment_List + Access_Level + Availability_Status}` | 2.0 → Employee / User |
| **Booking / Modify / Cancel Request** | `= Action_Type + (Booking_ID) + User_ID + Room_ID + Booking_Date + Start_Time + End_Time + Attendee_Count + ({Required_Equipment})` | Employee / User → 3.0 |
| **Booking Confirmation / Rejection** | `= [Confirmed | Rejected] + (Booking_ID) + (Rejection_Reason) + ({Suggested_Room_ID})` | 3.0 → Employee / User |
| **Booking Event Details** | `= Event_Type + Booking_ID + User_ID + Room_ID + Booking_Date + Start_Time + End_Time` | 3.0 → 4.0 |
| **Notification Dispatch** | `= Notification_ID + Recipient_Contact + Channel + Subject + Message_Body` | 4.0 → Notification Service |
| **Delivery Status** | `= Notification_ID + [Delivered | Failed] + Delivery_Timestamp` | Notification Service → 4.0 |
| **Room, Equipment & Policy Data** | `= Room_ID + Room_Name + Capacity + Equipment_List + Access_Level + Policy_Notes` | Admin / Operations → 5.0 |
| **Report Request** | `= Report_Type + Date_From + Date_To + (Department_ID | Room_ID)` | Admin / Operations → 6.0 |
| **Usage & Audit Reports** | `= Report_ID + Generated_At + {Room_ID + Total_Bookings + Utilization_Rate + Cancellation_Count}` | 6.0 → Admin / Operations |

#### B. Data Stores
| Store ID | Data Store Name | Primary Structure |
|---|---|---|
| **D1** | Users & Roles | `= {User_ID + Full_Name + Email + Password_Hash + Phone + Department + Role_Name + Access_Level + Is_Active}` |
| **D2** | Rooms & Equipment | `= {Room_ID + Room_Name + Location + Capacity + Equipment_List + Access_Level + Is_Executive + Cancellation_Notice_Hrs}` |
| **D3** | Bookings | `= {Booking_ID + User_ID + Room_ID + Booking_Date + Start_Time + End_Time + Attendee_Count + Required_Equipment + Status + Created_At}` |
| **D4** | Notifications Log | `= {Notification_ID + Booking_ID + User_ID + Channel + Event_Type + Delivery_Status + Sent_At}` |

#### C. Data Elements Dictionary
| Element Name | Data Type | Format / Length | Constraints | Description | Example |
|---|---|---|---|---|---|
| `User_ID` | Integer | 6 digits | PK, Not Null, Unique | Unique staff identifier | `104218` |
| `Full_Name` | String | Max 100 chars | Not Null | Employee's full name | `Omer Emad` |
| `Email` | String | Max 120 chars | Not Null, Unique | Corporate login & email address | `omer@company.com` |
| `Password_Hash` | String | 60–255 chars | Not Null | Encrypted password digest | `$2b$12$...` |
| `Role_Name` | Enum | Max 20 chars | `Employee` \| `Executive` \| `Admin` | RBAC user role | `Employee` |
| `Access_Level` | Integer | 1–3 | `1`=Standard, `2`=Executive, `3`=Admin | Authorization tier for restricted rooms | `2` |
| `Room_ID` | String | 5 chars | PK, Not Null, Unique | Unique meeting room code | `MR-03` |
| `Room_Name` | String | Max 80 chars | Not Null | Descriptive room title | `Boardroom A` |
| `Capacity` | Integer | 1–200 | Not Null, `> 0` | Maximum allowed attendees | `20` |
| `Equipment_List` | String | Text / CSV | Optional | Installed room hardware | `Projector, Mic, TV` |
| `Is_Executive` | Boolean | 1 bit | Default `FALSE` | Restricts room to authorized roles | `TRUE` |
| `Booking_ID` | Integer | 8 digits | PK, Not Null, Unique | Unique reservation identifier | `20260415` |
| `Booking_Date` | Date | `YYYY-MM-DD` | Not Null, `≥ Today` | Scheduled meeting date | `2026-12-20` |
| `Start_Time` | Time | `HH:MM` (24h) | Not Null | Meeting start time | `10:00` |
| `End_Time` | Time | `HH:MM` (24h) | Not Null, `> Start_Time` | Meeting end time | `11:30` |
| `Attendee_Count` | Integer | 1–200 | Not Null, `≤ Capacity` | Expected number of participants | `12` |
| `Status` | Enum | Max 15 chars | `Confirmed` \| `Modified` \| `Cancelled` | Current booking lifecycle state | `Confirmed` |
| `Notification_ID` | Integer | 10 digits | PK, Not Null, Unique | Unique alert log identifier | `90001245` |
| `Channel` | Enum | Max 10 chars | `Email` \| `SMS` \| `Alert` | Delivery channel for notification | `Email` |
| `Delivery_Status` | Enum | Max 12 chars | `Pending` \| `Delivered` \| `Failed` | Gateway delivery confirmation | `Delivered` |

---

### 2. Process Specification

| ID | Process Name | Inputs | Outputs | Data Stores | Summary Specification |
|---|---|---|---|---|---|
| **1.0** | Authenticate & Authorize | Login Credentials; User Role / Permission Updates | Auth Status; Role Update Confirmation; Verified User & Role | D1 (R/W) | Verifies email/password against `D1`, issues session token with RBAC role, and allows admins to update staff roles and room access tiers. |
| **2.0** | Search & View Rooms | Search / Availability Request; Verified User & Role | Room List & Availability | D2 (R), D3 (R) | Queries rooms matching optional capacity/equipment filters, excludes overlapping confirmed bookings in `D3`, and tags restricted executive rooms based on role. |
| **3.0** | Manage Booking & Prevent Conflict | Booking / Modify / Cancel Request; Verified User & Role | Booking Confirmation / Rejection; Booking Event Details | D2 (R), D3 (R/W) | Validates RBAC access, capacity, time-slot overlap, and equipment availability before creating, updating, or cancelling a record in `D3`, then triggers `4.0`. |
| **4.0** | Send Automated Notifications | Booking Event Details; Delivery Status | Notification Dispatch; In-App Alerts | D1 (R), D4 (R/W) | Retrieves recipient contact details from `D1`, sends confirmation/modification/cancellation/reminder via the notification gateway, pushes in-app alerts, and logs status in `D4`. |
| **5.0** | Manage Rooms & Usage Policies | Room, Equipment & Policy Data | Management Confirmation | D2 (W) | Adds, edits, or deactivates meeting rooms, updates equipment inventories, and configures executive restrictions and cancellation notice policies. |
| **6.0** | Generate Usage & Audit Reports | Report Request | Usage & Audit Reports | D2 (R), D3 (R) | Aggregates booking history and room records over the requested date range to compute utilization rates, peak hours, and cancellation counts. |

---

### 3. Process Logic (Process 3.0 — Manage Booking & Prevent Conflict)

#### A. Structured English
```text
BEGIN Process 3.0 (Manage_Booking_Request)
  READ Booking_Request (Action_Type, User_ID, Room_ID, Booking_Date,
                        Start_Time, End_Time, Attendee_Count, Required_Equipment)
  FETCH User_Role and Access_Level FROM D1 (Verified User & Role)
  FETCH Room_Record (Capacity, Equipment_List, Is_Executive) FROM D2

  IF Action_Type = "CANCEL" THEN
      UPDATE Booking Status = "Cancelled" IN D3
      SEND Event ("Cancellation") TO Process 4.0
      RETURN "Booking Cancelled Successfully"
  END IF

  -- Validation Step 1: Authorization (RBAC)
  IF Room_Record.Is_Executive = TRUE AND User_Role NOT IN ("Executive", "Admin") THEN
      RETURN "Rejected: Unauthorized Access to Executive Room"

  -- Validation Step 2: Room Capacity
  ELSE IF Attendee_Count > Room_Record.Capacity THEN
      FIND Alternative_Rooms IN D2 WHERE Capacity >= Attendee_Count AND Slot is FREE
      RETURN "Rejected: Exceeds Room Capacity" + Alternative_Rooms

  -- Validation Step 3: Conflict / Overbooking Check
  ELSE IF EXISTS Booking IN D3 WHERE Room_ID = Request.Room_ID
                                 AND Booking_Date = Request.Booking_Date
                                 AND Status <> "Cancelled"
                                 AND Start_Time < Request.End_Time
                                 AND End_Time > Request.Start_Time THEN
      FIND Alternative_Rooms_Or_Slots IN D2, D3
      RETURN "Rejected: Time Slot Conflict" + Alternative_Rooms_Or_Slots

  -- Validation Step 4: Equipment Availability
  ELSE IF Required_Equipment IS NOT SUBSET OF Room_Record.Equipment_List THEN
      FIND Equipped_Available_Rooms IN D2, D3
      RETURN "Rejected: Required Equipment Unavailable" + Equipped_Available_Rooms

  -- All Checks Passed: Save & Notify
  ELSE
      IF Action_Type = "NEW" THEN
          INSERT Booking (Status = "Confirmed") INTO D3
          SEND Event ("Confirmation") TO Process 4.0
      ELSE IF Action_Type = "MODIFY" THEN
          UPDATE Booking (Status = "Modified") IN D3
          SEND Event ("Modification") TO Process 4.0
      END IF
      RETURN "Confirmed" + Booking_ID
  END IF
END Process 3.0
```

#### B. Decision Table
![Decision Table — Room Booking Validation](diagrams/decision_table.png)

*(Vector source: [diagrams/decision_table.svg](diagrams/decision_table.svg))*

| Conditions / Actions | R1 *(8)* | R2 *(4)* | R3 *(2)* | R4 *(1)* | R5 *(1)* |
|---|:---:|:---:|:---:|:---:|:---:|
| **C1:** User Authorized for Room (RBAC)? | N | Y | Y | Y | Y |
| **C2:** Attendees ≤ Room Capacity? | — | N | Y | Y | Y |
| **C3:** Time Slot Available (No Overlap)? | — | — | N | Y | Y |
| **C4:** Required Equipment Available? | — | — | — | N | Y |
| **A1:** Confirm & Save Booking in `D3` | | | | | **X** |
| **A2:** Reject — Unauthorized Room Access | **X** | | | | |
| **A3:** Reject — Exceeds Room Capacity | | **X** | | | |
| **A4:** Reject — Time Slot Conflict | | | **X** | | |
| **A5:** Reject — Equipment Unavailable | | | | **X** | |
| **A6:** Suggest Alternative / Send Notification | | Alt. | Alt. | Alt. | Notify |

*Completeness check: `8 + 4 + 2 + 1 + 1 = 16` (`2⁴` total combinations covered with zero contradictions).*

#### C. Decision Tree
![Decision Tree — Room Booking Validation](diagrams/decision_tree.png)

*(Vector source: [diagrams/decision_tree.svg](diagrams/decision_tree.svg))*

## Task 6: UML Modelling

### 1. Use Case Diagram
![UML Use Case Diagram — Meeting Room Booking System](diagrams/uml_use_case.png)

*(Vector source: [diagrams/uml_use_case.svg](diagrams/uml_use_case.svg))*

#### Use Case Summary
| ID | Use Case | Primary Actor(s) | Key Relationships |
|---|---|---|---|
| **UC1** | Login / Authenticate | Employee, Executive, Admin | Authenticates user and loads RBAC permissions |
| **UC2** | Search & View Rooms | Employee, Executive | Displays specs, equipment, and real-time availability |
| **UC3** | Book Meeting Room | Employee, Executive | `«include»` UC6, UC8 &nbsp;|&nbsp; `«extend»` UC7 |
| **UC4** | Modify / Cancel Booking | Employee, Executive | `«include»` UC6, UC8 |
| **UC5** | Receive Notifications | Employee, Executive | Receives confirmations, updates, cancellations, and reminders |
| **UC6** | Validate RBAC, Capacity & Conflicts | System (included) | Enforces all 4 validation rules from Task 5 |
| **UC7** | Suggest Alternative Room | System (extension) | Triggered when capacity, overlap, or equipment checks fail |
| **UC8** | Send Automated Notification | System / Notification Service | Dispatches alerts via Email / SMS / In-App gateway |
| **UC9** | Book Executive Room | Executive User | `«include»` UC6 (requires Executive/Admin RBAC role) |
| **UC10** | Manage Rooms & Equipment | Admin / Operations | Add, edit, or deactivate rooms and equipment items |
| **UC11** | Manage Policies & User Roles | Admin / Operations | Configure cancellation rules and RBAC access levels |
| **UC12** | Generate Usage & Audit Reports | Admin / Operations | Produces utilization rates and cancellation history |

#### Actor Classification
| Category | Actor | Responsibility / Interest |
|---|---|---|
| **Primary** | **Employee / User** | Searches available rooms, books/modifies/cancels standard rooms, and receives alerts. |
| **Primary** | **Executive User** | Inherits Employee permissions and additionally reserves restricted executive rooms. |
| **Primary** | **Admin / Operations** | Manages rooms, equipment, usage policies, RBAC user roles, and usage/audit reports. |
| **Supporting** | **Notification Service** | External Email / SMS / In-App alert gateway that dispatches messages and reports delivery status. |
| **Offstage** | **Head of Admin / Ops (Sponsor)** | Has governance interest in 40% coordination time savings, compliance, and room utilization. |

#### User Stories (Agile Backlog Format)
1. **US-01 (Employee):** *As an* Employee, *I want to* search meeting rooms by date, time, capacity, and equipment *so that* I can find a suitable free room immediately.
2. **US-02 (Employee):** *As an* Employee, *I want to* reserve a meeting room and get instant confirmation *so that* my meeting is protected from double-booking.
3. **US-03 (Employee):** *As an* Employee, *I want to* receive alternative room suggestions if my chosen room fails validation *so that* I can quickly reschedule without phone calls.
4. **US-04 (Employee):** *As an* Employee, *I want to* modify or cancel my booking online *so that* freed rooms immediately become available to others.
5. **US-05 (Employee):** *As an* Employee, *I want to* receive automated Email/SMS/In-App confirmations and reminders *so that* I stay informed about my meeting status.
6. **US-06 (Executive User):** *As an* Executive User, *I want to* book restricted executive boardrooms *so that* confidential leadership meetings stay secure.
7. **US-07 (Admin / Ops):** *As an* Admin, *I want to* manage rooms, equipment inventories, cancellation policies, and RBAC roles *so that* room resources are accurately controlled.
8. **US-08 (Admin / Ops):** *As an* Admin, *I want to* generate usage and audit reports *so that* I can track room utilization and eliminate manual ledgers.

#### Detailed Use Case Descriptions

##### UC1 — Login / Authenticate
- **Primary Actor:** Employee / User, Executive User, Admin / Operations
- **Preconditions:** User account exists and is active in `USERS` (`D1`).
- **Main Success Scenario:**
  1. User enters corporate email and password.
  2. System verifies credentials against `D1`.
  3. System creates an authenticated session and loads the user's RBAC `Role` and `Access_Level`.
  4. User is redirected to the role-appropriate dashboard.
- **Alternative / Failure Scenarios:**
  - *2a. Invalid credentials:* System displays an error message and denies access.
  - *2b. Inactive account:* System notifies user to contact Admin / Operations.
- **Postconditions:** Authenticated session token and RBAC permissions are active.

##### UC2 — Search & View Rooms
- **Primary Actor:** Employee / User, Executive User
- **Preconditions:** User is authenticated (UC1).
- **Main Success Scenario:**
  1. User enters date, start/end time, and optional capacity or equipment filters.
  2. System queries `ROOMS` / `EQUIPMENT` (`D2`) and excludes overlapping confirmed bookings in `BOOKINGS` (`D3`).
  3. System displays matching rooms with capacity, equipment list, access tier, and real-time availability status.
- **Alternative / Failure Scenarios:**
  - *2a. No rooms match filters:* System displays a "No rooms available" notice and suggests relaxing filters or trying another time slot.
- **Postconditions:** User views accurate, real-time room availability.

##### UC3 — Book Meeting Room *(Core Use Case)*
- **Primary Actor:** Employee / User, Executive User
- **Supporting Actor:** Notification Service (via UC8)
- **Included Use Cases:** UC6 (Validate RBAC, Capacity & Conflicts), UC8 (Send Automated Notification)
- **Extension Point:** `validation failed` → extends via UC7 (Suggest Alternative Room)
- **Preconditions:** User is authenticated (UC1) and has selected a room, date, start/end time, attendee count, and required equipment.
- **Main Success Scenario:**
  1. User submits the booking request.
  2. System executes **UC6** to verify: (a) RBAC authorization, (b) `attendee_count ≤ capacity`, (c) no overlapping confirmed booking in `D3`, and (d) required equipment availability.
  3. All four checks pass; system saves the booking in `D3` with `status = "Confirmed"` and generates `booking_id`.
  4. System invokes **UC8** to dispatch confirmation via Email / SMS / In-App alert and logs delivery status in `D4`.
  5. System displays the booking confirmation and ID to the user.
- **Alternative / Failure Scenarios:**
  - *2a. Unauthorized access (RBAC fails):* System rejects the request (`R1`) and explains executive authorization is required.
  - *2b. Capacity, time overlap, or equipment check fails:* System rejects the request (`R2`/`R3`/`R4`) and invokes **UC7** (`«extend»`) to suggest alternative rooms or time slots; user may select an alternative and return to Step 1.
- **Postconditions:** On success, a conflict-free `Confirmed` booking exists in `D3` and notification is logged in `D4`.

##### UC4 — Modify / Cancel Booking
- **Primary Actor:** Employee / User, Executive User
- **Supporting Actor:** Notification Service (via UC8)
- **Included Use Cases:** UC6 (re-validation on modify), UC8 (notification dispatch)
- **Preconditions:** User is authenticated and owns an existing `Confirmed` or `Modified` booking.
- **Main Success Scenario (Modify):**
  1. User opens an existing booking and updates date, time, attendee count, or room.
  2. System executes **UC6** to re-validate the updated details.
  3. System updates the record in `D3` with `status = "Modified"`.
  4. System invokes **UC8** to send an update notification and confirms the change.
- **Alternative Scenario (Cancel):**
  - *1a. User selects Cancel:* System checks room cancellation policy, sets `status = "Cancelled"` in `D3` (immediately freeing the slot), and invokes **UC8** to notify the user.
  - *2a. Modified slot fails UC6 validation:* System keeps the original booking unchanged and displays the rejection reason.
- **Postconditions:** Booking record reflects the new state in `D3` and affected users are notified via `D4`.

##### UC5 — Receive Notifications & UC8 — Send Automated Notification
- **Actors:** Employee / User, Executive User (receive); Notification Service (supporting gateway)
- **Preconditions:** A booking event (`Confirmation`, `Modification`, `Cancellation`, or `Reminder`) has been triggered.
- **Main Success Scenario:**
  1. System retrieves recipient contact details from `D1`.
  2. System builds the message and dispatches it via Email / SMS / In-App Alert through the Notification Service.
  3. Notification Service returns delivery status (`Delivered` / `Failed`).
  4. System logs channel, event type, timestamp, and delivery status in `D4`.
- **Alternative / Failure Scenarios:**
  - *3a. Gateway failure:* System logs `delivery_status = "Failed"` in `D4`, queues a retry, and keeps the in-app alert visible.
- **Postconditions:** Notification attempt is recorded in `D4` and delivered to the user.

##### UC9 — Book Executive Room
- **Primary Actor:** Executive User (inherits Employee / User)
- **Included Use Cases:** UC6 (enforces `role ∈ {Executive, Admin}` for `is_executive = TRUE` rooms)
- **Constraint:** `{RBAC Constraint: Executive or Admin role required}`
- **Preconditions:** User is authenticated with `Executive` or `Admin` role.
- **Main Success Scenario:** Follows the same validation, persistence, and notification flow as **UC3**, with mandatory RBAC verification against `ROLES.access_level` and `ROOMS.is_executive`.
- **Alternative / Failure Scenarios:**
  - *1a. Standard Employee attempts booking:* UC6 rejects immediately (`R1: Unauthorized Access`).
- **Postconditions:** Restricted room booking is saved securely in `D3` and confirmed via UC8.

##### UC10 — Manage Rooms & Equipment
- **Primary Actor:** Admin / Operations
- **Preconditions:** Admin is authenticated with `Admin` role.
- **Main Success Scenario:**
  1. Admin selects Add, Update, or Deactivate Room / Equipment.
  2. Admin specifies room name, location, capacity, `is_executive` flag, and linked equipment quantities (`ROOM_EQUIPMENT`).
  3. System validates and persists changes to `D2` and displays confirmation.
- **Alternative / Failure Scenarios:**
  - *3a. Room has upcoming confirmed bookings:* System warns Admin before deactivation so existing bookings are not orphaned.
- **Postconditions:** Updated room and equipment inventory is immediately reflected in UC2 and UC3.

##### UC11 — Manage Policies & User Roles (RBAC)
- **Primary Actor:** Admin / Operations
- **Preconditions:** Admin is authenticated with `Admin` role.
- **Main Success Scenario:**
  1. Admin updates cancellation notice hours, room usage policy notes, or assigns a user's `role_id` (`Employee` / `Executive` / `Admin`).
  2. System persists updates to `ROLES`/`USERS` (`D1`) or `ROOMS` (`D2`).
  3. System confirms that updated permissions apply on the user's next validated action.
- **Postconditions:** Access levels and usage policies are updated across the system.

##### UC12 — Generate Usage & Audit Reports
- **Primary Actor:** Admin / Operations
- **Preconditions:** Admin is authenticated with `Admin` role.
- **Main Success Scenario:**
  1. Admin selects report type (Utilization, Cancellation Audit, Peak Hours) and date range (plus optional department/room filter).
  2. System aggregates `ROOMS` (`D2`) and `BOOKINGS` (`D3`) records.
  3. System displays summary metrics (total bookings, utilization rate, cancellation count) with export option.
- **Alternative / Failure Scenarios:**
  - *2a. No records in selected date range:* System displays an empty-state notice suggesting a wider range.
- **Postconditions:** Read-only report is presented to Admin; no data is modified.

### 2. Class Diagram
![UML Class Diagram — Meeting Room Booking System](diagrams/uml_class.png)

*(Vector source: [diagrams/uml_class.svg](diagrams/uml_class.svg))*

#### Class Relationships
| Relationship | Type | Multiplicity | Meaning |
|---|---|---|---|
| `Admin` → `User` | Inheritance | — | Admin inherits core user attributes and operations |
| `User` — `Booking` | Association | `1` to `0..*` | One user can make zero or many bookings |
| `Booking` — `Room` | Association | `0..*` to `1` | Each booking reserves exactly one meeting room |
| `Room` ◆— `Equipment` | Composition | `1` to `0..*` | A room owns zero or more equipment items |
| `Booking` — `Notification` | Association | `1` to `1..*` | Every booking event triggers one or more notifications |
| `Admin` — `Report` | Association | `1` to `0..*` | Admins generate zero or many usage/audit reports |
| `Report` ..> `Booking` | Dependency | — | Reports aggregate booking records and utilization |
| `Admin` ..> `Room` | Dependency | — | Admins manage room details and usage policies |

### 3. Sequence Diagram (Book Meeting Room — UC3)
![UML Sequence Diagram — Book Meeting Room](diagrams/uml_sequence.png)

*(Vector source: [diagrams/uml_sequence.svg](diagrams/uml_sequence.svg))*

### 4. Activity Diagram (Room Booking Workflow)
![UML Activity Diagram — Room Booking Workflow](diagrams/uml_activity.png)

*(Vector source: [diagrams/uml_activity.svg](diagrams/uml_activity.svg))*

## Task 7: ERD & Normalization

### 1. Entity-Relationship Diagram (3NF — Crow's Foot Notation)
![Entity-Relationship Diagram — 3NF Relational Schema](diagrams/erd_diagram.png)

*(Vector source: [diagrams/erd_diagram.svg](diagrams/erd_diagram.svg))*

#### Relationship & Cardinality Summary
| Relationship | Cardinality | Foreign Key Location | Description |
|---|---|---|---|
| `DEPARTMENTS` — `USERS` | `1 : 0..*` | `USERS.department_id` | Each department contains zero or more users. |
| `ROLES` — `USERS` | `1 : 0..*` | `USERS.role_id` | Each RBAC role is assigned to zero or more users. |
| `USERS` — `BOOKINGS` | `1 : 0..*` | `BOOKINGS.user_id` | A user can submit zero or more room bookings. |
| `ROOMS` — `BOOKINGS` | `1 : 0..*` | `BOOKINGS.room_id` | A room can appear in zero or more booking records. |
| `BOOKINGS` — `NOTIFICATIONS` | `1 : 1..*` | `NOTIFICATIONS.booking_id` | Every booking event generates one or more alerts. |
| `ROOMS` — `ROOM_EQUIPMENT` | `1 : 0..*` | `ROOM_EQUIPMENT.room_id` | Resolves M:N relationship between rooms and equipment. |
| `EQUIPMENT` — `ROOM_EQUIPMENT` | `1 : 0..*` | `ROOM_EQUIPMENT.equipment_id` | Tracks installed quantity and availability per room. |

---

### 2. Normalization Progression (UNF → 1NF → 2NF → 3NF)
![Database Normalization Progression — UNF to 3NF](diagrams/normalization_flow.png)

*(Vector source: [diagrams/normalization_flow.svg](diagrams/normalization_flow.svg))*

#### Step A: Unnormalized Form (UNF)
Starting from a single flat manual booking sheet containing repeating groups:
```text
BOOKING_SHEET (
  booking_id, booking_date, start_time, end_time, attendee_count, status, created_at,
  user_id, full_name, email, password_hash, phone, is_active,
  department_id, department_name,
  role_id, role_name, access_level,
  room_id, room_name, location, capacity, is_executive, cancellation_notice_hrs, policy_notes,
  notification_id, channel, event_type, delivery_status, sent_at,
  { equipment_id, equipment_name, category, quantity, is_available }  -- repeating group
)
```
**Anomalies:** Repeating equipment group violates atomicity; user, department, role, and room details repeat on every booking row, causing insert, update, and delete anomalies.

#### Step B: First Normal Form (1NF)
- Eliminate the repeating equipment group so every attribute holds a single **atomic** value.
- Assign a composite primary key `(booking_id, equipment_id)` to uniquely identify each flattened row.
```text
BOOKING_1NF ( PK(booking_id, equipment_id), booking_date, start_time, ...,
              equipment_name, category, quantity, is_available )
```
**Remaining issue:** Partial dependencies exist (attributes depending on only part of the composite key):
- `equipment_id → equipment_name, category`
- `booking_id → booking_date, start_time, end_time, user_id, room_id, ...`

#### Step C: Second Normal Form (2NF)
- Remove all **partial dependencies** by splitting entities so every non-key attribute depends on the **whole** primary key:
```text
USERS_2NF      ( PK user_id, full_name, email, password_hash, phone, is_active,
                 department_id, department_name, role_id, role_name, access_level )
ROOMS          ( PK room_id, room_name, location, capacity, is_executive,
                 cancellation_notice_hrs, policy_notes )
EQUIPMENT      ( PK equipment_id, equipment_name, category )
ROOM_EQUIPMENT ( PK(FK room_id, FK equipment_id), quantity, is_available )
BOOKINGS       ( PK booking_id, FK user_id, FK room_id, booking_date, start_time,
                 end_time, attendee_count, status, created_at )
NOTIFICATIONS  ( PK notification_id, FK booking_id, channel, event_type,
                 delivery_status, sent_at )
```
**Remaining issue:** Transitive dependencies still exist inside `USERS_2NF`:
- `user_id → department_id → department_name`
- `user_id → role_id → role_name, access_level`

#### Step D: Third Normal Form (3NF)
- Remove all **transitive dependencies** by extracting `DEPARTMENTS` and `ROLES` into separate relations:
```text
1. DEPARTMENTS    ( PK department_id, department_name [UQ] )
2. ROLES          ( PK role_id, role_name [UQ], access_level )
3. USERS          ( PK user_id, FK department_id, FK role_id, full_name,
                    email [UQ], password_hash, phone, is_active )
4. ROOMS          ( PK room_id, room_name, location, capacity, is_executive,
                    cancellation_notice_hrs, policy_notes )
5. EQUIPMENT      ( PK equipment_id, equipment_name [UQ], category )
6. ROOM_EQUIPMENT ( PK(FK room_id, FK equipment_id), quantity, is_available )
7. BOOKINGS       ( PK booking_id, FK user_id, FK room_id, booking_date,
                    start_time, end_time, attendee_count, status, created_at )
8. NOTIFICATIONS  ( PK notification_id, FK booking_id, channel, event_type,
                    delivery_status, sent_at )
```
Every non-key attribute now depends solely on the key (**1NF**), the whole key (**2NF**), and nothing but the key (**3NF**).
