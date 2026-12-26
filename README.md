# HUDDLE – ServiceNow Co-Innovation

### One Case. Every Team. One Resolution.

HUDDLE is a collaborative case and task management platform designed to streamline coordination between multiple university support departments. It provides a centralized workspace where teams can manage student support cases, assign tasks, track dependencies, exchange updates, and monitor resolution progress.

The platform aims to eliminate fragmented communication and improve transparency by bringing all stakeholders together around a shared case workflow.

**Live Demo:** [HUDDLE Application]([https://servicenow-co-innovation.vercel.app/](https://huddle-servicenow-co-innovation.vercel.app])
---

## Problem Statement

University support requests often involve multiple departments, such as Financial Aid, Academic Affairs, IT Support, and Student Wellbeing.

When departments operate independently, resolving a single request can become complicated due to:

- Fragmented communication between departments.
- Delays caused by pending information and approvals.
- Lack of clarity regarding task ownership.
- Difficulty tracking overall case progress.
- Limited visibility into unresolved dependencies.

HUDDLE addresses these challenges through a unified case management and collaboration platform.

## Key Features

### 1. Centralized Case Management
- Create and manage student support cases.
- Track case status, priority, and assigned departments.
- View detailed case information.
- Monitor case progress and activity.

### 2. Task Management
- Break cases into manageable tasks.
- Track task completion and progress.
- Maintain task-specific checklists.
- Record updates and progress notes.

### 3. Cross-Department Dependencies
- Track pending requirements between departments.
- Identify blockers affecting task progress.
- Monitor outstanding dependencies.
- Improve coordination between participating teams.

### 4. Collaborative Communication
- Facilitate communication between departments.
- Maintain case-related conversations.
- Keep updates associated with the relevant case.

### 5. Request Management
- Review incoming student support requests.
- Manage request priorities and department assignments.
- Convert accepted requests into trackable cases.

### 6. AI-Assisted Case Briefing
- Generate concise case summaries.
- Highlight completed and pending activities.
- Identify outstanding blockers.
- Provide suggested follow-up actions.

### 7. Analytics Dashboard
- Monitor case distribution.
- View case statuses and progress.
- Provide an overview of operational activities.

### 8. Administrative Views
- Department-level operational dashboards.
- University-level administrative overview.
- Role-specific application interfaces.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript (ES6+) | Application logic |
| Vite | Development server and build tool |
| React Router DOM | Client-side routing |
| React Context API | Global state management |
| React Hooks | Component state and lifecycle logic |
| Tailwind CSS | UI styling |
| Lucide React | Icons |
| Vercel | Deployment |

## Project Structure
## Project Structure

```text
HUDDLE/
│
├── src/
│   ├── App.jsx                 # Main application and routing
│   ├── AuthPage.jsx            # Sign-in and sign-up interface
│   ├── auth.jsx                # Authentication context
│   ├── layout.jsx              # Sidebar and navigation layout
│   ├── components.jsx          # Reusable UI components
│   ├── pages.jsx               # Dashboard, cases, tasks and other pages
│   ├── AdminOverview.jsx       # University administration overview
│   ├── store.jsx               # Global application state
│   ├── data.js                 # Initial application data
│   ├── ai.js                   # AI briefing logic
│   ├── main.jsx                # Application entry point
│   └── index.css               # Global styles
│
├── index.html                  # HTML entry point
├── package.json                # Dependencies and scripts
├── package-lock.json           # Dependency lock file
├── vite.config.js              # Vite configuration
├── tailwind.config.js          # Tailwind configuration
├── postcss.config.js           # PostCSS configuration
└── README.md
```

## Application Workflow

1. **Authentication:** Users access the application through the authentication interface.
2. **Request Management:** Incoming support requests are reviewed and accepted.
3. **Case Creation:** Accepted requests become centralized cases.
4. **Task Assignment:** Cases are divided into actionable tasks.
5. **Department Collaboration:** Multiple departments coordinate their responsibilities.
6. **Dependency Tracking:** Pending requirements and blockers are monitored.
7. **Progress Updates:** Teams update tasks and communicate through the platform.
8. **Case Monitoring:** Dashboards provide visibility into case progress and operational activities.

## Getting Started

### Prerequisites

- Node.js (v18 or later recommended)
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ShreyaM5/HUDDLE-SERVICENOW-CO-INNOVATION.git
```

### 2. Navigate to the project directory

```bash
cd HUDDLE-SERVICENOW-CO-INNOVATION
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

## Deployment

HUDDLE is deployed using Vercel.

The application can be deployed by connecting the GitHub repository to Vercel and configuring the following settings:

| Configuration | Value |
|---|---|
| Framework Preset | Vite |
| Root Directory | `./` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

Vercel automatically builds and deploys the application when changes are pushed to the connected GitHub branch.

## Current Implementation

The current version demonstrates the frontend workflows and application interactions using React-based state management and locally initialized data.

The AI-assisted briefing functionality currently uses local mock logic rather than a live external AI API integration.

The prototype can be extended with persistent backend storage, real-time synchronization, and production-grade authentication.

## Future Enhancements

- Backend integration and persistent database storage.
- Real-time updates across multiple departments.
- Secure authentication and server-side authorization.
- Integration with ServiceNow APIs and workflows.
- Live AI integration for intelligent case summarization.
- Automated notifications and escalation workflows.
- Advanced analytics and reporting.
- Audit trails and improved data security.

---

## Project Vision

HUDDLE aims to transform fragmented support processes into a coordinated and transparent workflow by connecting departments, organizing responsibilities, and making case progress visible.

**One Case. Every Team. One Resolution.**
