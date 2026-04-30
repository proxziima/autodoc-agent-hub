# Creating a Workforce Skill - Step-by-Step Guide

A complete guide to creating a company-specific skill that fetches data from your service layer.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│           Your New Workforce Skill                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Agent Request: "Show me John's attendance"            │
│         ↓                                               │
│  Skill receives request                                │
│         ↓                                               │
│  Calls your Service Layer                             │
│         ↓                                               │
│  Service fetches from Company Database                │
│         ↓                                               │
│  Returns data to Agent                                 │
│         ↓                                               │
│  Agent processes and responds to user                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Credential & Authorization Strategy (Hybrid Approach)

The Workforce Skill uses a **Hybrid Token + Redis Cache** approach for secure credential and permission management.

### How It Works

```
┌──────────────────────────────────────────────────────────────┐
│                      User Login (LobeHub)                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. User authenticates with LobeHub                         │
│  2. LobeHub creates JWT token with claims:                 │
│     {                                                        │
│       userId: "USER-123",                                   │
│       email: "john@company.com",                            │
│       projectIds: ["PROJ-A", "PROJ-B"],  ← User can see   │
│       role: "manager",                                       │
│       departmentId: "DEPT-ENG"                              │
│     }                                                        │
│  3. Token sent with request                                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────┐
│              Workforce Skill Executor Receives               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Request includes:                                           │
│  {                                                           │
│    name: "getAttendance",                                    │
│    args: { employeeId: "EMP-5432" },                        │
│    user: {  ← From LobeHub context                          │
│      id: "USER-123",                                        │
│      projectIds: ["PROJ-A", "PROJ-B"],                     │
│      role: "manager",                                        │
│      departmentId: "DEPT-ENG"                               │
│    }                                                        │
│  }                                                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────┐
│         Check Permissions (Redis Cache - Fast)              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Extract userId from request                             │
│  2. Check Redis: "USER-123:permissions"                    │
│     If found: Use cached permissions (fast ⚡)              │
│     If not: Query database, cache for 1 hour (slow first)  │
│                                                              │
│  Cached permissions include:                                │
│  {                                                          │
│    projectIds: ["PROJ-A", "PROJ-B"],                       │
│    canViewAttendance: true,                                │
│    canApproveLeave: true,                                  │
│    canViewSalary: false,                                   │
│    expiresAt: "2024-05-30T14:30:00Z"                       │
│  }                                                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────┐
│        Service Layer Filters Data by User Context            │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Verify employee is in user's projects                   │
│     SELECT project_id FROM employees WHERE id = 'EMP-5432' │
│     Check: is project in ["PROJ-A", "PROJ-B"]? ✓          │
│                                                              │
│  2. Query ONLY allowed data                                 │
│     SELECT * FROM attendance                                │
│     WHERE employee_id = 'EMP-5432'                         │
│     AND project_id IN ('PROJ-A', 'PROJ-B')                 │
│                                                              │
│  3. Return filtered results to agent                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              ↓
                      Data returned safely ✓
```

### Key Components

**1. JWT Token (LobeHub provides)**

- Stateless, contains user claims
- Includes projectIds, role, department
- Validated by LobeHub

**2. Redis Cache**

- Fast permission lookup (in-memory)
- TTL of 1 hour (configurable)
- Can be invalidated on demand
- Reduces database queries

**3. Permission Database**

- Source of truth for permissions
- Checked if Redis cache misses
- Can be updated in real-time
- Automatically invalidates Redis

**4. Service Layer Filtering**

- Enforces permissions on every query
- Uses user context to filter results
- Never returns unauthorized data
- Audits access for security

### Workflow

```
Agent Request
  ↓
Extract user context from LobeHub request
  ↓
Check Redis for permissions (fast path)
  ├─ HIT: Use cached permissions → Continue
  └─ MISS: Query database → Cache for 1 hour → Continue
  ↓
Service layer filters query by user's projectIds
  ↓
Only authorized data returned
  ↓
Agent receives filtered response
  ↓
User sees their allowed data only
```

### Permission Levels

Define what each role can do:

```
EMPLOYEE:
├─ canViewOwnAttendance: true
├─ canViewOwnLeaveBalance: true
├─ canRequestLeave: true
└─ canViewOwnTeam: true

MANAGER:
├─ canViewTeamAttendance: true
├─ canViewTeamLeave: true
├─ canApproveLeave: true
├─ canViewTeamOccupancy: true
└─ canViewDepartmentMetrics: true

HR:
├─ canViewAllAttendance: true
├─ canViewAllLeave: true
├─ canApproveAllLeave: true
├─ canViewAllOccupancy: true
├─ canViewAllDepartments: true
└─ canModifyLeaveBalance: true

ADMIN:
└─ All permissions: true
```

### Redis Setup

```bash
# Install Redis
docker run -d -p 6379:6379 redis:latest

# Or use cloud Redis (AWS ElastiCache, Upstash, etc.)
REDIS_URL=redis://localhost:6379
```

### Environment Variables

```bash
# .env
REDIS_URL=redis://localhost:6379
PERMISSION_CACHE_TTL=3600     # 1 hour
PERMISSION_CHECK_TIMEOUT=5000 # 5 seconds
```

---

## Step 1: Create the Package Structure

```bash
mkdir -p packages/builtin-tool-workforce/src/{executor,client}
mkdir -p packages/builtin-tool-workforce/src/{executor,client,Inspector}
```

### File structure:

```
packages/builtin-tool-workforce/
├── src/
│   ├── manifest.ts           ← API definitions
│   ├── systemRole.ts         ← Agent instructions
│   ├── types.ts              ← Type definitions
│   ├── executor/
│   │   └── index.ts          ← Implementation (calls service layer)
│   └── client/
│       ├── Inspector/
│       │   ├── GetEmployee/index.tsx
│       │   ├── ListEmployees/index.tsx
│       │   ├── GetAttendance/index.tsx
│       │   └── ...
│       └── index.ts
├── package.json
└── tsconfig.json
```

---

## Step 2: Define Your APIs (manifest.ts)

