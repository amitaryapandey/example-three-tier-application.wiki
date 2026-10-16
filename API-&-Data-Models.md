<!-- forge-wiki -->
# API & Data Models

## Core API Routes

All routes are defined in `src/api/index.js`.

### Task Management

- **GET `/health`**
  - Request: none
  - Response: `{ "status": "ok" }` (200)

- **GET `/tasks`**
  - Request: none
  - Response: Array of task objects, ordered by `created_at` ASC (200)
    ```json
    [{ "id": 1, "title": "...", "completed": false, "created_at": "..." }]
    ```

- **POST `/tasks`**
  - Request: `{ "title": "string" }` (required, non-empty)
  - Response: Created task object (201)
    ```json
    { "id": 1, "title": "...", "completed": false, "created_at": "..." }
    ```
  - Error: `{ "error": "title is required" }` (400) if title is missing or invalid

- **PATCH `/tasks/:id`**
  - Request: `{ "completed": boolean }` and/or `{ "title": "string" }` (optional)
  - Response: Updated task object (200)
  - Error: `{ "error": "Not found" }` (404) if task ID does not exist

### Student Dashboard

- **GET `/students`**
  - Request: none
  - Response: Array of student objects, ordered by name ASC (200)
    ```json
    [{ "id": 1, "name": "...", "email": "...", "student_id": "...", "major": "...", "year": 3, "gpa": 3.85, "created_at": "..." }]
    ```

- **GET `/students/:id`**
  - Request: none
  - Response: Single student object (200)
    ```json
    { "id": 1, "name": "...", "email": "...", "student_id": "...", "major": "...", "year": 3, "gpa": 3.85, "created_at": "..." }
    ```
  - Error: `{ "error": "Student not found" }` (404) if student ID does not exist

- **GET `/students/:id/dashboard`**
  - Request: none
  - Response: Complete dashboard data (200)
    ```json
    {
      "student": { "id": 1, "name": "...", "email": "...", "student_id": "...", "major": "...", "year": 3, "gpa": 3.85, "created_at": "..." },
      "courses": [{ "id": 1, "code": "...", "name": "...", "credits": 3, "instructor": "...", "semester": "...", "grade": "A", "status": "enrolled", "enrolled_at": "..." }],
      "assignments": [{ "id": 1, "course_id": 1, "title": "...", "description": "...", "due_date": "...", "max_points": 100, "course_code": "...", "course_name": "...", "points_earned": 95, "submitted_at": "...", "submission_status": "graded" }],
      "statistics": {
        "totalCourses": 2,
        "totalAssignments": 5,
        "submittedAssignments": 4,
        "gradedAssignments": 3,
        "averageScore": "92.5"
      },
      "upcomingAssignments": [{ "id": 2, "course_id": 1, "title": "...", "description": "...", "due_date": "...", "max_points": 100, "course_code": "...", "course_name": "...", "points_earned": null, "submitted_at": null, "submission_status": null }]
    }
    ```
  - Error: `{ "error": "Student not found" }` (404) if student ID does not exist
  - Error: `{ "error": "Internal server error" }` (500) on database errors

- **GET `/courses`**
  - Request: none
  - Response: Array of course objects, ordered by code ASC (200)
    ```json
    [{ "id": 1, "code": "CS101", "name": "...", "credits": 3, "instructor": "...", "semester": "...", "created_at": "..." }]
    ```

- **GET `/assignments`**
  - Request: none
  - Response: Array of assignment objects with course info, ordered by due_date ASC (200)
    ```json
    [{ "id": 1, "course_id": 1, "title": "...", "description": "...", "due_date": "...", "max_points": 100, "created_at": "...", "course_code": "CS101", "course_name": "..." }]
    ```

- **POST `/submissions`**
  - Request: `{ "assignment_id": number, "student_id": number }` (both required)
  - Response: Created submission object (201)
    ```json
    { "id": 1, "assignment_id": 1, "student_id": 1, "points_earned": null, "submitted_at": "...", "status": "submitted" }
    ```
  - Error: `{ "error": "assignment_id and student_id are required" }` (400) if missing
  - Error: `{ "error": "Assignment already submitted" }` (400) if duplicate submission

