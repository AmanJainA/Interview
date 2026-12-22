# Supabase Database Documentation

This document describes the database objects defined in `supabase/schema.sql`, the migration currently present in `supabase/migrations/`, and the database operations used by the React application.

> **Schema alignment note:** The checked-in SQL and the current frontend are not fully aligned. The frontend references additional profile fields, assessment settings, activity records, and online/offline RPC functions that are not defined in the checked-in schema and migration files. The differences are listed below. Do not treat this document as a complete production deployment script until those gaps are resolved.

## 1. Database Overview

The application uses Supabase as its hosted PostgreSQL platform. Application tables and functions are placed in the custom `interview` schema and accessed through the Supabase JavaScript client.

The base schema currently defines these tables:

| Table | Purpose |
|---|---|
| `interview.users` | Candidate and administrator profile records, including the password hash used by the custom login flow. |
| `interview.company_info` | Company introduction and assessment instructions. The design enforces a single row with `id = 1`. |
| `interview.questions` | MCQ question bank, four options, correct option, assessment type, marks, and display order. |
| `interview.assessment_attempts` | One candidate's attempt metadata, status, score, and submission details. |
| `interview.user_answers` | The selected option and correctness result for each question in an attempt. |

## 2. Entity Relationships

The main assessment data model is:

```mermaid
erDiagram
    USERS ||--o{ ASSESSMENT_ATTEMPTS : starts
    ASSESSMENT_ATTEMPTS ||--o{ USER_ANSWERS : contains
    QUESTIONS ||--o{ USER_ANSWERS : answered_in

    USERS {
        uuid id PK
        text name
        text email UK
        text usertype
        timestamptz created_date
    }
    COMPANY_INFO {
        int id PK
        text about
        text instructions
    }
    QUESTIONS {
        uuid id PK
        text assessment_type
        text question_text
        text correct_option
        numeric marks
        int sort_order
    }
    ASSESSMENT_ATTEMPTS {
        uuid id PK
        uuid user_id FK
        text assessment_type
        text status
        numeric score
        numeric percentage
        timestamptz started_at
        timestamptz submitted_at
    }
    USER_ANSWERS {
        uuid id PK
        uuid attempt_id FK
        uuid question_id FK
        text selected_option
        boolean is_correct
        timestamptz answered_at
    }
```

### Relationship details

- A user can have multiple assessment attempts.
- Each assessment attempt belongs to one user.
- An attempt can contain multiple answer records.
- Each answer references one question and one assessment attempt.
- A unique constraint on `(attempt_id, question_id)` prevents duplicate answer rows for the same question within one attempt.
- Deleting a user cascades to their attempts; deleting an attempt cascades to its answers. Deleting a question also cascades to answer records referencing that question.
- `company_info` is a singleton configuration record and is not linked by a foreign key to the assessment tables.

## 3. Table Details

### `interview.users`

Stores the candidate and administrator profile.

| Column | Description |
|---|---|
| `id` | UUID primary key. |
| `name` | User's name. |
| `email` | Unique email address. |
| `password` | Password hash generated with PostgreSQL `crypt()` and bcrypt salt. |
| `stream` | Candidate's stream or discipline. |
| `location` | Candidate's location. |
| `usertype` | Account role: `user` or `admin`. |
| `created_date` | Account creation timestamp. |

The current React code also reads or submits `registration_no`, `contact_number`, `gender`, `father_name`, and `last_active_at`. These fields are not present in the checked-in `CREATE TABLE interview.users` definition and need a matching migration before a fresh database can support those screens.

### `interview.company_info`

Stores the company information and instructions shown to candidates.

| Column | Description |
|---|---|
| `id` | Integer primary key constrained to the value `1`. |
| `about` | Company introduction content. |
| `instructions` | Candidate assessment instructions. |

The assessment screen also reads `duration_minutes` from this table. That column is not defined in the checked-in base schema.

### `interview.questions`

Stores the MCQ question bank.

| Column | Description |
|---|---|
| `id` | UUID primary key. |
| `assessment_type` | Assessment grouping; defaults to `general`. |
| `question_text` | Question statement. |
| `option_a` – `option_d` | Four answer choices. |
| `correct_option` | Correct choice: `A`, `B`, `C`, or `D`. |
| `marks` | Marks assigned to the question. |
| `sort_order` | Display order. |
| `created_at` | Creation timestamp. |

### `interview.assessment_attempts`

Stores each candidate's assessment attempt.