```typescript
// packages/builtin-tool-workforce/src/manifest.ts

import type { BuiltinToolManifest } from '@lobechat/types';
import { systemPrompt } from './systemRole';
import { WorkforceApiName, WorkforceIdentifier } from './types';

export const WorkforceManifest: BuiltinToolManifest = {
  api: [
    // ============ Employee Information ============
    {
      description:
        'Get detailed information about an employee including name, department, position, email, phone, hire date, and manager.',
      name: WorkforceApiName.getEmployee,
      parameters: {
        properties: {
          employeeId: {
            description: 'The unique employee ID (e.g., "EMP-12345")',
            type: 'string',
          },
        },
        required: ['employeeId'],
        type: 'object',
      },
    },

    {
      description:
        'Search for employees by name, department, or position. Returns list of matching employees with basic info.',
      name: WorkforceApiName.searchEmployees,
      parameters: {
        properties: {
          department: {
            description: 'Filter by department (e.g., "Engineering", "Sales")',
            type: 'string',
          },
          limit: {
            default: 20,
            description: 'Maximum number of results (default: 20)',
            type: 'number',
          },
          name: {
            description: 'Search for employee by name (partial match OK)',
            type: 'string',
          },
          position: {
            description: 'Filter by job position',
            type: 'string',
          },
        },
        type: 'object',
      },
    },

    {
      description:
        'Get attendance records for an employee within a date range. Returns daily check-in/check-out times and status.',
      name: WorkforceApiName.getAttendance,
      parameters: {
        properties: {
          employeeId: {
            description: 'Employee ID',
            type: 'string',
          },
          endDate: {
            description: 'End date (YYYY-MM-DD). Defaults to today.',
            type: 'string',
          },
          startDate: {
            description: 'Start date (YYYY-MM-DD). Defaults to 30 days ago.',
            type: 'string',
          },
        },
        required: ['employeeId'],
        type: 'object',
      },
    },

    {
      description:
        'Get current occupancy status for office locations. Shows how many people are in each office today.',
      name: WorkforceApiName.getOccupancy,
      parameters: {
        properties: {
          officeLocation: {
            description: 'Optional: Filter by specific office (e.g., "San Francisco", "New York")',
            type: 'string',
          },
        },
        type: 'object',
      },
    },

    // ============ Leave & Time Off ============
    {
      description:
        'Get leave/time-off information for an employee. Shows pending requests, approved time off, and balance.',
      name: WorkforceApiName.getLeaveInfo,
      parameters: {
        properties: {
          employeeId: {
            description: 'Employee ID',
            type: 'string',
          },
        },
        required: ['employeeId'],
        type: 'object',
      },
    },

    {
      description: 'Submit a leave request for an employee. Returns confirmation and request ID.',
      name: WorkforceApiName.requestLeave,
      parameters: {
        properties: {
          days: {
            description: 'Number of days requested',
            minimum: 0.5,
            type: 'number',
          },
          employeeId: {
            description: 'Employee ID',
            type: 'string',
          },
          endDate: {
            description: 'End date of leave (YYYY-MM-DD)',
            type: 'string',
          },
          reason: {
            description: 'Reason for leave request',
            type: 'string',
          },
          startDate: {
            description: 'Start date of leave (YYYY-MM-DD)',
            type: 'string',
          },
          type: {
            description: 'Type of leave',
            enum: ['vacation', 'sick', 'personal', 'other'],
            type: 'string',
          },
        },
        required: ['employeeId', 'startDate', 'endDate', 'type'],
        type: 'object',
      },
    },

    // ============ Team & Organization ============
    {
      description: 'Get team information including members, manager, projects, and team metrics.',
      name: WorkforceApiName.getTeam,
      parameters: {
        properties: {
          teamId: {
            description: 'Team ID or name',
            type: 'string',
          },
        },
        required: ['teamId'],
        type: 'object',
      },
    },

    {
      description:
        'Get department summary including headcount, budget, open positions, and key metrics.',
      name: WorkforceApiName.getDepartmentMetrics,
      parameters: {
        properties: {
          department: {
            description: 'Department name',
            type: 'string',
          },
        },
        required: ['department'],
        type: 'object',
      },
    },
  ],
  identifier: WorkforceIdentifier,
  meta: {
    avatar: '👥',
    description:
      'Access workforce data including employee information, attendance, occupancy, leave management, and team metrics',
    title: 'Workforce',
  },
  systemRole: systemPrompt,
  type: 'builtin',
};
```

---

## Step 3: Define Types (types.ts)

