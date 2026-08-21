# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. (Optional) Configure an administrator account before starting:

   ```
   export ADMIN_EMAIL=admin@mergington.edu
   export ADMIN_PASSWORD='use-a-strong-password'
   ```

3. Run the application:

   ```
   python app.py
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/auth/register`                                                   | Create a student account                                            |
| POST   | `/auth/login`                                                      | Create an authenticated session                                     |
| POST   | `/auth/logout`                                                     | End the current session                                             |
| GET    | `/auth/me`                                                         | Get the current user                                                |
| POST   | `/activities/{activity_name}/signup`                              | Sign up the authenticated student, or an email as an admin          |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister the current student, or any student as an admin        |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

Activity, account, and session data are stored in memory, which means data will be reset when the server restarts. Passwords are stored as salted PBKDF2 hashes and are never returned by the API.