| Column | Description |
|---|---|
| `id` | UUID primary key. |
| `user_id` | Foreign key to `interview.users.id`. |
| `assessment_type` | Assessment category. |
| `total_questions` | Number of questions in the attempt. |
| `correct_count` | Number of correct answers. |
| `score` / `max_score` | Obtained and maximum marks. |
| `percentage` | Calculated percentage score. |
| `status` | `in_progress` or `submitted`. |
| `started_at` / `submitted_at` | Attempt start and submission timestamps. |

The frontend also writes and reads `duration_minutes` on this table. This column is not present in the checked-in base table definition.

A partial unique index permits only one `in_progress` attempt per user and assessment type.

### `interview.user_answers`

Stores a candidate's answer to a question within an attempt.

| Column | Description |
|---|---|
| `id` | UUID primary key. |
| `attempt_id` | Foreign key to `interview.assessment_attempts.id`. |
| `question_id` | Foreign key to `interview.questions.id`. |
| `selected_option` | Selected choice: `A`, `B`, `C`, or `D`. |
| `is_correct` | Whether the selected option is correct. |
| `answered_at` | Answer timestamp. |

The unique constraint on `(attempt_id, question_id)` supports answer upserts when a candidate changes an answer.

## 4. Database Functions (RPC)

The checked-in base schema defines these application RPC functions:

| Function | Purpose |
|---|---|
| `interview.register_user(...)` | Checks for an existing email, hashes the supplied password, creates a candidate account, and returns profile fields without returning the password hash. |
| `interview.login_user(p_email, p_password)` | Verifies the email and password using PostgreSQL `crypt()` and returns the matching profile. |

The frontend also calls the following functions, but their definitions are not present in the checked-in schema or migration files at the time of writing:

- `interview.set_user_online(p_user_id)`
- `interview.set_user_offline(p_user_id)`

Add and version the missing function definitions in `supabase/migrations/` so a new environment can be set up consistently.

The migration `20261021000100_restore_interview_login_user_rpc.sql` recreates the login RPC with the expanded profile fields. Keep the migration and the base schema in sync.

## 5. Assessment Workflow

1. **Registration:** The React application calls `register_user`. The database checks the email and stores a bcrypt password hash.
2. **Login:** The application calls `login_user`. On success, the frontend stores the returned user ID in its browser session storage mechanism.
3. **Load assessment:** The app reads the question bank for the configured assessment type and loads the assessment duration.
4. **Create or resume attempt:** The app checks for an existing in-progress attempt. If none exists, it inserts a new row in `assessment_attempts`.
5. **Save responses:** Each selected option is upserted into `user_answers`, so a changed response updates the existing row for that question and attempt.
6. **Submit:** The app calculates the correct count, score, and percentage, then updates the attempt status and submission timestamp. The timer can trigger automatic submission.
7. **Review:** The administration screens read attempt and answer records to display candidate results and answer-level details.

## 6. Local Supabase Setup

1. Create a Supabase project.
2. Open the SQL Editor and run `supabase/schema.sql`.
3. Apply the migration files in `supabase/migrations/` in chronological order, or use the Supabase CLI migration workflow.
4. Add the `interview` schema to the Supabase Data API's exposed schemas.
5. Configure the project's frontend URL and public anon key as local Vite environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
6. Verify the database schema against the current frontend before testing registration, assessment, activity tracking, and administration.

Never commit a populated `.env` file. Keep local credentials in an ignored environment file and provide only placeholder variable names in an example file.

## 7. Security and Deployment Considerations

**The current SQL policies require a security review before production use.** The checked-in policies use broad `USING (true)` / `WITH CHECK (true)` conditions for several tables and grant access to the `anon` role. The schema comments also explain that the application uses a custom local-storage session rather than Supabase Auth, so PostgreSQL cannot use `auth.uid()` to identify the logged-in candidate.

As a result, frontend route guards and a locally stored user ID must not be treated as database authorization. A user can potentially call the Data API directly. In particular, unrestricted access to the users, questions, attempts, and answer tables can expose or alter data outside the intended application flow.

Before using real candidate data:

- Replace permissive policies with server-verifiable authorization.
- Prefer Supabase Auth and policies based on `auth.uid()`, or move privileged operations behind trusted server-side functions.
- Ensure candidates can only access their own profile, attempts, and answers.
- Restrict question-answer keys and administrative operations to trusted roles.
- Review the default admin account and remove or rotate any default credentials.
- Avoid storing secrets in frontend environment variables; Vite variables prefixed with `VITE_` are bundled into the client application.
- Add and test migrations for every column, table, index, policy, and function required by the current frontend.

This document describes the checked-in implementation; it is not a security certification or a substitute for reviewing the live Supabase project's policies.