```typescript
// packages/builtin-tool-workforce/src/types.ts

export const WorkforceIdentifier = 'lobe-workforce';

export const WorkforceApiName = {
  // Employee
  getEmployee: 'getEmployee',
  searchEmployees: 'searchEmployees',

  // Attendance
  getAttendance: 'getAttendance',
  getOccupancy: 'getOccupancy',

  // Leave
  getLeaveInfo: 'getLeaveInfo',
  requestLeave: 'requestLeave',

  // Organization
  getTeam: 'getTeam',
  getDepartmentMetrics: 'getDepartmentMetrics',
} as const;

// ============ Employee Types ============
export interface Employee {
  department: string;
  email: string;
  employeeId: string;
  hireDate: string;
  manager?: string;
  name: string;
  phone: string;
  position: string;
  status: 'active' | 'inactive' | 'on-leave';
}

export interface GetEmployeeArgs {
  employeeId: string;
}

export interface GetEmployeeState {
  employee: Employee;
}

// ============ Search Types ============
export interface SearchEmployeesArgs {
  department?: string;
  limit?: number;
  name?: string;
  position?: string;
}

export interface SearchEmployeesState {
  employees: Array<Pick<Employee, 'employeeId' | 'name' | 'position' | 'department'>>;
  total: number;
}

// ============ Attendance Types ============
export interface AttendanceRecord {
  checkInTime?: string;
  checkOutTime?: string;
  date: string;
  hoursWorked?: number;
  status: 'present' | 'absent' | 'half-day' | 'leave';
}

export interface GetAttendanceArgs {
  employeeId: string;
  endDate?: string;
  startDate?: string;
}

export interface GetAttendanceState {
  attendance: AttendanceRecord[];
  employeeId: string;
  summary: {
    absent: number;
    halfDays: number;
    present: number;
    total: number;
  };
}

// ============ Occupancy Types ============
export interface OccupancyRecord {
  capacity: number;
  location: string;
  occupancy: number;
  occupancyPercent: number;
}

export interface GetOccupancyArgs {
  officeLocation?: string;
}

export interface GetOccupancyState {
  occupancy: OccupancyRecord[];
  timestamp: string;
}

// ============ Leave Types ============
export interface LeaveBalance {
  available: number;
  taken: number;
  type: string;
  unit: 'days' | 'hours';
}

export interface LeaveRequest {
  approverName?: string;
  approvedDate?: string;
  endDate: string;
  id: string;
  reason?: string;
  requestDate: string;
  startDate: string;
  status: 'pending' | 'approved' | 'rejected';
  type: string;
}

export interface GetLeaveInfoArgs {
  employeeId: string;
}

export interface GetLeaveInfoState {
  balance: LeaveBalance[];
  employeeId: string;
  requests: LeaveRequest[];
}

export interface RequestLeaveArgs {
  days?: number;
  employeeId: string;
  endDate: string;
  reason?: string;
  startDate: string;
  type: 'vacation' | 'sick' | 'personal' | 'other';
}

export interface RequestLeaveState {
  requestId: string;
  status: 'submitted' | 'pending-approval';
}

// ============ Team Types ============
export interface Team {
  budget?: number;
  headcount: number;
  location?: string;
  manager: string;
  members: string[];
  name: string;
  projects: string[];
  teamId: string;
}

export interface GetTeamArgs {
  teamId: string;
}

export interface GetTeamState {
  team: Team;
}

// ============ Department Types ============
export interface DepartmentMetrics {
  budget?: number;
  department: string;
  headcount: number;
  headcountTarget?: number;
  openPositions: number;
  teams: number;
}

export interface GetDepartmentMetricsArgs {
  department: string;
}

export interface GetDepartmentMetricsState {
  metrics: DepartmentMetrics;
}
```

---

## Step 4: Create System Role (systemRole.ts)

```typescript
// packages/builtin-tool-workforce/src/systemRole.ts

export const systemPrompt = `You have access to a Workforce tool for querying and managing employee data from the company database.

<core_capabilities>
1. **getEmployee** - Retrieve detailed employee information by ID
2. **searchEmployees** - Search employees by name, department, or position
3. **getAttendance** - Get attendance records for a date range
4. **getOccupancy** - Check current office occupancy
5. **getLeaveInfo** - View leave balance and requests for an employee
6. **requestLeave** - Submit a leave request
7. **getTeam** - Get team information and members
8. **getDepartmentMetrics** - View department metrics and statistics
</core_capabilities>

<best_practices>
- Always use employee ID for precise lookups (getEmployee)
- Use searchEmployees when you only know the employee's name
- Attendance queries default to last 30 days; specify dates for custom ranges
- Leave requests require valid dates in YYYY-MM-DD format
- Occupancy shows real-time office capacity
- Use getDepartmentMetrics for organizational planning questions
- Summarize key metrics when presenting data (headcount, open positions, etc.)
</best_practices>

<workflow>
1. Understand what workforce information is being requested
2. Select the appropriate API:
   - Employee info → getEmployee or searchEmployees
   - Attendance → getAttendance
   - Leave → getLeaveInfo or requestLeave
   - Organization → getTeam or getDepartmentMetrics
   - Office usage → getOccupancy
3. Use IDs and proper date formats
4. Present results clearly with key metrics highlighted
</workflow>
`;
```

---

## Step 5: Implement the Executor (executor/index.ts)

This is where you call your **service layer** with user context.

