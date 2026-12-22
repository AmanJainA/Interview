# Interview Portal

**A simple online platform to conduct, manage, and review candidate assessments.**

The Interview Portal helps an organisation run its interview tests in one place. Instead of managing candidate details, question papers, answer sheets, scores, and reports separately, the platform brings these activities together in a single web application.

Candidates can create an account, read the instructions, take an online test, and submit their answers. Administrators can manage candidates and questions, monitor assessment activity, and review the results.

In short, the project is designed to make the assessment process **more organised, easier to manage, and quicker to evaluate.**

## Why was this project created?

A typical assessment process involves several steps: collecting candidate information, preparing questions, conducting tests, checking answers, preparing results, and maintaining records.

When these steps are handled manually or through separate tools, the process can become time-consuming and difficult to track.

The Interview Portal brings these steps into one place. It provides a consistent way to conduct assessments and gives administrators a central view of candidates, test attempts, and results.

## Who uses the application?

The application has two main user areas.

<details>
<summary><strong>1. Candidate – Taking an assessment</strong></summary>

Candidates use the portal to:

- Register and sign in.
- View the organisation's information and assessment instructions.
- Start an assigned multiple-choice assessment.
- Read questions and select from the available answer options.
- Move between questions during the test.
- Submit their answers when they finish.
- Have their assessment submitted automatically when the timer runs out.

The application saves selected answers during the assessment, helping preserve progress if the candidate leaves or refreshes the page.
</details>

<details>
<summary><strong>2. Administrator – Managing the assessment process</strong></summary>

Administrators use the portal to:

- View an overview of candidates and assessment activity.
- Manage candidate records.
- Add, update, and remove questions from the question bank.
- Organise questions by assessment type.
- Set assessment-related information and duration.
- Update the organisation information and instructions shown to candidates.
- Monitor candidate activity and assessment attempts.
- View scores, percentages, and submitted answers.
- Export results in supported report formats.

This gives administrators one place to manage the assessment process, from preparing questions to reviewing the final results.
</details>

## How does it work?

The process follows a straightforward sequence:

<ol>
<li><strong>Registration:</strong> The candidate creates an account and provides the required details.</li>
<li><strong>Instructions:</strong> The candidate signs in and reads the organisation information and test instructions.</li>
<li><strong>Assessment:</strong> The candidate starts the test and answers the multiple-choice questions within the given time.</li>
<li><strong>Answer saving:</strong> Selected answers are saved as the candidate works through the test.</li>
<li><strong>Submission:</strong> The candidate submits the test, or it is submitted automatically when the time expires.</li>
<li><strong>Evaluation:</strong> The system checks objective answers and calculates the score and percentage.</li>
<li><strong>Result review:</strong> The administrator reviews candidate performance and can access the submitted answers.</li>
</ol>

## What can the platform do?

| Feature | What it means in everyday use |
|---|---|
| Candidate registration | Candidates can create their own portal accounts. |
| Online MCQ tests | Candidates can take multiple-choice tests through a browser. |
| Time limit | Each assessment can have a configured duration. |
| Automatic answer saving | Selected answers are stored while the candidate is taking the test. |
| Automatic submission | The test can be submitted when the timer reaches zero. |
| Question bank | Administrators can maintain and reuse assessment questions. |
| Candidate management | Administrators can view and manage candidate records. |
| Result calculation | Scores and percentages are calculated from submitted answers. |
| Answer review | Administrators can review the candidate's selected answers and the correct answers. |
| Activity visibility | Administrators can view available user and assessment activity information. |
| Report export | Results can be exported in supported formats such as Excel, PDF, and DOCX. |

## Application Screenshots

Screenshots help visitors see how the portal looks and how its main areas are organised. The following examples are planned for this section:

| Application area | Screenshot |
|---|---|
| Candidate dashboard | To be added |
| Online assessment | To be added |
| Administrator dashboard | To be added |
| Assessment results | To be added |

The screenshot folder contains a [guide for adding application screenshots](docs/screenshots/README.md). Please use sample information and hide personal or confidential candidate details before publishing screenshots.

## Technology used

The application uses the following technologies:

| Technology | What it is used for |
|---|---|
| React | Builds the pages and interactive parts of the application. |
| JavaScript | Handles application behaviour and user interactions. |
| Bootstrap | Helps create a responsive layout for different screen sizes. |
| Vite | Runs the development server and prepares the production build. |
| Supabase | Connects the application to its backend services. |
| PostgreSQL | Stores candidate information, questions, answers, and assessment results. |
| GitHub Pages | Hosts the published web application. |

## Project structure

The repository contains the actual application code as well as the database and project documentation.

```text
Interview/
├── docs/
│   ├── DATABASE.md          # Database and assessment workflow guide
│   └── screenshots/         # Screenshot instructions and images
├── src/
│   ├── components/          # Reusable application components
│   ├── context/             # Shared login and session information
│   └── pages/
│       ├── admin/           # Administrator pages
│       └── user/            # Candidate pages
├── supabase/
│   ├── migrations/          # Database updates
│   └── schema.sql           # Base database structure
├── .env.example             # Example configuration
├── package.json             # Project dependencies and commands
├── vite.config.js           # Vite configuration
└── README.md                # Project overview and setup guide
```

## Running the project locally

If you want to explore the code or run the application on your computer, follow these steps.

**You will need:** Node.js, npm, and a Supabase project.

1. Download the project:

   ```bash
   git clone https://github.com/AmanJainA/Interview.git
   cd Interview
   ```

2. Install the required packages:

   ```bash
   npm install
   ```

3. Create your local environment file:

   ```bash
   cp .env.example .env
   ```

4. Add your Supabase project URL and public anon key to `.env`:

   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```

5. Set up the database using `supabase/schema.sql` and the available migration files. Read the [Database Guide](docs/DATABASE.md) before setting up a new environment, as some database objects currently used by the application still need to be aligned with the checked-in SQL files.

6. Start the application:

   ```bash
   npm run dev
   ```

Vite will display the local address where you can open the application in your browser.

## Database and data management

The application uses a Supabase PostgreSQL database to store and manage the information needed for the assessment process. This includes candidate accounts, questions, assessment attempts, submitted answers, and organisation information.

For readers who want to understand how the data is organised, how the main tables relate to one another, and how an assessment is recorded, see the [Supabase Database Guide](docs/DATABASE.md).

## Development and deployment

The project uses two branches for separate purposes:

| Branch | Purpose |
|---|---|
| `main` | Contains the React application source code, database files, configuration, and documentation. |
| `gh-pages` | Contains the built version of the application that is published through GitHub Pages. |

Application changes and development work should be made on `main`. The production version is generated from the source and published to `gh-pages`.

## Where can this platform be used?

The Interview Portal can support different types of structured assessment, for example:

- Initial recruitment or candidate screening.
- Online aptitude and knowledge tests.
- Internal employee assessments.
- Training and learning evaluations.
- Department-specific or role-specific MCQ tests.

The question bank, assessment instructions, and test settings can be adapted to suit the organisation's assessment requirements.

## Further documentation

- [Database Guide – tables, relationships, and assessment workflow](docs/DATABASE.md)
- [Screenshot Guide – how to add application screenshots](docs/screenshots/README.md)
- [Project dependencies and scripts](package.json)
