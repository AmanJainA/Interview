# Interview Portal

A web-based interview and assessment management platform designed to conduct structured multiple-choice assessments, manage question banks, monitor candidate activity, and review assessment performance from a centralised administration panel.

The application brings the candidate assessment experience and administrative operations together in one place. It can be used for internal evaluations, recruitment screening, training assessments, knowledge checks, and other structured interview or examination workflows.

## Project Overview

The Interview Portal provides a common digital platform for two key user groups:

- **Candidates** can register, sign in, read assessment information and instructions, attempt available assessments, and submit their responses online.
- **Administrators** can manage candidate records, maintain MCQ question banks, configure assessment settings, publish company information and instructions, monitor activity, and review or export assessment results.

The portal is intended to make assessment administration more organised, reduce manual evaluation work, and provide a consistent process for conducting and reviewing assessments.

## Why This Project?

Interview and assessment processes often involve separate tools for candidate registration, question preparation, test delivery, response collection, evaluation, and result reporting. Managing these activities manually can create repetitive work, inconsistent records, delays in evaluation, and limited visibility into candidate activity.

This project addresses those requirements through a single web-based workflow.

### Key Objectives

- Digitise the candidate registration and assessment process.
- Provide a structured and reusable MCQ question bank.
- Conduct timed assessments through a browser-based interface.
- Automate response submission and objective-question evaluation.
- Maintain centralised candidate, attempt, and result records.
- Give administrators visibility into assessment participation and candidate activity.
- Support result review and data export for reporting and further analysis.
- Make assessment information, company details, and instructions accessible from the portal.

## Core Features

### Candidate Portal

- Candidate registration and login.
- Candidate profile information, including registration number, contact details, stream, and location.
- Dashboard access to assessment-related sections.
- Company information and assessment instructions.
- Timed MCQ assessment interface.
- Question navigation to revisit answered or unanswered questions.
- Response selection and assessment submission.
- Automatic submission when the assessment timer expires.
- Submission confirmation and attempt-status handling.

### Assessment Management

- Centralised MCQ question bank.
- Question creation, editing, and deletion by administrators.
- Four-option objective questions with a configured correct answer.
- Assessment-type-based question organisation.
- Configurable assessment duration.
- Question marks and ordering support.
- Question import support through spreadsheet templates.
- Storage of candidate responses and correctness information.

### Administration Panel

- Administrative dashboard with high-level assessment statistics.
- Candidate and user management.
- MCQ question-bank management.
- Assessment timer/settings management.
- Company information management.
- Assessment instruction management.
- Assessment results and attempt review.
- Candidate activity and tracking information.

### Results and Reporting

- Candidate-wise assessment results.
- Total questions, correct responses, score, percentage, and submission status.
- Result search and filtering.
- Question-level response review, including selected answers and correct answers.
- Export of assessment results in supported formats:
  - Excel
  - PDF
  - DOCX
- Question-bank template support for CSV and Excel workflows.

### Activity Monitoring

The application includes activity and session-tracking capabilities intended to help administrators understand portal usage and assessment participation. The available tracking information includes details such as username, email, IP address, visited page, browser, operating system, and online/offline status.

Assessment-related activity records also support visibility into candidate attempts and events such as tab switching. Tracking information should be interpreted in accordance with the organisation's privacy policy and applicable requirements.

## Application Workflow

1. **Candidate registration** – A candidate creates an account and provides the required registration and profile details.
2. **Login** – The candidate signs in to access the portal.
3. **Assessment information** – The candidate reviews company information and assessment instructions.
4. **Assessment attempt** – The candidate starts the assigned assessment and answers the available MCQs within the configured duration.
5. **Submission** – Responses are submitted by the candidate or automatically when the timer runs out.
6. **Evaluation** – Objective responses are evaluated against the configured correct answers.
7. **Result review** – Administrators review candidate-wise scores, percentages, responses, and attempt status.
8. **Reporting and monitoring** – Administrators export results and review relevant user and assessment activity.

## Technology Stack

The deployed application bundle indicates the following technologies:

| Layer | Technology | Purpose |
|---|---|---|
| Frontend framework | React 18 | Component-based user interface and application views |
| Build tooling | Vite | Frontend bundling and production asset generation |
| UI framework | Bootstrap 5 | Responsive layout, styling, and interface components |
| Programming language | JavaScript (ES modules) | Application logic and interactive behaviour |
| Backend platform | Supabase | Backend services and application data access |
| Database | Supabase / PostgreSQL | Storage of users, questions, attempts, answers, results, and related records |
| Authentication | Supabase Auth integration | User authentication and session handling |
| Backend operations | Supabase RPC / database functions | Operations such as registration, login, question management, and assessment administration |
| Hosting | GitHub Pages | Publication of the static frontend build |

**Note:** This technology summary is based on the deployed application files and bundled dependencies. The repository's default branch currently contains the published build; development scripts, exact dependency versions, environment-variable names, and local setup instructions should be documented from the source-code branch when it is available.

## Data and Functional Areas

The application bundle references the following major data areas:

- **Users** – Candidate profile and account information.
- **Questions** – MCQ question text, options, correct answer, assessment type, marks, and ordering.
- **Assessment attempts** – Candidate attempts, assessment type, duration, score, percentage, and submission status.
- **User answers** – Selected options and correctness against the question bank.
- **Sessions and activity** – User session status and portal activity/tracking events.
- **Assessment configuration** – Assessment duration and administrative settings.
- **Company information and instructions** – Content displayed to candidates before or during the assessment process.

These areas form the basis for candidate management, assessment delivery, evaluation, reporting, and administration.

## Project Scope and Future Potential

The current platform establishes the foundation for a centralised assessment-management system. Its scope can be extended as organisational requirements evolve.

Potential areas for future development include:

- Multiple assessment formats, including descriptive and scenario-based questions.
- Question randomisation and configurable question sets.
- Role-based access for different administrator and evaluator responsibilities.
- Multiple assessment rounds and configurable eligibility rules.
- Candidate comparison, topic-wise performance, and analytical dashboards.
- Advanced reporting with filters, charts, and scheduled exports.
- Email notifications for registration, assessment schedules, and results.
- Stronger assessment integrity controls and configurable monitoring policies.
- Audit logs and configurable data-retention controls.
- Accessibility and multilingual interface improvements.
- Automated deployment and a documented development environment.

These are possible extensions and should not be considered implemented features unless they are added to the application.

## Repository and Deployment

This repository's default branch is `gh-pages`, which contains the production-ready static frontend build published through GitHub Pages. The application entry point loads the compiled JavaScript and CSS assets from the `assets/` directory.

- **Repository:** [AmanJainA/Interview](https://github.com/AmanJainA/Interview)
- **Deployment:** GitHub Pages
- **Default branch:** `gh-pages`

Because this branch contains generated production assets rather than the complete development project, it does not currently provide a verified local development or build command. Keep source code, dependency manifests, and build configuration in a dedicated development branch if you want contributors to install, run, test, and build the application locally.

## Intended Use

The Interview Portal is suitable as a foundation for:

- Recruitment and preliminary candidate screening.
- Internal employee assessments.
- Training and learning evaluations.
- Technical or domain-specific MCQ tests.
- Organisational knowledge checks.
- Centralised assessment result management.

The exact assessment process, access rules, and data-handling practices should be configured according to the organisation's requirements.

## Contributing

For changes to the application, work from the development/source branch rather than editing generated production assets directly. Before proposing a change, document the affected feature, expected behaviour, and any database or Supabase changes required.

## License

No license is currently specified in this repository. Unless a license is added, reuse, modification, and redistribution are subject to the default copyright rules.