```typescript
// packages/builtin-tool-workforce/src/executor/index.ts

import type { ToolExecutor } from '@lobechat/agent-runtime';
import {
  GetAttendanceArgs,
  GetAttendanceState,
  GetDepartmentMetricsArgs,
  GetDepartmentMetricsState,
  GetEmployeeArgs,
  GetEmployeeState,
  GetLeaveInfoArgs,
  GetLeaveInfoState,
  GetOccupancyArgs,
  GetOccupancyState,
  GetTeamArgs,
  GetTeamState,
  RequestLeaveArgs,
  RequestLeaveState,
  SearchEmployeesArgs,
  SearchEmployeesState,
  WorkforceApiName,
} from '../types';

// Import your existing service layer
import { employeeService } from '@/server/services/workforce/employee';
import { attendanceService } from '@/server/services/workforce/attendance';
import { leaveService } from '@/server/services/workforce/leave';
import { organizationService } from '@/server/services/workforce/organization';

// Import permission service (hybrid approach)
import { permissionService } from '@/server/services/workforce/permissions';

// User context type
interface UserContext {
  id: string;
  projectIds: string[];
  role: 'employee' | 'manager' | 'hr' | 'admin';
  departmentId?: string;
  managerId?: string;
}

/**
 * WorkforceExecutor with permission checks
 *
 * Each API call:
 * 1. Extracts user context from request
 * 2. Fetches and validates permissions (Redis cache)
 * 3. Passes user context to service layer
 * 4. Service layer filters data by user's access
 * 5. Returns only authorized data
 */
export const WorkforceExecutor: ToolExecutor = async (
  name,
  args,
  context, // ← LobeHub provides this with user info
) => {
  // Extract user from LobeHub context
  const user: UserContext = context?.user;

  if (!user || !user.id) {
    throw new Error('Unauthorized: User context not found');
  }

  // Hybrid approach: Check Redis cache first, then database
  const userPermissions = await permissionService.getUserPermissions(user.id);

  // Create userContext object to pass to services
  const userContext = {
    userId: user.id,
    projectIds: userPermissions.projectIds || user.projectIds,
    role: user.role,
    departmentId: user.departmentId,
    canViewAttendance: userPermissions.canViewAttendance,
    canApproveLeave: userPermissions.canApproveLeave,
    canViewSalary: userPermissions.canViewSalary,
    canModifyDepartments: userPermissions.canModifyDepartments,
  };

  // Audit log the request
  await permissionService.auditAccess({
    userId: user.id,
    action: name,
    timestamp: new Date(),
    args: JSON.stringify(args),
  });

  switch (name) {
    // ============ Employee Information ============
    case WorkforceApiName.getEmployee: {
      const { employeeId } = args as GetEmployeeArgs;

      // Service layer checks: Is this employee in user's allowed projects?
      const employee = await employeeService.getEmployee(employeeId, userContext);

      return { employee } as GetEmployeeState;
    }

    case WorkforceApiName.searchEmployees: {
      const { name, department, position, limit } = args as SearchEmployeesArgs;

      // Search only in user's accessible projects
      const results = await employeeService.searchEmployees(
        {
          department,
          limit: limit || 20,
          name,
          position,
        },
        userContext,
      );

      return {
        employees: results.data,
        total: results.total,
      } as SearchEmployeesState;
    }

    // ============ Attendance ============
    case WorkforceApiName.getAttendance: {
      // Check permission: can this user view attendance?
      if (!userContext.canViewAttendance) {
        throw new Error('Unauthorized: You do not have permission to view attendance');
      }

      const { employeeId, startDate, endDate } = args as GetAttendanceArgs;
      const records = await attendanceService.getAttendance(
        employeeId,
        {
          endDate: endDate || new Date().toISOString().split('T')[0],
          startDate:
            startDate ||
            new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString().split('T')[0],
        },
        userContext, // ← Pass user context for filtering
      );

      const summary = {
        absent: records.filter((r) => r.status === 'absent').length,
        halfDays: records.filter((r) => r.status === 'half-day').length,
        present: records.filter((r) => r.status === 'present').length,
        total: records.length,
      };

      return {
        attendance: records,
        employeeId,
        summary,
      } as GetAttendanceState;
    }

    case WorkforceApiName.getOccupancy: {
      const { officeLocation } = args as GetOccupancyArgs;

      // Managers can only see their own location
      const location = userContext.role === 'manager' ? userContext.departmentId : officeLocation;

      const occupancy = await attendanceService.getOccupancy(location, userContext);

      return {
        occupancy,
        timestamp: new Date().toISOString(),
      } as GetOccupancyState;
    }

    // ============ Leave ============
    case WorkforceApiName.getLeaveInfo: {
      const { employeeId } = args as GetLeaveInfoArgs;

      // Employees can only see their own leave
      // Managers can see their team's leave
      const targetEmployeeId = userContext.role === 'employee' ? user.id : employeeId;

      const [balance, requests] = await Promise.all([
        leaveService.getLeaveBalance(targetEmployeeId, userContext),
        leaveService.getLeaveRequests(targetEmployeeId, userContext),
      ]);

      return {
        balance,
        employeeId: targetEmployeeId,
        requests,
      } as GetLeaveInfoState;
    }

    case WorkforceApiName.requestLeave: {
      const { employeeId, startDate, endDate, type, reason } = args as RequestLeaveArgs;

      // Employees can only request leave for themselves
      if (userContext.role === 'employee' && employeeId !== user.id) {
        throw new Error('Unauthorized: You can only request leave for yourself');
      }

      const result = await leaveService.requestLeave(
        {
          employeeId,
          endDate,
          reason,
          startDate,
          type,
        },
        userContext,
      );

      return {
        requestId: result.id,
        status: 'submitted',
      } as RequestLeaveState;
    }

    // ============ Organization ============
    case WorkforceApiName.getTeam: {
      const { teamId } = args as GetTeamArgs;

      // Managers can only see their own team
      const targetTeamId = userContext.role === 'manager' ? userContext.departmentId : teamId;

      const team = await organizationService.getTeam(targetTeamId, userContext);

      return { team } as GetTeamState;
    }

    case WorkforceApiName.getDepartmentMetrics: {
      // Check permission
      if (!userContext.role || userContext.role === 'employee') {
        throw new Error('Unauthorized: Only managers and HR can view department metrics');
      }

      const { department } = args as GetDepartmentMetricsArgs;

      // Managers can only see their own department
      const targetDept = userContext.role === 'manager' ? userContext.departmentId : department;

      const metrics = await organizationService.getDepartmentMetrics(targetDept, userContext);

      return { metrics } as GetDepartmentMetricsState;
    }

    default:
      throw new Error(`Unknown workforce API: ${name}`);
  }
};
```

---

## Step 6: Create Your Service Layer (if not exists)

This is where you connect to your **actual company database** with user context filtering.

```typescript
// src/server/services/workforce/employee.ts

import { db } from '@/database'; // Your database connection

interface UserContext {
  userId: string;
  projectIds: string[];
  role: string;
  canViewAttendance?: boolean;
}

export const employeeService = {
  /**
   * Get single employee with authorization check
   * Verifies the employee is in one of user's allowed projects
   */
  async getEmployee(employeeId: string, userContext: UserContext) {
    // Input validation
    if (!employeeId.match(/^EMP-\d+$/)) {
      throw new Error('Invalid employee ID format');
    }

    // Get employee and their project
    const employee = await db.query(`SELECT * FROM employees WHERE id = $1`, [employeeId]);

    if (!employee) {
      throw new Error(`Employee ${employeeId} not found`);
    }

    // Authorization check: Is this employee in user's allowed projects?
    if (!userContext.projectIds.includes(employee.project_id)) {
      throw new Error('Unauthorized: This employee is not in your accessible projects');
    }

    return {
      department: employee.department,
      email: employee.email,
      employeeId: employee.id,
      hireDate: employee.hire_date,
      manager: employee.manager_id,
      name: employee.full_name,
      phone: employee.phone,
      position: employee.position,
      status: employee.status,
    };
  },

  /**
   * Search employees with automatic filtering by user's projects
   * Never returns employees from projects user can't access
   */
  async searchEmployees(
    filters: {
      name?: string;
      department?: string;
      position?: string;
      limit: number;
    },
    userContext: UserContext,
  ) {
    let query = 'SELECT * FROM employees WHERE 1=1';
    const params: any[] = [];

    // CRITICAL: Always filter by user's allowed projects
    params.push(userContext.projectIds);
    query += ` AND project_id = ANY($${params.length})`;

    if (filters.name) {
      params.push(`%${filters.name}%`);
      query += ` AND full_name ILIKE $${params.length}`;
    }

    if (filters.department) {
      params.push(filters.department);
      query += ` AND department = $${params.length}`;
    }

    if (filters.position) {
      params.push(filters.position);
      query += ` AND position = $${params.length}`;
    }

    params.push(filters.limit);
    query += ` LIMIT $${params.length}`;

    const employees = await db.query(query, params);

    return {
      data: employees.map((e) => ({
        department: e.department,
        employeeId: e.id,
        name: e.full_name,
        position: e.position,
      })),
      total: employees.length,
    };
  },
};
```

