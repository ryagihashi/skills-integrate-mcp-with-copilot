# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities
- Unregister participants with teacher authentication

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure teacher credentials. Generate a salted PBKDF2-SHA256 password hash
   (the password is requested interactively and is not included in shell history):

   ```
   python -c 'import getpass, hashlib, secrets; password=getpass.getpass("Teacher password: "); salt=secrets.token_bytes(16); digest=hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 600000); print(f"pbkdf2_sha256$600000${salt.hex()}${digest.hex()}")'
   ```

   Set `TEACHER_USERNAME` and `TEACHER_PASSWORD_HASH` in the environment to the
   teacher username and generated hash. The application returns an error for
   unregister requests if these settings are missing or invalid.

3. From the `src` directory, run the application:

   ```
   uvicorn app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

Use HTTPS outside local development because HTTP Basic authentication sends
credentials with each authenticated request. The web UI keeps teacher
credentials in memory only; logging out or refreshing clears the login.

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up for an activity                                             |
| POST   | `/auth/teacher`                                                    | Validate teacher credentials                                        |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a participant (teacher authentication required)       |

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

All data is stored in memory, which means data will be reset when the server restarts.
