# Setwise

Setwise is a workout tracking web app built with Flask and PostgreSQL. You can log gym sessions set by set, as they happen or after the fact, and look back over your training history.

> **Status: work in progress.** The core workout logging flow works. Social features and workout stats are planned (see [Roadmap](#roadmap)).

## Features

### Accounts
- Sign up with a username, email and password. Passwords are hashed with bcrypt.
- Log in and log out with session-based authentication.
- Workout pages require you to be logged in, and you can only view or change your own workouts.

### Workouts
- **Start a live workout** from the dashboard. Only one workout can be in progress at a time.
- **Log a past workout** by entering its start and end times and optional notes.
- **Add sets**: pick a muscle group, choose an exercise, then enter reps and an optional weight (kg). Set numbers are assigned per exercise automatically.
- **Edit or delete sets**. When you delete a set, the remaining sets for that exercise are renumbered.
- **Finish a workout** to record its end time. A finished workout can't take any more sets.
- **Delete a workout** along with all its sets.

### Dashboard and history
- The dashboard shows any workout in progress and your three most recent completed workouts.
- The workout history page lists every completed workout with its total sets and number of exercises.

### Exercise library
123 preset exercises are seeded, grouped by muscle group: Chest, Shoulders, Arms, Back, Legs, Glutes, Abs and Calves.

## Tech stack

- **Backend:** Python, Flask 3, Flask-Bcrypt
- **Database:** PostgreSQL, accessed through psycopg 3 (raw SQL with the repository pattern)
- **Frontend:** Jinja2 templates and plain CSS
- **Testing:** pytest, Playwright (end-to-end), pytest-xprocess

## Project structure

```
setwise/
├── app.py                  # Flask app and all routes
├── login_required.py       # Decorator that protects routes needing a logged-in user
├── lib/
│   ├── database_connection.py   # psycopg wrapper (dev and test databases)
│   ├── user.py / user_repository.py
│   ├── workout.py / workout_repository.py
│   ├── workout_set.py / workout_set_repository.py
│   └── exercise.py / exercise_repository.py
├── seeds/
│   ├── schema.sql          # Table definitions (drops and recreates all tables)
│   └── exercises_data.sql  # Preset exercise library
├── templates/              # Jinja2 HTML templates
├── static/style.css
└── tests/
    ├── conftest.py         # db_connection and web_client fixtures
    ├── repositories/       # Repository unit tests
    ├── routes/             # Route tests (auth and workouts)
    └── e2e/                # Playwright browser tests
```

## Data model

| Table          | Purpose                                                          |
| -------------- | ---------------------------------------------------------------- |
| `users`        | Username, email (both unique) and hashed password                |
| `exercises`    | Exercise name and muscle group                                   |
| `workouts`     | Belongs to a user. Has `started_at`, `ended_at` (null while in progress) and notes |
| `workout_sets` | Belongs to a workout and an exercise. Has set number, reps and optional weight. Deleted along with its workout |

## Getting started

### Prerequisites
- Python 3
- PostgreSQL running locally

### Setup

```bash
# Clone and enter the project
git clone https://github.com/valsherdev/setwise-app.git
cd setwise-app

# Create and activate a virtual environment
python3 -m venv setwise-venv
source setwise-venv/bin/activate

# Install dependencies
pip install -r requirements.txt
playwright install   # browsers for the end-to-end tests

# Create the development and test databases
createdb setwise-db
createdb setwise-db_test

# Create the tables and load the exercise library
psql -d setwise-db -f seeds/schema.sql
psql -d setwise-db -f seeds/exercises_data.sql
```

Create a `.env` file in the project root:

```
SECRET_KEY=<any-long-random-string>
```

> ⚠️ `seeds/schema.sql` drops every table before recreating it. Running it again wipes all your data.

### Run the app

```bash
python app.py
```

The app runs at http://localhost:5001. Set the `PORT` environment variable to use a different port.

## Running tests

```bash
pytest                      # everything
pytest tests/repositories   # repository tests
pytest tests/routes         # route tests
pytest tests/e2e            # Playwright end-to-end tests
```

Tests run against the `setwise-db_test` database, which is reset and reseeded before each test. The end-to-end tests start the app in a separate process on a random port with `APP_ENV=test`.

## Roadmap

Planned but not built yet:

- **Workout stats:** volume, personal records and progress over time
- **Social features:**
  - Leaderboards
  - Friend activity feed
