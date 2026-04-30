# Workforce Skill - Architecture & Flow Diagrams

Visual guide to understanding the Workforce skill architecture.

---

## Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        USER/AGENT                           │
│  "Show me John's attendance for March"                      │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    AGENT PROCESS                            │
│  1. Parse: name="John", period="March"                      │
│  2. Look at systemRole → learn about APIs                   │
│  3. Call searchEmployees to find John's ID                 │
│  4. Call getAttendance with that ID and dates             │
│  5. Format response to user                                 │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              WORKFORCE SKILL (Your Code)                    │
│                                                             │
│  manifest.ts  ← Defines 8 APIs                             │
│  ├─ getEmployee                                            │
│  ├─ searchEmployees    ← Agent calls this                  │
│  ├─ getAttendance      ← Agent calls this                  │
│  ├─ getOccupancy                                           │
│  ├─ getLeaveInfo                                           │
│  ├─ requestLeave                                           │
│  ├─ getTeam                                                │
│  └─ getDepartmentMetrics                                   │
│                                                             │
│  systemRole.ts ← Tells agent how to use APIs               │
│  executor/index.ts ← Routes calls to services              │
│  types.ts ← Type definitions                               │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│          YOUR SERVICE LAYER (Your Code)                     │
│                                                             │
│  employeeService.ts                                         │
│  ├─ getEmployee()                                          │
│  └─ searchEmployees()  ← Queries your database             │
│                                                             │
│  attendanceService.ts                                       │
│  ├─ getAttendance()    ← Queries your database             │
│  └─ getOccupancy()                                         │
│                                                             │
│  leaveService.ts                                            │
│  ├─ getLeaveInfo()                                         │
│  └─ requestLeave()                                         │
│                                                             │
│  organizationService.ts                                     │
│  ├─ getTeam()                                              │
│  └─ getDepartmentMetrics()                                 │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            YOUR COMPANY DATABASE                            │
│                                                             │
│  PostgreSQL / MySQL / etc.                                 │
│                                                             │
│  Tables:                                                    │
│  ├─ employees                                              │
│  ├─ attendance                                             │
│  ├─ leave_requests                                         │
│  ├─ teams                                                  │
│  └─ departments                                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓ Returns data
                       │
┌──────────────────────────────────────────────────────────────┐
│              ← Data flows back up the chain →                │
│                                                              │
│  Database returns: attendance records for John in March      │
│  Service layer processes it                                 │
│  Executor formats response                                  │
│  Skill returns: { attendance: [...], summary: {...} }       │
│  Agent formats: "John was present 22/23 days in March"      │
│  User sees: Nice summary in chat                            │
└──────────────────────────────────────────────────────────────┘
```

---

## API Call Sequence

```
searchEmployees() Call
└─ Manifest defines: searchEmployees API with (name, department, position, limit)
└─ SystemRole tells agent: "Use this to find employees"
└─ Agent calls: searchEmployees({ name: "John" })
└─ Executor receives call
   └─ Routes to: employeeService.searchEmployees()
   └─ Service queries DB:
      SELECT * FROM employees
      WHERE full_name ILIKE '%John%'
      LIMIT 20
   └─ Returns: [
       { employeeId: "EMP-123", name: "John Smith", ... },
       { employeeId: "EMP-456", name: "John Doe", ... }
      ]
└─ Agent gets results and asks user which John

getAttendance() Call
└─ Agent knows: employeeId = "EMP-123"
└─ Agent calls: getAttendance({
     employeeId: "EMP-123",
     startDate: "2024-03-01",
     endDate: "2024-03-31"
   })
└─ Executor receives call
   └─ Routes to: attendanceService.getAttendance()
   └─ Service queries DB:
      SELECT * FROM attendance
      WHERE employee_id = 'EMP-123'
      AND date BETWEEN '2024-03-01' AND '2024-03-31'
      ORDER BY date DESC
   └─ Returns: [
       { date: "2024-03-29", status: "present", check_in: "09:00", check_out: "17:30" },
       { date: "2024-03-28", status: "present", check_in: "09:05", check_out: "17:45" },
       ...22 more days...
       { date: "2024-03-15", status: "absent", check_in: null, check_out: null }
      ]
   └─ Executor calculates summary:
      - present: 22
      - absent: 1
      - half-day: 0
      - total: 23
└─ Agent formats response to user:
   "John was present 22 days, absent 1 day in March"