```typescript
// src/server/services/workforce/attendance.ts

interface UserContext {
  userId: string;
  projectIds: string[];
  role: string;
  departmentId?: string;
}

export const attendanceService = {
  /**
   * Get attendance with authorization filtering
   * Managers can see team, employees see self, HR sees all in projects
   */
  async getAttendance(
    employeeId: string,
    dateRange: {
      startDate: string;
      endDate: string;
    },
    userContext: UserContext,
  ) {
    // Validate employee exists and is in user's projects
    const employee = await db.query(`SELECT project_id FROM employees WHERE id = $1`, [employeeId]);

    if (!employee) {
      throw new Error(`Employee ${employeeId} not found`);
    }

    // Authorization: Can user access this employee?
    if (!userContext.projectIds.includes(employee.project_id)) {
      throw new Error('Unauthorized: Cannot access this employee');
    }

    // Query attendance filtered by user's projects
    const records = await db.query(
      `SELECT a.* FROM attendance a
       JOIN employees e ON a.employee_id = e.id
       WHERE a.employee_id = $1 
       AND a.date BETWEEN $2 AND $3
       AND e.project_id = ANY($4)
       ORDER BY a.date DESC`,
      [employeeId, dateRange.startDate, dateRange.endDate, userContext.projectIds],
    );

    return records.map((r) => ({
      checkInTime: r.check_in,
      checkOutTime: r.check_out,
      date: r.date,
      hoursWorked: r.hours_worked,
      status: r.status,
    }));
  },

  /**
   * Get office occupancy with location filtering
   * Managers can only see their own location
   */
  async getOccupancy(officeLocation: string | undefined, userContext: UserContext) {
    let query = `
      SELECT o.location, COUNT(*) as occupancy, o.capacity
      FROM attendance a
      JOIN offices o ON a.office_id = o.id
      JOIN employees e ON a.employee_id = e.id
      WHERE DATE(a.date) = CURRENT_DATE
      AND a.check_in IS NOT NULL
      AND e.project_id = ANY($1)
    `;

    const params: any[] = [userContext.projectIds];

    // If location specified, add filter
    if (officeLocation) {
      params.push(officeLocation);
      query += ` AND o.location = $${params.length}`;
    }

    query += ' GROUP BY o.location, o.capacity';

    const results = await db.query(query, params);

    return results.map((r) => ({
      capacity: r.capacity,
      location: r.location,
      occupancy: r.occupancy,
      occupancyPercent: (r.occupancy / r.capacity) * 100,
    }));
  },
};
```

```typescript
// src/server/services/workforce/permissions.ts
// Hybrid approach: Redis cache + Database lookup

import { redis } from '@/redis'; // Your Redis client
import { db } from '@/database';

const PERMISSION_CACHE_TTL = 3600; // 1 hour

export const permissionService = {
  /**
   * Get user permissions with Redis caching
   * Fast path: Check Redis first (cache hit = instant)
   * Slow path: Query database, then cache for 1 hour
   */
  async getUserPermissions(userId: string) {
    const cacheKey = `permissions:${userId}`;

    // Try Redis first (fast)
    try {
      const cached = await redis.get(cacheKey);
      if (cached) {
        return JSON.parse(cached);
      }
    } catch (err) {
      console.error('Redis read error:', err);
      // Fall through to database
    }

    // Cache miss: Query database (slow)
    const perms = await db.query(`SELECT * FROM user_permissions WHERE user_id = $1`, [userId]);

    if (!perms) {
      throw new Error(`No permissions found for user ${userId}`);
    }

    const permissions = {
      projectIds: perms.project_ids || [],
      canViewAttendance: perms.can_view_attendance,
      canApproveLeave: perms.can_approve_leave,
      canViewSalary: perms.can_view_salary,
      canModifyDepartments: perms.can_modify_departments,
      expiresAt: new Date(Date.now() + PERMISSION_CACHE_TTL * 1000).toISOString(),
    };

    // Cache for next time (async, don't wait)
    redis
      .setex(cacheKey, PERMISSION_CACHE_TTL, JSON.stringify(permissions))
      .catch((err) => console.error('Redis write error:', err));

    return permissions;
  },

  /**
   * Invalidate cached permissions (call when permissions change)
   */
  async invalidateUserPermissions(userId: string) {
    const cacheKey = `permissions:${userId}`;
    await redis.del(cacheKey);
  },

  /**
   * Audit log all API access for security
   */
  async auditAccess(audit: { userId: string; action: string; timestamp: Date; args: string }) {
    try {
      await db.query(
        `INSERT INTO audit_logs (user_id, action, args, created_at)
         VALUES ($1, $2, $3, $4)`,
        [audit.userId, audit.action, audit.args, audit.timestamp],
      );
    } catch (err) {
      // Don't fail the request if audit fails, but log it
      console.error('Audit logging failed:', err);
    }
  },
};
```

---

## Step 6.5: Set Up Permission & Audit Database Tables

Create the supporting tables for the hybrid credential approach:

