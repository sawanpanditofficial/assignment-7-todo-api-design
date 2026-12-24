# Assignment 7: Identifying APIs for To-Do List App

This folder contains the API planning document for the To-Do List app we have been building in React. Since this assignment is strictly about planning, there is no Express/Node server code here yet — just the REST API design, request/response formats, and notes on edge cases before implementation.

## Google Doc

- Assignment Doc: [Assignment 7 - Identifying APIs for To-Do List App](https://docs.google.com/document/d/1N29Y1xThL826ZNH6f20-b1K7t5xD4ZJZbEQvjCKV_vk/edit?usp=drivesdk)

## Files

- `API_DESIGN.md` — full write-up covering endpoints, request/response payloads, reasoning behind each endpoint, CRUD overview, ID generation, and challenges to watch out for
- `api-spec.json` — clean JSON summary of all endpoints, status codes, and example payloads for quick reference when we start building the backend

## Quick Endpoint Summary

Base URL (planned): `/api/v1`

| Action | Method | Endpoint | Purpose |
| --- | --- | --- | --- |
| Add task | `POST` | `/tasks` | Create a new task |
| Get all tasks | `GET` | `/tasks` | List tasks (supports filtering, search, sorting) |
| Get one task | `GET` | `/tasks/:id` | Fetch details of a single task |
| Update task | `PUT` | `/tasks/:id` | Replace/edit task fields |
| Toggle status | `PATCH` | `/tasks/:id/status` | Mark a task done or pending |
| Delete task | `DELETE` | `/tasks/:id` | Delete a single task |
| Clear completed | `DELETE` | `/tasks/completed` | Remove all completed tasks in one go |

## How the APIs work together

The React frontend keeps talking to `/api/v1/tasks` using standard HTTP verbs. On initial load it calls `GET /tasks` to populate the list. Adding an item sends `POST /tasks` and appends the returned task (along with its generated `id`) into state. Editing or checking off a task uses `PUT /tasks/:id` or `PATCH /tasks/:id/status`, and deleting uses `DELETE /tasks/:id` (or `DELETE /tasks/completed` for the "Clear Completed" button). Every response follows a predictable JSON shape so the UI can handle both success and errors cleanly.
