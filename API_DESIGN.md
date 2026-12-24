# Assignment 7: Identifying APIs for To-Do List App

**Objective:** Plan the RESTful APIs needed for the To-Do List React app before we start building the actual backend.

**Base URL (planned):** `http://localhost:5000/api/v1` (or deployed backend URL later)
**Content Type:** `application/json`

---

## 1. REST Design Choices

I kept the routes simple and resource-based:

- Use a plural noun (`/tasks`) instead of verbs like `/getTasks` or `/createTask`.
- Let the HTTP method say what action is happening (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
- Use clear status codes: `200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`, `500 Internal Server Error`.
- Version the API from day one (`/api/v1`) so future changes do not break existing clients.

### Task Data Model

```json
{
  "id": "b6d9f1a4-3c2e-4f7a-9b81-2e5d0c4a7f10",
  "title": "Finish Assignment 7 API doc",
  "description": "Write down endpoints, request bodies, and error cases",
  "completed": false,
  "priority": "high",
  "dueDate": "2026-12-26T18:00:00.000Z",
  "createdAt": "2026-12-24T13:30:00.000Z",
  "updatedAt": "2026-12-24T13:30:00.000Z"
}
```

### Unique ID Generation Logic

Instead of incrementing numbers manually (`1, 2, 3...`), which can collide or get messy when tasks are deleted or created concurrently, each task should get a unique ID generated on the server:

- **Before database (in-memory array / JSON file):** use Node's built-in `crypto.randomUUID()` to generate a UUID v4 string.
- **With MongoDB later:** let MongoDB generate an `ObjectId` automatically on insert (mapped to `id` in API responses).
- The client should never send the `id` when creating a task — the server always generates it.

---

## 2. Planned API Endpoints

### 2.1 Add a New Task

- **Endpoint:** `POST /api/v1/tasks`
- **Why we need it:** Every to-do app starts with creating tasks. Separating task creation into a `POST` request follows REST conventions and gives the server one place to validate input, generate the `id`, and set default values (`completed: false`, timestamps).

**Request Body:**

```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread, coffee",
  "priority": "medium",
  "dueDate": "2026-12-25T12:00:00.000Z"
}
```

- `title` (required, string, trimmed, non-empty, max 120 chars)
- `description` (optional, string, defaults to `""`)
- `priority` (optional, `"low" | "medium" | "high"`, defaults to `"medium"`)
- `dueDate` (optional, ISO 8601 date string, defaults to `null`)

**Success Response — `201 Created`:**

```json
{
  "success": true,
  "message": "Task created",
  "data": {
    "id": "8f14e45f-ea9a-4c3b-9b52-6c7b2d1a0e91",
    "title": "Buy groceries",
    "description": "Milk, eggs, bread, coffee",
    "completed": false,
    "priority": "medium",
    "dueDate": "2026-12-25T12:00:00.000Z",
    "createdAt": "2026-12-24T13:35:00.000Z",
    "updatedAt": "2026-12-24T13:35:00.000Z"
  }
}
```

**Error Response — `400 Bad Request`:**

```json
{
  "success": false,
  "error": "Task title is required and cannot be empty"
}
```

---

### 2.2 Get All Tasks (with optional filtering & search)

- **Endpoint:** `GET /api/v1/tasks`
- **Optional Query Params:**
  - `status`: `all` | `completed` | `pending`
  - `priority`: `low` | `medium` | `high`
  - `search`: keyword to match against `title` or `description`
  - `sortBy`: `createdAt` | `dueDate` | `priority` (with `order=asc|desc`)
- **Example:** `GET /api/v1/tasks?status=pending&priority=high&sortBy=dueDate&order=asc`
- **Why we need it:** On page load, the React app needs the saved list of tasks. Supporting filters and sorting through query parameters avoids creating separate endpoints like `/tasks/completed` or `/tasks/pending` for every UI tab.

**Request Body:** None

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "id": "b6d9f1a4-3c2e-4f7a-9b81-2e5d0c4a7f10",
      "title": "Finish Assignment 7 API doc",
      "description": "Write down endpoints, request bodies, and error cases",
      "completed": false,
      "priority": "high",
      "dueDate": "2026-12-26T18:00:00.000Z",
      "createdAt": "2026-12-24T13:30:00.000Z",
      "updatedAt": "2026-12-24T13:30:00.000Z"
    },
    {
      "id": "8f14e45f-ea9a-4c3b-9b52-6c7b2d1a0e91",
      "title": "Buy groceries",
      "description": "Milk, eggs, bread, coffee",
      "completed": false,
      "priority": "medium",
      "dueDate": "2026-12-25T12:00:00.000Z",
      "createdAt": "2026-12-24T13:35:00.000Z",
      "updatedAt": "2026-12-24T13:35:00.000Z"
    }
  ]
}
```

---

### 2.3 Get a Single Task by ID

- **Endpoint:** `GET /api/v1/tasks/:id`
- **Why we need it:** Useful when a user clicks a task to open its detail view or edit modal, or if someone refreshes a task detail route directly.

**Request Body:** None

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "data": {
    "id": "b6d9f1a4-3c2e-4f7a-9b81-2e5d0c4a7f10",
    "title": "Finish Assignment 7 API doc",
    "description": "Write down endpoints, request bodies, and error cases",
    "completed": false,
    "priority": "high",
    "dueDate": "2026-12-26T18:00:00.000Z",
    "createdAt": "2026-12-24T13:30:00.000Z",
    "updatedAt": "2026-12-24T13:30:00.000Z"
  }
}
```