```

---

## File Structure

```
Your LobeHub Repo
│
├── packages/builtin-tool-workforce/        ← Your new skill package
│   ├── src/
│   │   ├── manifest.ts                     ← API definitions (8 tools)
│   │   ├── systemRole.ts                   ← Agent instructions
│   │   ├── types.ts                        ← Type definitions
│   │   ├── executor/
│   │   │   └── index.ts                    ← Routes calls to services
│   │   └── client/
│   │       └── Inspector/                  ← UI components (optional)
│   └── package.json
│
├── src/server/services/workforce/          ← Your service layer
│   ├── employee.ts                         ← Query employees
│   ├── attendance.ts                       ← Query attendance
│   ├── leave.ts                            ← Manage leave requests
│   └── organization.ts                     ← Query teams/departments
│
├── packages/builtin-tools/src/
│   └── index.ts                            ← Register your skill HERE
│
└── (your database)                         ← PostgreSQL, MySQL, etc.
```

---

## How It Compares to AgentDocuments

### AgentDocuments (Document Storage)

```
Agent Request
    ↓
Skill manages documents (create, read, edit, delete)
    ↓
Storage: Database (agent-scoped documents)
    ↓
Returns: Document content with metadata
```

### Workforce Skill (Data Query)

```
Agent Request
    ↓
Skill queries your business data
    ↓
Source: Your company database (employees, attendance, etc.)
    ↓
Returns: Current business data (not stored in skill)
```

**Key difference:** AgentDocuments stores data. Workforce reads existing data.

---

## The 8 APIs at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                  EMPLOYEE INFORMATION                       │
├─────────────────────────────────────────────────────────────┤
│  getEmployee(employeeId)                                    │
│  → Returns: Employee name, position, department, contact    │
│                                                             │
│  searchEmployees(name, department, position, limit)         │
│  → Returns: List of matching employees                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              ATTENDANCE & OFFICE                            │
├─────────────────────────────────────────────────────────────┤
│  getAttendance(employeeId, startDate, endDate)              │
│  → Returns: Daily attendance records + summary              │
│                                                             │
│  getOccupancy(officeLocation?)                              │
│  → Returns: Current office capacity & occupancy             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 LEAVE & TIME OFF                            │
├─────────────────────────────────────────────────────────────┤
│  getLeaveInfo(employeeId)                                   │
│  → Returns: Leave balance + leave requests                  │
│                                                             │
│  requestLeave(employeeId, startDate, endDate, type)         │
│  → Submits: New leave request → Returns: requestId          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              TEAMS & ORGANIZATION                           │
├─────────────────────────────────────────────────────────────┤
│  getTeam(teamId)                                            │
│  → Returns: Team members, manager, projects                 │
│                                                             │
│  getDepartmentMetrics(department)                           │
│  → Returns: Headcount, budget, open positions               │
└─────────────────────────────────────────────────────────────┘
```

---

## Database Schema Example

What your tables might look like:

```sql
-- Employees Table
CREATE TABLE employees (
  id VARCHAR(20) PRIMARY KEY,      -- EMP-12345
  full_name VARCHAR(255),
  email VARCHAR(255),
  phone VARCHAR(20),
  position VARCHAR(100),
  department VARCHAR(100),
  manager_id VARCHAR(20),
  hire_date DATE,
  status VARCHAR(50)               -- active, inactive, on-leave
);

-- Attendance Table
CREATE TABLE attendance (
  id SERIAL PRIMARY KEY,
  employee_id VARCHAR(20),
  date DATE,
  office_id INT,
  check_in TIMESTAMP,
  check_out TIMESTAMP,
  status VARCHAR(50),              -- present, absent, half-day, leave
  hours_worked DECIMAL(5,2)
);

-- Leave Requests Table
CREATE TABLE leave_requests (
  id VARCHAR(20) PRIMARY KEY,
  employee_id VARCHAR(20),
  start_date DATE,
  end_date DATE,
  type VARCHAR(50),                -- vacation, sick, personal
  status VARCHAR(50),              -- pending, approved, rejected
  reason TEXT,
  request_date DATE,
  approved_date DATE,
  approver_id VARCHAR(20)
);

-- Teams Table
CREATE TABLE teams (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(255),
  manager_id VARCHAR(20),
  location VARCHAR(100),
  budget DECIMAL(12,2)
);

-- Team Members (Junction Table)
CREATE TABLE team_members (
  team_id VARCHAR(50),
  employee_id VARCHAR(20),
  PRIMARY KEY (team_id, employee_id)
);

-- Offices Table
CREATE TABLE offices (
  id SERIAL PRIMARY KEY,
  location VARCHAR(100),
  capacity INT
);

-- Leave Balance Table
CREATE TABLE leave_balance (
  id SERIAL PRIMARY KEY,
  employee_id VARCHAR(20),
  year INT,
  leave_type VARCHAR(50),
  days_available DECIMAL(5,1),
  days_taken DECIMAL(5,1)
);
```

