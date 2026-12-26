# HUDDLE – ServiceNow Co-Innovation

### One case. Every team. One resolution.

HUDDLE is a collaborative case and task management platform designed to streamline coordination between multiple university support departments. It brings teams together around a single student case, enabling them to track tasks, manage dependencies, exchange updates, and monitor progress through a unified workspace.

Instead of departments working in isolation, HUDDLE provides a shared view of the case lifecycle, helping teams coordinate their efforts and work towards faster, more transparent resolutions.

**Live Demo:** https://servicenow-co-innovation.vercel.app/

---

## Problem Statement

University support requests often require collaboration between multiple departments, such as Financial Aid, Academic Services, Accommodation, and Student Wellbeing.

When these departments operate independently, several challenges can arise:

- Fragmented communication between departments.
- Delays caused by pending information or approvals.
- Difficulty tracking responsibilities and task ownership.
- Limited visibility into the overall progress of a case.
- Lack of a centralized view of unresolved dependencies.

HUDDLE addresses these challenges by providing a centralized platform where departments can collaborate, track responsibilities, and manage the complete case resolution process.

## Key Features

### 1. Centralized Case Management
- Create and manage student support cases.
- View case details, priorities, statuses, and assigned teams.
- Track case progress through different stages.
- Maintain an activity timeline for case updates.

### 2. Task Management
- Organize work into individual tasks.
- Track task status and completion.
- Maintain task-specific checklists.
- Add progress notes and updates.
- Connect tasks to their corresponding cases.

### 3. Cross-Department Dependencies
- Identify tasks waiting on other departments or students.
- Track pending requirements and blockers.
- Send reminders for outstanding dependencies.
- Resolve dependencies and update related task and case statuses.

### 4. Collaborative Communication
- Maintain conversations between departments.
- Keep communication associated with relevant cases.
- Provide a shared context for ongoing work.

### 5. Request Management
- Review incoming student support requests.
- View suggested departments and request priorities.
- Accept requests and convert them into trackable cases.

### 6. AI-Assisted Case Briefing
- Generate concise case summaries.
- Identify completed, active, and pending departments.
- Highlight outstanding blockers.
- Suggest the next follow-up action.

*Note: The current implementation uses local mock logic for AI-generated briefings. It does not currently make live calls to an external AI model.*

### 7. Analytics Dashboard
- View case distribution across departments.
- Monitor case statuses.
- Visualize resolution-related metrics.

### 8. Role-Based Views
- Department Admin interface for operational case and task management.
- University Admin interface for a broader administrative overview.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| JavaScript (ES6+) | Application logic |
| React Router | Client-side navigation |
| React Context API | Shared application state |
| React Hooks | State and component logic |
| Tailwind CSS | Responsive UI styling |
| Lucide React | Interface icons |
| Vercel | Application deployment |

## Application Architecture

HUDDLE follows a component-based frontend architecture.

```text
HUDDLE
│
├── App.jsx
│   └── Application routing and page rendering
│
├── AuthPage.jsx
│   └── Sign-in and sign-up interface
│
├── auth.jsx
│   └── Authentication context
│
├── layout.jsx
│   └── Sidebar and top navigation
│
├── components.jsx
│   └── Reusable UI components
│
├── pages.jsx
│   └── Dashboard, cases, tasks,
│       dependencies, messages and analytics
│
├── AdminOverview.jsx
│   └── University administration view
│
├── store.jsx
│   └── Shared application state and
│       case/task-related operations
│
├── data.js
│   └── Initial mock application data
│
├── ai.js
│   └── Local AI briefing logic
│
├── main.jsx
│   └── Application entry point
│
└── index.css
    └── Global styling
```

## How It Works

1. **Authentication:** Users enter through the sign-in or sign-up interface and access the appropriate administrative view.
2. **Case Creation:** Incoming support requests can be accepted and converted into cases.
3. **Department Coordination:** Relevant departments participate in resolving the case.
4. **Task Assignment:** Work is organized into tasks with checklists, statuses, and updates.
5. **Dependency Tracking:** The platform identifies pending requirements that prevent teams from progressing.
6. **Collaboration:** Departments exchange messages and record case activities.
7. **Resolution:** Tasks and dependencies are updated as work progresses, providing visibility into the overall case lifecycle.
8. **Monitoring:** Dashboards and analytics provide an overview of operational progress.

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/ShreyaM5/HUDDLE-SERVICENOW-CO-INNOVATION.git
```

Navigate to the project directory:

```bash
cd HUDDLE-SERVICENOW-CO-INNOVATION
```

Install the project dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

**Note:** The repository currently contains the application source files. Ensure the corresponding `package.json`, build configuration, and dependencies are available before running the commands above.

## Current Implementation

HUDDLE is currently a frontend prototype using locally initialized mock data and React-based state management.

The application demonstrates the core workflows of:

- Case and task management.
- Cross-department coordination.
- Dependency tracking.
- Collaborative messaging.
- Administrative dashboards.
- AI-assisted case summaries.

The current prototype does not represent a production deployment with persistent backend storage or live multi-user synchronization.

## Future Enhancements

Potential improvements for a production-ready version include:

- Integration with a backend service and persistent database.
- Real-time updates across departments.
- Secure authentication and server-side role-based authorization.
- Integration with ServiceNow APIs and workflows.
- Live AI integration for case summarization and intelligent recommendations.
- Automated notifications and escalation mechanisms.
- Advanced analytics and reporting.
- Audit logs and improved data security.

## Project Objective

HUDDLE aims to simplify complex, multi-department support workflows by bringing case management, task coordination, communication, and dependency tracking into one centralized platform.

**One case. Every team. One resolution.**
