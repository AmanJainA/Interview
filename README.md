# Interview Portal

A React-based candidate assessment and administration portal built with Supabase and PostgreSQL. The application supports candidate registration, timed multiple-choice assessments, question-bank administration, candidate activity visibility, and result reporting.

The project is maintained on the `main` branch, which contains the application source code, database schema, migrations, and development configuration. The production build is published separately through the `gh-pages` branch.

## Project at a Glance

| Area | What it provides |
|---|---|
| Candidate portal | Registration, login, company information, instructions, and assessment access |
| Online assessment | Timed MCQ test, question navigation, saved responses, and automatic submission |
| Administration | Candidate management, question bank, assessment settings, content management, and tracking |
| Results | Candidate-wise scores, percentages, answer review, and reporting exports |
| Backend | Supabase PostgreSQL database and application RPC functions |
| Deployment | Vite production build published to GitHub Pages |

## Application Screenshots

Screenshots are planned for the following key screens. The repository currently has a screenshot capture guide, but verified application screenshots have not yet been added.

| Screen | Screenshot |
|---|---|
| Candidate dashboard | To be added — `docs/screenshots/candidate-dashboard.png` |
| Assessment screen | To be added — `docs/screenshots/assessment-screen.png` |
| Admin dashboard | To be added — `docs/screenshots/admin-dashboard.png` |
| Results page | To be added — `docs/screenshots/results-page.png` |

See [Screenshot Capture Guide](docs/screenshots/README.md) for capture and privacy guidelines. Use sample data only; do not publish real candidate information.

## Core Features

### Candidate Portal

- Candidate registration and login.
- Candidate profile details, including stream, location, and registration-related information.
- Company introduction and assessment instructions.
- Timed MCQ assessment with four options per question.
- Previous/next navigation and direct question navigation.
- Responses saved to the database as candidates select answers.
- Automatic submission when the configured timer expires.
- Submission confirmation and attempt-status handling.

### Assessment and Question Management

- Centralised question bank with assessment-type grouping.
- Create, edit, and delete MCQ questions.
- Four answer options and a configured correct option.
- Marks and question ordering.
- CSV and Excel question import templates.
- Assessment duration configuration.

### Administration

- Dashboard with candidate and assessment summaries.
- Candidate/user management.
- Question-bank and assessment settings management.
- Company information and instructions management.
- Candidate activity and online/offline status views.
- Assessment attempt and result review.

### Results and Reporting

- Candidate-wise total questions, correct answers, score, percentage, and submission status.
- Search and filtering of results.
- Question-level review of selected and correct answers.
- Export support for Excel, PDF, and DOCX where available in the interface.

## Assessment Workflow

1. A candidate registers and signs in.
2. The candidate reviews company information and assessment instructions.
3. The portal loads the configured question set and assessment duration.
4. An assessment attempt is created or an existing in-progress attempt is resumed.
5. Each selected answer is saved against the candidate's attempt.
6. The candidate submits the assessment, or the timer triggers automatic submission.
7. The application calculates the score and percentage and updates the attempt status.
8. Administrators review results and relevant activity records.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, JavaScript (ES modules) |
| Build tool | Vite 5 |
| UI framework | Bootstrap 5 |
| Routing | React Router |
| Charts | Chart.js and react-chartjs-2 |
| Backend platform | Supabase |
| Database | PostgreSQL (custom `interview` schema) |
| Database access | Supabase JavaScript client and PostgreSQL RPC functions |
| Hosting | GitHub Pages |

Dependency ranges and scripts are maintained in [package.json](package.json) and [package-lock.json](package-lock.json).

## Repository Structure

```text
Interview/
├── docs/
│   ├── DATABASE.md
│   └── screenshots/
│       └── README.md
├── src/
│   ├── components/       # Shared UI and activity components
│   ├── context/          # Application authentication/session context
│   ├── pages/
│   │   ├── admin/        # Admin dashboard, results, users, tracking, settings
│   │   └── user/         # Candidate dashboard and assessment workflow
│   ├── App.jsx           # Application routes
│   ├── main.jsx          # React entry point
│   └── supabaseClient.js # Supabase client and interview-schema helpers
├── supabase/
│   ├── migrations/       # Versioned database changes
│   └── schema.sql        # Base database schema and policies
├── .env.example          # Required Vite environment variable names
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

The `main` branch is the development/source branch. The `gh-pages` branch is reserved for the generated production site; avoid editing compiled deployment assets directly.

## Getting Started

### Prerequisites

- Node.js and npm.
- A Supabase project.
- Access to the repository's source branch.

### 1. Clone the repository

```bash
git clone https://github.com/AmanJainA/Interview.git
cd Interview
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env
```

Set the following values in `.env` using your Supabase project settings:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

Do not commit your populated `.env` file. The repository includes `.gitignore` rules for local environment files.

### 4. Configure Supabase

1. Create a Supabase project.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. Apply the SQL migrations in `supabase/migrations/` in chronological order.
4. Add the `interview` schema to the Supabase Data API's exposed schemas.
5. Verify that the deployed database includes every table, column, policy, and function used by the current application.

**Important:** The checked-in base schema and current frontend are not fully aligned. The frontend references additional profile fields, assessment-duration fields, a `page_activity` table, and online/offline RPC functions that are not all defined in the checked-in SQL files. Review [Database Documentation](docs/DATABASE.md) and reconcile these gaps before setting up a fresh environment.

### 5. Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

### 6. Create a production build

```bash
npm run build
npm run preview
```

To publish the production build through the configured GitHub Pages workflow:

```bash
npm run deploy
```

The deploy script builds the application and publishes the generated `dist` directory to `gh-pages`. Confirm the deployment settings before publishing.

## Database Documentation

Database structure and workflow details are documented separately to keep the project README easy to navigate.

- [Supabase tables and relationships](docs/DATABASE.md#2-entity-relationships)
- [Table definitions and fields](docs/DATABASE.md#3-table-details)
- [Database RPC functions](docs/DATABASE.md#4-database-functions-rpc)
- [Candidate assessment workflow](docs/DATABASE.md#5-assessment-workflow)
- [Local database setup](docs/DATABASE.md#6-local-supabase-setup)
- [Security and deployment considerations](docs/DATABASE.md#7-security-and-deployment-considerations)

## Security Notes

The current application implements its own database-backed login flow and browser-side session handling; it does not use Supabase Auth for candidate identity. The SQL file also contains permissive Row Level Security policies. Frontend route protection alone is not database security.

Do not use this setup with real candidate or confidential data until database access policies and privileged operations have been reviewed and restricted appropriately. See the [database security notes](docs/DATABASE.md#7-security-and-deployment-considerations).

## Branch and Deployment Model

| Branch | Responsibility |
|---|---|
| `main` | React source code, development configuration, database schema, migrations, and documentation |
| `gh-pages` | Compiled static production build served by GitHub Pages |

Make application and documentation changes on `main`. Publish to `gh-pages` only through the build/deployment process so the production branch remains aligned with the source.

## Project Scope

The portal provides a foundation for recruitment screening, internal evaluations, training assessments, and other structured MCQ-based workflows. Potential future enhancements include additional assessment formats, configurable assessment rounds, deeper performance analytics, role-specific administrative permissions, and stronger server-side assessment integrity controls.