---

## Security Architecture

```
┌─────────────┐
│   AGENT     │  (Claude, not your user)
└──────┬──────┘
       │ "Get John's attendance"
       ↓
┌─────────────────────────────────┐
│   WORKFORCE SKILL               │
│  (Your trusted code)            │
│                                 │
│  ✓ Validates input              │
│  ✓ Checks authorization         │
│  ✓ Uses prepared statements     │
└──────┬──────────────────────────┘
       │ Only safe queries
       ↓
┌──────────────────────────────────┐
│   YOUR DATABASE                  │
│  (Your company data)             │
│                                  │
│  ✓ Protected behind service layer│
│  ✓ No direct SQL injection risk  │
│  ✓ Access control enforced       │
└──────────────────────────────────┘
```

---

## Error Handling Flow

```
searchEmployees({ name: "John" })
│
├─ Input validation
│  └─ name length > 0? ✓
│  └─ name contains SQL? ✓
│
├─ Authorization check
│  └─ User has permission to search? ✓
│
├─ Database query
│  └─ SELECT * FROM employees WHERE full_name ILIKE ?
│
├─ Result processing
│  └─ Format response
│
└─ Return to agent
   └─ { employees: [...], total: 5 }

---

If something fails:

searchEmployees({ name: "' OR '1'='1" })
│
├─ Input validation
│  └─ Contains SQL syntax? ✗ REJECT
│  └─ Throw: "Invalid search term"
│
└─ Agent receives error
   └─ "Search term contains invalid characters"

---

searchEmployees({ name: "John" }) [Unauthorized user]
│
├─ Authorization check
│  └─ User has permission? ✗ REJECT
│  └─ Throw: "Unauthorized"
│
└─ Agent receives error
   └─ "You don't have permission to search employees"
```

---

## Performance Considerations

```
getAttendance(employeeId, startDate="2024-01-01", endDate="2024-03-31")
│
├─ Query optimization
│  ├─ Use index on (employee_id, date) for fast lookup
│  ├─ Limit date range (3 months = ~60 records)
│  └─ Don't fetch full 10 years of data
│
├─ Result processing
│  └─ Calculate summary in application (not in DB if possible)
│
└─ Return { attendance: [...], summary: {...} }
   └─ Typical response: ~100 KB for 3 months


getOccupancy(officeLocation="San Francisco")
│
├─ Real-time calculation
│  ├─ Count check-ins today
│  ├─ Divide by office capacity
│  └─ Instant result
│
└─ Return { occupancy: [...], timestamp: "2024-04-30T14:30:00Z" }
   └─ Very fast, small response


getDepartmentMetrics(department="Engineering")
│
├─ Aggregated query
│  ├─ COUNT employees
│  ├─ SUM budget
│  ├─ COUNT open positions
│  └─ Could use cached result (update hourly)
│
└─ Return { metrics: {...} }
   └─ Fast, small response
```

---

## Scaling Considerations

```
As you grow:

┌─ More employees?
│  └─ Use database indexes on name, department
│  └─ Paginate search results
│  └─ Cache department hierarchies
│
├─ More attendance data?
│  └─ Archive old records to separate table
│  └─ Default to last 30 days
│  └─ Use time-series database for analytics
│
├─ More offices?
│  └─ Cache office list in memory
│  └─ Real-time occupancy via message queue
│
└─ High API load?
   └─ Add rate limiting
   └─ Cache frequent queries
   └─ Use read replicas for database
```

---

## Next Steps

1. **Copy the complete guide** from `WORKFORCE_SKILL_CREATION_GUIDE.md`
2. **Create the directory structure** in your repo
3. **Implement your service layer** with your actual database queries
4. **Test with sample data** before going live
5. **Register the skill** in `packages/builtin-tools/src/index.ts`
6. **Deploy and enjoy** having agent access to workforce data!

Your agents can now help employees check attendance, request leave, see team info, all safely through your skill layer.
