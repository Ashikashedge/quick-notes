# QuickNotes - API Documentation

## 1. Overview

The QuickNotes backend provides REST APIs for user authentication
and personal note management.

Base URL during local development:

http://localhost:5000/api

## 2. Authentication APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /auth/register | Register a new user |
| POST | /auth/login | Log in an existing user |
| POST | /auth/logout | Log out the current user |
| GET | /auth/me | Get the currently authenticated user |

## 3. Notes APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /notes | Create a note |
| GET | /notes | Get the user's notes |
| GET | /notes/:id | Get one note |
| PUT | /notes/:id | Update a note |
| DELETE | /notes/:id | Delete a note |
| PATCH | /notes/:id/favourite | Update favourite status |

## 4. Security

- Passwords will be hashed using Argon2id.
- Authentication will use secure HttpOnly cookies.
- Users will only be able to access their own notes.
- Input validation will be applied to API requests.
- Authentication middleware will protect private endpoints.

## 5. API Response Format

Successful responses and error responses will use JSON.

Example success response:

{
  "success": true,
  "message": "Operation completed successfully",
  "data": {}
}

Example error response:

{
  "success": false,
  "message": "An error occurred"
}

## 6. Development Status

These endpoints describe the planned API contract.
They will be implemented and verified during the backend development phases.