**Error Response — `404 Not Found`:**

```json
{
  "success": false,
  "error": "Task not found"
}
```

---

### 2.4 Update an Existing Task

- **Endpoint:** `PUT /api/v1/tasks/:id`
- **Why we need it:** Lets users edit a task's title, description, priority, due date, or completion flag from the edit form. Using `PUT` fits full-object edits where the form sends the updated fields together, and the server refreshes `updatedAt`.

**Request Body:**

```json
{
  "title": "Finish Assignment 7 API doc",
  "description": "Add challenges section and upload Google Doc",
  "completed": false,
  "priority": "high",
  "dueDate": "2026-12-25T20:00:00.000Z"
}
```

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "message": "Task updated",
  "data": {
    "id": "b6d9f1a4-3c2e-4f7a-9b81-2e5d0c4a7f10",
    "title": "Finish Assignment 7 API doc",
    "description": "Add challenges section and upload Google Doc",
    "completed": false,
    "priority": "high",
    "dueDate": "2026-12-25T20:00:00.000Z",
    "createdAt": "2026-12-24T13:30:00.000Z",
    "updatedAt": "2026-12-24T14:05:00.000Z"
  }
}
```

**Error Responses:**
- `400 Bad Request` — invalid fields (for example, empty title or bad priority value)
- `404 Not Found` — no task exists with the given `id`

---

### 2.5 Toggle Task Completion Status

- **Endpoint:** `PATCH /api/v1/tasks/:id/status`
- **Why we need it:** Clicking the checkbox on a task happens way more often than editing the whole task. A small `PATCH` endpoint avoids resending the entire task object every time someone checks or unchecks an item, and lowers the risk of accidentally overwriting a field.

**Request Body:**

```json
{
  "completed": true
}
```

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "message": "Task status updated",
  "data": {
    "id": "b6d9f1a4-3c2e-4f7a-9b81-2e5d0c4a7f10",
    "completed": true,
    "updatedAt": "2026-12-24T14:15:00.000Z"
  }
}
```

**Error Responses:**
- `400 Bad Request` — `completed` is missing or not a boolean
- `404 Not Found` — task ID does not exist

---

### 2.6 Delete a Single Task

- **Endpoint:** `DELETE /api/v1/tasks/:id`
- **Why we need it:** Users need a direct way to remove tasks they no longer want. Passing the ID in the URL keeps the request clear and stateless.