The API is internal to the Docker network and not exposed to the host (`docker-compose.yml` uses `expose: ["3001"]` without `ports`).

## Database Tables & Unique Constraints

Defined in `src/db/migrations/`.

- **`users`** (`1718500000000_initial-schema.js`):
  - `id`: serial, primary key
  - `email`: varchar(255), not null, unique
  - `created_at`: timestamp, not null, default now()
  - **Unique constraint**: `email` column

- **`tasks`** (`1718500001000_create-tasks.js`):
  - `id`: serial, primary key
  - `title`: varchar(500), not null
  - `completed`: boolean, not null, default false
  - `created_at`: timestamp, not null, default now()
  - **No unique constraints** beyond the primary key

- **`students`** (`1718500002000_create-students.js`):
  - `id`: serial, primary key
  - `name`: varchar(255), not null
  - `email`: varchar(255), not null, unique
  - `student_id`: varchar(50), not null, unique
  - `major`: varchar(100), not null
  - `year`: integer, not null
  - `gpa`: decimal(3,2), nullable
  - `created_at`: timestamp, not null, default now()
  - **Unique constraints**: `email`, `student_id`

- **`courses`** (`1718500002000_create-students.js`):
  - `id`: serial, primary key
  - `code`: varchar(20), not null, unique
  - `name`: varchar(255), not null
  - `credits`: integer, not null
  - `instructor`: varchar(255), not null
  - `semester`: varchar(50), not null
  - `created_at`: timestamp, not null, default now()
  - **Unique constraint**: `code`

- **`enrollments`** (`1718500002000_create-students.js`):
  - `id`: serial, primary key
  - `student_id`: integer, not null, foreign key → students(id), cascade delete
  - `course_id`: integer, not null, foreign key → courses(id), cascade delete
  - `grade`: varchar(2), nullable
  - `status`: varchar(20), not null, default 'enrolled'
  - `enrolled_at`: timestamp, not null, default now()
  - **Unique constraint**: `(student_id, course_id)` pair

- **`assignments`** (`1718500002000_create-students.js`):
  - `id`: serial, primary key
  - `course_id`: integer, not null, foreign key → courses(id), cascade delete
  - `title`: varchar(255), not null
  - `description`: text, nullable
  - `due_date`: timestamp, not null
  - `max_points`: integer, not null
  - `created_at`: timestamp, not null, default now()

- **`submissions`** (`1718500002000_create-students.js`):
  - `id`: serial, primary key
  - `assignment_id`: integer, not null, foreign key → assignments(id), cascade delete
  - `student_id`: integer, not null, foreign key → students(id), cascade delete
  - `points_earned`: integer, nullable
  - `submitted_at`: timestamp, not null, default now()
  - `status`: varchar(20), not null, default 'submitted'
  - **Unique constraint**: `(student_id, assignment_id)` pair

The `users` table is created but unused by the API. The student dashboard uses a relational schema with foreign keys connecting students, courses, enrollments, assignments, and submissions.

## TypeScript Types

Defined in `src/web/app/actions.ts`:

- **`Task`**: `{ id, title, completed, created_at }`
- **`Student`**: `{ id, name, email, student_id, major, year, gpa, created_at }`
- **`Course`**: `{ id, code, name, credits, instructor, semester, grade?, status?, enrolled_at? }`
- **`Assignment`**: `{ id, course_id, title, description, due_date, max_points, course_code, course_name, points_earned, submitted_at, submission_status }`
- **`DashboardData`**: `{ student, courses, assignments, statistics, upcomingAssignments }`

Server actions: `getTasks()`, `createTask()`, `toggleTask()`, `getStudents()`, `getStudentDashboard(studentId)`, `submitAssignment(assignmentId, studentId)`

---
_Synced from Forge Wiki: `api-contracts` v4, last updated by agent (PR #6). Edit it in Forge; changes made here are overwritten._
