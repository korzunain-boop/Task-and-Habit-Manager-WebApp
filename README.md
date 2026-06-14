# Task & Habit Manager

A full-stack web application for managing daily tasks and habits, with activity statistics and Google Calendar integration.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 21, Spring Boot, Spring Data JPA, Hibernate |
| Frontend | React, JavaScript, HTML, CSS |
| Database | PostgreSQL |
| Build | Maven |
| Integration | Google Calendar API |

## Features

- User registration and login
- Create, edit, and delete tasks
- Mark tasks as completed
- Add tasks to Google Calendar
- Track daily habits with streak calculation
- View habit completion history for the last 7 days
- Activity statistics dashboard
- Data filtering and pagination

## Architecture

Client–server architecture. The frontend communicates with the backend via HTTP REST API, with data exchanged in JSON format.

### Backend

Built with Spring Boot, divided into the following layers:

- **Controller** — handles incoming HTTP requests and exposes REST endpoints
- **Service** — contains business logic for tasks, habits, and statistics
- **Repository** — database communication via Spring Data JPA
- **Model** — JPA entities: `User`, `Task`, `Habit`, `HabitLog`
- **DTO** — transfers only the necessary data between backend and frontend

### Frontend

Built with React using `useState` and `useEffect` hooks. Backend communication is handled via `fetch()`. The UI is split into three main sections:

- **Tasks** — create, edit, delete, and filter tasks
- **Habits** — track daily habits and view streaks
- **Stats** — overview of user activity

### Database

PostgreSQL with four main tables:

| Table | Description |
|-------|-------------|
| `User` | User accounts |
| `Task` | Tasks belonging to a user |
| `Habit` | Habits belonging to a user |
| `HabitLog` | Daily habit completion history |

Relationships are implemented using JPA annotations (`@ManyToOne`, `@JoinColumn`).

## Getting Started

### Requirements

- Java 21
- Node.js
- PostgreSQL
- Maven

### Setup

1. Create a PostgreSQL database and configure the connection in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/your_db_name
spring.datasource.username=your_username
spring.datasource.password=your_password
```

2. Start the backend:

```bash
mvn spring-boot:run
```

3. Start the frontend:

```bash
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.  
The REST API runs at `http://localhost:8085`.

## Implementation Details

### Authentication

Users register and log in with an email address. Email format is validated on registration and must be unique in the database. After login, each user can only access their own data.

### Task Management

Each task has a name, optional description, and a completion status. Tasks can be filtered by status and browsed with pagination. Any task can be added to Google Calendar, which automatically creates an event with the task name and description.

### Habit Tracking

Users can log habit completion for any given day. The app calculates the current streak and the all-time best streak based on the `HabitLog` table. It also displays which days in the last 7 days the habit was completed.

### Statistics

The stats module uses a `StatsDTO` object to send only the required data to the frontend:

- Completed tasks vs total tasks
- Total number of habits
- Current longest active streak
- All-time best streak with habit name

### Data Validation

Email addresses are validated on registration. The system requires a valid email format and enforces uniqueness at the database level.

### Google Calendar Integration

Clicking the calendar button on a task opens a Google Calendar event creation window with the task name and description pre-filled and a default duration of one hour.

## Tested Functionality

- User registration and login
- Adding, editing, and deleting tasks
- Changing task completion status
- Adding and tracking habits
- Streak calculation correctness
- Statistics display
- Data filtering and pagination
- Google Calendar integration
- Email validation on registration

## Planned Improvements

- Task and habit reminders
- Full two-way Google Calendar sync via API
- Task due dates
- Task search
- Charts for statistics
- Password hashing