```sql
-- User Permissions Table (source of truth)
CREATE TABLE user_permissions (
  user_id VARCHAR(20) PRIMARY KEY,
  project_ids TEXT[] NOT NULL DEFAULT '{}',  -- Array of allowed project IDs
  can_view_attendance BOOLEAN DEFAULT true,
  can_approve_leave BOOLEAN DEFAULT false,
  can_view_salary BOOLEAN DEFAULT false,
  can_modify_departments BOOLEAN DEFAULT false,
  role VARCHAR(50) NOT NULL,                 -- employee, manager, hr, admin
  department_id VARCHAR(50),
  manager_id VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Create index for fast lookup
CREATE INDEX idx_user_permissions_user_id ON user_permissions(user_id);

-- Audit Log Table (for security & compliance)
CREATE TABLE audit_logs (
  id SERIAL PRIMARY KEY,
  user_id VARCHAR(20) NOT NULL,
  action VARCHAR(100) NOT NULL,
  args TEXT,
  ip_address INET,
  status VARCHAR(50),
  error_message TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes for audit queries
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);

-- Example data
INSERT INTO user_permissions (
  user_id,
  project_ids,
  can_view_attendance,
  can_approve_leave,
  role,
  department_id
) VALUES
  ('USER-123', ARRAY['PROJ-A', 'PROJ-B'], true, true, 'manager', 'DEPT-ENG'),
  ('USER-456', ARRAY['PROJ-A'], true, false, 'employee', 'DEPT-ENG'),
  ('USER-789', ARRAY['PROJ-A', 'PROJ-B', 'PROJ-C'], true, true, 'hr', NULL);
```

### Redis Cache Structure

```
Key: "permissions:USER-123"
Value:
{
  "projectIds": ["PROJ-A", "PROJ-B"],
  "canViewAttendance": true,
  "canApproveLeave": true,
  "canViewSalary": false,
  "canModifyDepartments": false,
  "expiresAt": "2024-05-30T14:30:00Z"
}

TTL: 3600 seconds (1 hour)
```

### Permission Flow Summary

```
Request arrives with user: { id: "USER-123", ... }
  ↓
permissionService.getUserPermissions("USER-123")
  ↓
Check Redis cache "permissions:USER-123"
  ├─ HIT → Return cached permissions (fast ⚡)
  └─ MISS → Query database → Cache → Return permissions (slow)
  ↓
Executor receives permissions:
  {
    projectIds: ["PROJ-A", "PROJ-B"],
    canViewAttendance: true,
    ...
  }
  ↓
Service layer filters queries using projectIds
  WHERE project_id IN ('PROJ-A', 'PROJ-B')
  ↓
Only authorized data returned
```

---

## Step 7: Register the Skill (packages/builtin-tools/src/index.ts)

```typescript
// packages/builtin-tools/src/index.ts

import { WorkforceManifest } from '@lobechat/builtin-tool-workforce';

// Add to imports at top
import { WorkforceManifest } from '@lobechat/builtin-tool-workforce';

// Add to defaultToolIds array (so it's available by default)
export const defaultToolIds = [
  // ... existing tools
  WorkforceManifest.identifier, // Add this
];

// Add to builtinTools array
export const builtinTools: LobeBuiltinTool[] = [
  // ... existing tools
  {
    identifier: WorkforceManifest.identifier,
    manifest: WorkforceManifest,
    type: 'builtin',
  },
  // ... rest of tools
];
```

---

## Step 8: Create package.json

```json
{
  "dependencies": {
    "@lobechat/types": "*",
    "@lobechat/agent-runtime": "*"
  },
  "description": "Workforce management tool for accessing employee data",
  "devDependencies": {
    "typescript": "^5.0"
  },
  "files": ["es"],
  "main": "./es/index.js",
  "name": "@lobechat/builtin-tool-workforce",
  "scripts": {
    "build": "tsc",
    "test": "vitest"
  },
  "types": "./es/index.d.ts",
  "version": "1.0.0"
}
```

---

## Step 8.5: Redis Setup & Configuration

### Local Development

```bash
# Using Docker (recommended)
docker run -d \
  --name workforce-redis \
  -p 6379:6379 \
  redis:latest

# Or install locally (macOS)
brew install redis
redis-server

# Test connection
redis-cli ping
# Should return: PONG
```

### Environment Variables

```bash
# .env.local or .env.development
REDIS_URL=redis://localhost:6379
WORKFORCE_REDIS_DB=0
PERMISSION_CACHE_TTL=3600     # 1 hour
PERMISSION_CHECK_TIMEOUT=5000 # 5 seconds
AUDIT_LOG_ENABLED=true

# Production (use managed Redis)
REDIS_URL=redis://default:password@cache.yourcompany.com:6379
REDIS_TLS_ENABLED=true
```

### Production Redis Options

1. **AWS ElastiCache** - Managed Redis in AWS
2. **Upstash** - Serverless Redis
3. **Redis Cloud** - Fully managed Redis
4. **Self-hosted** - Your own Redis cluster with replication

### Cache Warming (Optional)

Load frequently accessed permissions at startup:

```typescript
// src/server/services/workforce/permissions.ts

export async function warmPermissionCache() {
  // Get all active users with permissions
  const users = await db.query(
    `SELECT user_id FROM user_permissions WHERE updated_at > NOW() - INTERVAL '24 hours'`,
  );

  for (const user of users) {
    await permissionService.getUserPermissions(user.user_id);
    // Loads into cache on startup
  }

  console.log(`Warmed ${users.length} permissions into Redis cache`);
}

// Call on server startup
warmPermissionCache().catch(console.error);
```

### Monitoring Redis

```bash
# Monitor all commands
redis-cli monitor

# Check memory usage
redis-cli info memory

# Check key count
redis-cli dbsize

# Check specific key
redis-cli get "permissions:USER-123"

# Clear cache (be careful!)
redis-cli flushdb
```

---

## Step 9: How Agents Use It