**Request Body:** None

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "message": "Task deleted",
  "deletedId": "8f14e45f-ea9a-4c3b-9b52-6c7b2d1a0e91"
}
```

**Error Response — `404 Not Found`:**

```json
{
  "success": false,
  "error": "Task not found"
}
```

*(Note: `204 No Content` is also valid for `DELETE`, but returning `200 OK` with a small JSON message and `deletedId` is easier to inspect and debug in Postman and React during development.)*

---

### 2.7 Clear All Completed Tasks

- **Endpoint:** `DELETE /api/v1/tasks/completed`
- **Why we need it:** Almost every React to-do list has a "Clear Completed" button. Without this endpoint, the frontend would have to fire a separate `DELETE /tasks/:id` call for each checked item, which is slow and can leave partial deletes if one request fails.

> **Routing note for implementation:** register `/tasks/completed` **before** `/tasks/:id` in Express, otherwise Express will treat `"completed"` as an `:id` parameter.

**Request Body:** None

**Success Response — `200 OK`:**

```json
{
  "success": true,
  "message": "Cleared 3 completed tasks",
  "deletedCount": 3
}
```

---

## 3. How These APIs Fulfill CRUD

| CRUD Operation | HTTP Method | Endpoint(s) | What It Does |
| --- | --- | --- | --- |
| **C — Create** | `POST` | `/api/v1/tasks` | Adds a new task with server-generated ID and defaults |
| **R — Read** | `GET` | `/api/v1/tasks`, `/api/v1/tasks/:id` | Lists/filters all tasks or fetches one specific task |
| **U — Update** | `PUT`, `PATCH` | `/api/v1/tasks/:id`, `/api/v1/tasks/:id/status` | Edits full task details or quickly toggles completion |
| **D — Delete** | `DELETE` | `/api/v1/tasks/:id`, `/api/v1/tasks/completed` | Removes one task or clears all completed tasks |

Together, these endpoints cover the full lifecycle of a task in the React UI without mixing actions into awkward URLs or leaving gaps.

---

## 4. How the APIs Work End-to-End

1. When the React app opens, it sends `GET /api/v1/tasks` and renders the returned array.
2. When the user types a task and clicks **Add**, the app sends `POST /api/v1/tasks` with the title (and optional priority/due date). The server validates it, generates a unique `id`, stores it, and replies with `201 Created`. React adds that object to state.
3. Filtering tabs (**All / Pending / Completed**) or the search box simply re-fetch `GET /api/v1/tasks` with query params like `?status=pending`.
4. Checking off a task calls `PATCH /api/v1/tasks/:id/status` with `{ "completed": true }`, while editing title/notes/date calls `PUT /api/v1/tasks/:id`.
5. Clicking the trash icon calls `DELETE /api/v1/tasks/:id`, and **Clear Completed** calls `DELETE /api/v1/tasks/completed`.

---

## 5. Potential Challenges During Implementation

- **Input validation & bad payloads:** Users (or Postman tests) might send empty titles, invalid dates, wrong types (like `"completed": "yes"`), or unexpected priority values. We will need proper validation middleware instead of scattering `if` checks everywhere.
- **Route ordering conflicts:** In Express, `DELETE /tasks/:id` can accidentally catch `DELETE /tasks/completed` if placed above it. Static paths need to be registered first.
- **Invalid or missing IDs:** When we move from UUID strings to MongoDB `ObjectId`, passing a malformed ID throws a cast error unless handled cleanly and converted to a `400` or `404`.
- **CORS issues:** During local development, the React dev server (e.g., `localhost:5173`) and backend (`localhost:5000`) run on different origins, so CORS headers must be configured properly.
- **Keeping UI and server in sync:** If someone updates the same task from two open tabs, or if a delete request fails after an optimistic UI update, state can drift. Rolling back optimistic updates on failure and using `updatedAt` timestamps helps prevent confusion.
- **Data persistence:** An in-memory array resets every time the server restarts, so moving to a proper database (MongoDB) early will save headaches later.
- **Future auth/user scoping:** Right now every task belongs to a single shared list. Once login/JWT is added later, every route will need auth middleware and user ownership checks so one user cannot read or delete another user's tasks.