```
User: "Show me John's attendance for March"

Agent workflow:
1. Receives system prompt mentioning Workforce tool
2. Parses: name="John", time period="March"
3. Calls searchEmployees({ name: "John" })
   → Gets employeeId: "EMP-5432"
4. Calls getAttendance({
     employeeId: "EMP-5432",
     startDate: "2024-03-01",
     endDate: "2024-03-31"
   })
5. Receives: 22 days present, 1 absent, 0 half days
6. Responds: "John was present for 22 days in March, absent 1 day"

---

User: "How many people are in the San Francisco office today?"

Agent workflow:
1. Calls getOccupancy({ officeLocation: "San Francisco" })
2. Receives: occupancy=45/100 capacity (45%)
3. Responds: "45 people are in San Francisco today (45% capacity)"

---

User: "Submit my vacation request for next week"

Agent workflow:
1. Calls requestLeave({
     employeeId: "current-user-id",
     startDate: "2024-04-08",
     endDate: "2024-04-12",
     type: "vacation",
     reason: "Personal vacation"
   })
2. Receives: requestId: "REQ-98765", status: "submitted"
3. Responds: "Your vacation request has been submitted for approval"
```

---

## The Key Pattern

```
Your Skill Architecture:

Agent Request
    ↓
manifest.ts (defines what APIs exist)
    ↓
systemRole.ts (tells agent how to use them)
    ↓
executor/index.ts (receives the call)
    ↓
Your Service Layer (employeeService, attendanceService, etc.)
    ↓
Your Company Database (PostgreSQL, MySQL, etc.)
    ↓
Returns data
    ↓
Agent processes and responds to user
```

**The key is:** You own the service layer. Agents don't touch your database directly - they call your safe APIs.

---

## Security Best Practices (Hybrid Approach)

### 1. Credentials & Authorization

```typescript
// ✅ ALWAYS extract user context from LobeHub
const user = context?.user;
if (!user || !user.id) {
  throw new Error('Unauthorized: No user context');
}

// ✅ ALWAYS verify permissions via Redis/Database
const permissions = await permissionService.getUserPermissions(user.id);

// ❌ NEVER trust user-provided projectIds
// ❌ NEVER skip authorization checks

// ✅ ALWAYS pass userContext to service layer
await attendanceService.getAttendance(employeeId, dateRange, userContext);
```

### 2. Input Validation

```typescript
// ✅ Good - validate format
if (!employeeId.match(/^EMP-\d+$/)) {
  throw new Error('Invalid employee ID format');
}

// ✅ Good - validate dates
const startDate = new Date(args.startDate);
if (isNaN(startDate.getTime())) {
  throw new Error('Invalid date format');
}

// ❌ Bad - SQL injection risk
const query = `SELECT * FROM employees WHERE id = '${employeeId}'`;
```

### 3. Prepared Statements (CRITICAL)

```typescript
// ✅ Good - parameterized with $1, $2, etc
const employee = await db.query('SELECT * FROM employees WHERE id = $1', [employeeId]);

// ✅ Good - array parameters
const employees = await db.query('SELECT * FROM employees WHERE project_id = ANY($1)', [
  userContext.projectIds,
]);

// ❌ NEVER use string interpolation
const employee = await db.query(
  `SELECT * FROM employees WHERE id = '${employeeId}'`, // SQL INJECTION!
);
```

### 4. Service Layer Authorization

```typescript
// ✅ ALWAYS filter by user's allowed projects
async searchEmployees(filters, userContext) {
  let query = 'SELECT * FROM employees WHERE 1=1';
  const params = [];

  // CRITICAL: Always add this
  params.push(userContext.projectIds);
  query += ` AND project_id = ANY($${params.length})`;

  // ... rest of filters
  return db.query(query, params);
}

// ✅ ALWAYS verify access before returning data
async getAttendance(employeeId, dateRange, userContext) {
  // Check if employee exists in user's projects
  const employee = await db.query(
    'SELECT project_id FROM employees WHERE id = $1',
    [employeeId]
  );

  if (!userContext.projectIds.includes(employee.project_id)) {
    throw new Error('Unauthorized');
  }

  return db.query(
    'SELECT * FROM attendance WHERE employee_id = $1 ...',
    [employeeId]
  );
}
```

### 5. Hybrid Caching Security

```typescript
// ✅ Redis is for CACHING permissions, not source of truth
// ✅ Database is source of truth
// ✅ Redis cache expires (1 hour TTL)
// ✅ Can invalidate immediately if permissions change

async getUserPermissions(userId: string) {
  // Try cache first
  const cached = await redis.get(`permissions:${userId}`);
  if (cached) return JSON.parse(cached); // Fast

  // Cache miss: query database
  const perms = await db.query(
    'SELECT * FROM user_permissions WHERE user_id = $1',
    [userId]
  );

  // Cache for 1 hour
  redis.setex(cacheKey, 3600, JSON.stringify(perms));
  return perms;
}

// ✅ When permissions change, invalidate cache immediately
async updateUserPermissions(userId: string, newPerms) {
  await db.query(
    'UPDATE user_permissions SET ... WHERE user_id = $1',
    [userId]
  );

  // Invalidate cache
  await redis.del(`permissions:${userId}`);
}
```

### 6. Rate Limiting & Throttling

```typescript
// ✅ Implement rate limits
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false,
});

// Apply to workforce routes
app.use('/api/workforce', limiter);
```

### 7. Audit Logging

```typescript
// ✅ Log all access for compliance
async auditAccess(audit: {
  userId: string;
  action: string;
  timestamp: Date;
  args: string;
}) {
  await db.query(
    `INSERT INTO audit_logs (user_id, action, args, created_at)
     VALUES ($1, $2, $3, $4)`,
    [audit.userId, audit.action, audit.args, audit.timestamp]
  );
}

// ✅ Call from executor for every API call
await permissionService.auditAccess({
  userId: user.id,
  action: name,
  timestamp: new Date(),
  args: JSON.stringify(args),
});
```

### 8. Error Handling

```typescript
// ✅ Don't expose internal details
throw new Error('Unauthorized: You do not have access to this employee');

// ❌ Don't expose database details
throw new Error('SQL: SELECT failed from employees table');

// ✅ Log errors for debugging (server-side only)
console.error(`Auth failed for user ${userId}:`, err);

// ❌ Don't log sensitive data in errors
console.error(`Auth failed for user with password: ${password}`); // NEVER!
```

### 9. HTTPS Only (Production)

```bash
# ✅ Always use HTTPS
FORCE_HTTPS=true
TLS_CERT=/path/to/cert.pem
TLS_KEY=/path/to/key.pem

# ❌ Never send credentials over HTTP
```

### 10. Credential Rotation

```typescript
// Periodically rotate Redis cache key format
// Change key prefix annually

// Old format
redis.get('permissions:USER-123');

// New format (2025)
redis.get('permissions:v2025:USER-123');
```

### Security Checklist

✅ User context extracted from LobeHub\
✅ Permissions checked via Redis/DB\
✅ All inputs validated\
✅ Prepared statements used everywhere\
✅ Service layer filters by userContext\
✅ Authorization checked before returning data\
✅ Rate limiting implemented\
✅ Audit logging enabled\
✅ Errors don't expose internals\
✅ HTTPS only in production\
✅ Redis cache has TTL (not permanent)\
✅ No credentials in logs/errors

---

## Testing Your Skill

```typescript
// packages/builtin-tool-workforce/__tests__/executor.test.ts

import { describe, it, expect, vi } from 'vitest';
import { WorkforceExecutor } from '../src/executor';

describe('Workforce Executor', () => {
  it('should get employee by ID', async () => {
    const result = await WorkforceExecutor('getEmployee', {
      employeeId: 'EMP-12345',
    });

    expect(result.employee).toBeDefined();
    expect(result.employee.employeeId).toBe('EMP-12345');
  });

  it('should search employees by name', async () => {
    const result = await WorkforceExecutor('searchEmployees', {
      name: 'John',
      limit: 10,
    });

    expect(result.employees).toBeInstanceOf(Array);
  });

  it('should get attendance summary', async () => {
    const result = await WorkforceExecutor('getAttendance', {
      employeeId: 'EMP-12345',
      startDate: '2024-03-01',
      endDate: '2024-03-31',
    });

    expect(result.summary).toBeDefined();
    expect(result.summary.present).toBeGreaterThanOrEqual(0);
  });
});
```

---

## Build & Deploy

```bash
# Build the skill
npm run build -w packages/builtin-tool-workforce

# Test it
npm run test -w packages/builtin-tool-workforce

# The skill is now available to all agents
```

---

## Summary

**Your Workforce Skill with Hybrid Credential Approach:**

### Architecture

✅ LobeHub provides user context (JWT token with projectIds, role)\
✅ Executor receives user context from LobeHub request\
✅ Permissions checked via Redis cache (fast) + Database (source of truth)\
✅ Service layer filters all queries by user's allowed projectIds\
✅ Audit logging tracks all access for compliance

### Security

✅ Token-based auth (JWT from LobeHub)\
✅ Redis caching for fast permission lookups\
✅ Database as source of truth for permissions\
✅ TTL on cache (1 hour) - permissions expire\
✅ Prepared statements prevent SQL injection\
✅ Input validation on all arguments\
✅ Authorization checks before returning data\
✅ Rate limiting prevents abuse\
✅ Audit logs for compliance

### Key Features

✅ Follows AgentDocuments pattern\
✅ Defines 8 APIs agents can call\
✅ Role-based access control (employee, manager, hr, admin)\
✅ Project-based filtering (users only see allowed projects)\
✅ Real-time permission updates (cache invalidation)\
✅ Audit trail of all access\
✅ Extensible (add more APIs as needed)

### Key Files

**Skill Definition:**

- `manifest.ts` - API definitions (8 tools)
- `systemRole.ts` - Agent instructions
- `types.ts` - Type definitions
- `executor/index.ts` - Route calls + check permissions
- `packages/builtin-tools/src/index.ts` - Registration

**Service Layer:**

- `src/server/services/workforce/employee.ts` - Employee queries
- `src/server/services/workforce/attendance.ts` - Attendance queries
- `src/server/services/workforce/leave.ts` - Leave requests
- `src/server/services/workforce/organization.ts` - Team/department queries
- `src/server/services/workforce/permissions.ts` - Permission caching

**Database:**

- `user_permissions` table - What each user can access
- `audit_logs` table - Access history
- Your existing `employees`, `attendance`, `leave_requests` tables

**Infrastructure:**

- Redis - Permission cache (1 hour TTL)
- PostgreSQL/MySQL - Source of truth
- LobeHub - User authentication

### Workflow Summary

```
1. User logs into LobeHub
2. LobeHub creates JWT: { userId, projectIds: ["PROJ-A", "PROJ-B"], role: "manager" }
3. Agent makes request: "Show me John's attendance"
4. LobeHub passes token + context to executor
5. Executor calls permissionService.getUserPermissions(userId)
   → Checks Redis (fast) → Database if miss → Caches for 1 hour
6. Executor gets: { projectIds: ["PROJ-A", "PROJ-B"], canViewAttendance: true }
7. Executor passes userContext to service layer
8. Service layer queries:
   SELECT * FROM attendance
   WHERE employee_id = 'EMP-5432'
   AND employee.project_id IN ('PROJ-A', 'PROJ-B')
9. Only returns data user can access
10. Agent formats response to user
11. Access logged in audit_logs table
```

### Implementation Steps

1. **Create package structure** - directories and files
2. **Define APIs** - manifest.ts with 8 tools
3. **Create system prompt** - systemRole.ts
4. **Implement executor** - receive context, check permissions, route calls
5. **Implement service layer** - query database with user filtering
6. **Set up permissions table** - user_permissions + audit_logs
7. **Configure Redis** - .env variables
8. **Register in builtin-tools** - one line in index.ts
9. **Test thoroughly** - permission checks, edge cases
10. **Deploy** - agents automatically have access

### Next Steps

1. Copy this entire guide to your team
2. Create the directory structure
3. Implement manifest.ts with your 8 APIs
4. Implement executor.ts with permission checks
5. Implement service layer with userContext filtering
6. Create database tables (user_permissions, audit_logs)
7. Set up Redis
8. Test permission enforcement
9. Register in builtin-tools
10. Deploy and monitor audit logs

**You now have a secure, scalable, production-ready Workforce Skill! 🚀**
