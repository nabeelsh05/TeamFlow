# TeamFlow – API Design

| Document Information | Details            |
| -------------------- | ------------------ |
| Document Name        | API Design         |
| File Name            | `07-api-design.md` |
| Project              | TeamFlow           |
| Document Version     | 1.0                |
| Project Version      | 0.1.0              |
| Status               | Initial Draft      |
| Date                 | 24 December 2026   |

---

## 1. Introduction

### 1.1 Purpose

This document defines the REST API structure for TeamFlow.

It specifies API endpoints, HTTP methods, request parameters, response formats, authentication requirements and error-handling conventions.

The API will serve as the communication layer between the React frontend and the Express backend.

### 1.2 API Technology

The API will use:

- **Backend:** Node.js and Express.js
- **Programming Language:** TypeScript
- **API Architecture:** REST
- **Data Format:** JSON
- **Validation:** Zod
- **Documentation:** OpenAPI / Swagger
- **Database Access:** Prisma ORM
- **Protocol:** HTTP/HTTPS

### 1.3 API Base URL

Development:

`http://localhost:5000/api/v1`

Production:

`https://api.example.com/api/v1`

The production domain is a placeholder and will be finalized during deployment.

---

## 2. API Design Principles

TeamFlow APIs will follow these principles:

1. Use RESTful resource-oriented endpoints.
2. Use appropriate HTTP methods.
3. Use JSON for request and response bodies.
4. Follow consistent naming conventions.
5. Validate all incoming requests.
6. Enforce authentication on protected endpoints.
7. Enforce authorization on the backend.
8. Maintain workspace-level data isolation.
9. Return appropriate HTTP status codes.
10. Document endpoints using OpenAPI.
11. Support pagination for large data collections.
12. Avoid exposing sensitive information in API responses.

---

## 3. API Request and Response Standards

### 3.1 Request Format

Requests containing data will use JSON.

Example:

```json
{
  "name": "TeamFlow Development",
  "description": "Project management application"
}
```

### 3.2 Successful Response Format

Successful responses will follow a consistent structure.

Example:

```json
{
  "success": true,
  "message": "Resource retrieved successfully",
  "data": {
    "id": "resource-123",
    "name": "Example Resource"
  }
}
```

### 3.3 Error Response Format

Errors will follow a consistent structure.

Example:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

### 3.4 HTTP Status Codes

| Status Code | Description                                   |
| ----------- | --------------------------------------------- |
| 200         | Request successful                            |
| 201         | Resource created                              |
| 204         | Request successful with no response body      |
| 400         | Bad request                                   |
| 401         | Authentication required or invalid            |
| 403         | Insufficient permissions                      |
| 404         | Resource not found                            |
| 409         | Resource conflict                             |
| 422         | Request violates validation or business rules |
| 429         | Too many requests                             |
| 500         | Internal server error                         |

---

## 4. Authentication and Session Management

Authentication endpoints manage user registration, login, logout and session information.

| Method | Endpoint                | Description                             | Authentication |
| ------ | ----------------------- | --------------------------------------- | -------------- |
| POST   | `/auth/register`        | Register a new user                     | No             |
| POST   | `/auth/login`           | Authenticate a user                     | No             |
| POST   | `/auth/logout`          | Terminate the current session           | Yes            |
| GET    | `/auth/me`              | Retrieve authenticated user information | Yes            |
| POST   | `/auth/forgot-password` | Request password recovery               | No             |
| POST   | `/auth/reset-password`  | Reset account password                  | No             |

### Authentication Requirements

- Passwords must be securely hashed.
- Sessions must be securely managed.
- Session identifiers must not be exposed in application logs.
- Authentication cookies should use HttpOnly, Secure and appropriate SameSite settings.
- Session expiration must be enforced.
- Logout must invalidate the current session.
- Password reset tokens must expire and must not be reusable.

The initial implementation will use server-managed sessions with secure cookies.

---

## 5. User Management APIs

| Method | Endpoint                | Description             |
| ------ | ----------------------- | ----------------------- |
| GET    | `/users/me`             | Retrieve user profile   |
| PATCH  | `/users/me`             | Update user profile     |
| PATCH  | `/users/me/preferences` | Update user preferences |

User preferences will include the selected application theme.

---

## 6. Workspace Management APIs

| Method | Endpoint                   | Description                   | Authentication |
| ------ | -------------------------- | ----------------------------- | -------------- |
| GET    | `/workspaces`              | Retrieve user's workspaces    | Yes            |
| POST   | `/workspaces`              | Create a workspace            | Yes            |
| GET    | `/workspaces/:workspaceId` | Retrieve workspace details    | Yes            |
| PATCH  | `/workspaces/:workspaceId` | Update workspace details      | Yes            |
| DELETE | `/workspaces/:workspaceId` | Archive or remove a workspace | Yes            |
| GET    | `/workspaces/discover`     | Discover public workspaces    | Yes            |

### Workspace Requirements

- Users must be authenticated.
- Workspace access must be verified.
- Only authorized users can modify workspace information.
- Public discovery must return only public workspaces.
- Personal workspaces must follow personal workspace ownership rules.
- Workspace operations must maintain data isolation.

---

## 7. Workspace Membership APIs

### 7.1 Membership Management

| Method | Endpoint                                   | Description                |
| ------ | ------------------------------------------ | -------------------------- |
| GET    | `/workspaces/:workspaceId/members`         | Retrieve workspace members |
| PATCH  | `/workspaces/:workspaceId/members/:userId` | Update member role         |
| DELETE | `/workspaces/:workspaceId/members/:userId` | Remove a member            |

### 7.2 Invitations

| Method | Endpoint                               | Description                                     |
| ------ | -------------------------------------- | ----------------------------------------------- |
| POST   | `/workspaces/:workspaceId/invitations` | Send an invitation                              |
| GET    | `/invitations`                         | Retrieve invitations for the authenticated user |
| POST   | `/invitations/:invitationId/accept`    | Accept an invitation                            |
| POST   | `/invitations/:invitationId/decline`   | Decline an invitation                           |

### 7.3 Public Workspace Membership Requests

| Method | Endpoint                                                          | Description                  |
| ------ | ----------------------------------------------------------------- | ---------------------------- |
| POST   | `/workspaces/:workspaceId/membership-requests`                    | Request workspace membership |
| GET    | `/workspaces/:workspaceId/membership-requests`                    | Retrieve workspace requests  |
| POST   | `/workspaces/:workspaceId/membership-requests/:requestId/approve` | Approve a request            |
| POST   | `/workspaces/:workspaceId/membership-requests/:requestId/reject`  | Reject a request             |

### Membership Requirements

- Only authorized workspace administrators can manage membership.
- Duplicate pending invitations must be prevented.
- Expired invitations must not be accepted.
- Duplicate pending membership requests must be prevented.
- Membership must only be created after successful invitation acceptance or request approval.
- Users must not gain access merely by submitting a membership request.

---

## 8. Project Management APIs

| Method | Endpoint                               | Description                 |
| ------ | -------------------------------------- | --------------------------- |
| GET    | `/workspaces/:workspaceId/projects`    | Retrieve workspace projects |
| POST   | `/workspaces/:workspaceId/projects`    | Create a project            |
| GET    | `/projects/:projectId`                 | Retrieve project details    |
| PATCH  | `/projects/:projectId`                 | Update project information  |
| DELETE | `/projects/:projectId`                 | Archive a project           |
| GET    | `/projects/:projectId/members`         | Retrieve project members    |
| POST   | `/projects/:projectId/members`         | Add a project member        |
| DELETE | `/projects/:projectId/members/:userId` | Remove a project member     |

### Project Requirements

- Projects must belong to valid workspaces.
- Users must have permission to create or modify projects.
- Project membership must be validated.
- Archived projects must not be treated as active projects.

---

## 9. Task Management APIs

| Method | Endpoint                     | Description               |
| ------ | ---------------------------- | ------------------------- |
| GET    | `/projects/:projectId/tasks` | Retrieve project tasks    |
| POST   | `/projects/:projectId/tasks` | Create a task             |
| GET    | `/tasks/:taskId`             | Retrieve task details     |
| PATCH  | `/tasks/:taskId`             | Update task information   |
| DELETE | `/tasks/:taskId`             | Delete a task             |
| PATCH  | `/tasks/:taskId/status`      | Update task status        |
| PATCH  | `/tasks/:taskId/assignee`    | Assign or unassign a task |

### Task Requirements

Tasks will support:

- Title and description.
- Priority.
- Status.
- Assignee.
- Deadline.
- Position within a Kanban column.
- Subtasks.

The backend must validate that:

1. The project exists.
2. The user has permission to manage the task.
3. The assigned user is eligible to participate in the project.
4. The requested status is valid.
5. Task ordering is updated consistently.

---

## 10. Kanban Board APIs

| Method | Endpoint                     | Description                       |
| ------ | ---------------------------- | --------------------------------- |
| GET    | `/projects/:projectId/board` | Retrieve the project Kanban board |
| PATCH  | `/tasks/:taskId/position`    | Update task ordering and status   |

The Kanban board will organize tasks into:

- TODO
- IN_PROGRESS
- IN_REVIEW
- DONE

When a task is moved between columns, the backend will update its status and position.

The frontend must reflect the saved server state and handle failed updates appropriately.

---

## 11. Subtask APIs

| Method | Endpoint                  | Description       |
| ------ | ------------------------- | ----------------- |
| GET    | `/tasks/:taskId/subtasks` | Retrieve subtasks |
| POST   | `/tasks/:taskId/subtasks` | Create a subtask  |
| PATCH  | `/subtasks/:subtaskId`    | Update a subtask  |
| DELETE | `/subtasks/:subtaskId`    | Delete a subtask  |

Subtasks must belong to valid parent tasks.

---

## 12. Collaboration APIs

### 12.1 Comments

| Method | Endpoint                  | Description            |
| ------ | ------------------------- | ---------------------- |
| GET    | `/tasks/:taskId/comments` | Retrieve task comments |
| POST   | `/tasks/:taskId/comments` | Add a comment          |
| PATCH  | `/comments/:commentId`    | Update a comment       |
| DELETE | `/comments/:commentId`    | Delete a comment       |

### 12.2 Attachments

| Method | Endpoint                     | Description               |
| ------ | ---------------------------- | ------------------------- |
| GET    | `/tasks/:taskId/attachments` | Retrieve task attachments |
| POST   | `/tasks/:taskId/attachments` | Upload an attachment      |
| DELETE | `/attachments/:attachmentId` | Delete an attachment      |

File uploads will be integrated with external file storage. PostgreSQL will store attachment metadata and file references.

### 12.3 Activity Logs

| Method | Endpoint                            | Description                 |
| ------ | ----------------------------------- | --------------------------- |
| GET    | `/workspaces/:workspaceId/activity` | Retrieve workspace activity |

---

## 13. Notification APIs

| Method | Endpoint                              | Description                        |
| ------ | ------------------------------------- | ---------------------------------- |
| GET    | `/notifications`                      | Retrieve user notifications        |
| GET    | `/notifications/unread-count`         | Retrieve unread notification count |
| PATCH  | `/notifications/:notificationId/read` | Mark a notification as read        |
| PATCH  | `/notifications/read-all`             | Mark all notifications as read     |

Notifications will cover task assignments, comments, invitations and membership decisions.

---

## 14. Dashboard and Analytics APIs

| Method | Endpoint                             | Description                         |
| ------ | ------------------------------------ | ----------------------------------- |
| GET    | `/dashboard`                         | Retrieve user dashboard information |
| GET    | `/workspaces/:workspaceId/dashboard` | Retrieve workspace dashboard        |
| GET    | `/projects/:projectId/statistics`    | Retrieve project statistics         |

Dashboard information may include:

- Active projects.
- Total tasks.
- Completed tasks.
- Overdue tasks.
- Upcoming deadlines.
- Task completion statistics.
- Project progress.

---

## 15. Search and Filtering APIs

| Method | Endpoint                     | Description                          |
| ------ | ---------------------------- | ------------------------------------ |
| GET    | `/search`                    | Search accessible projects and tasks |
| GET    | `/projects/:projectId/tasks` | Retrieve filtered project tasks      |

Supported task filters:

- Status.
- Priority.
- Assignee.
- Deadline.
- Search keyword.

Example:

`GET /projects/123/tasks?status=IN_PROGRESS&priority=HIGH`

Search results must only include resources the authenticated user is authorized to access.

---

## 16. Pagination and Sorting

Large collections should support pagination.

Example:

`GET /workspaces/123/projects?page=1&limit=20`

Supported query parameters:

| Parameter | Description                |
| --------- | -------------------------- |
| page      | Page number                |
| limit     | Number of records per page |
| sortBy    | Field used for sorting     |
| order     | ASC or DESC                |
| search    | Search keyword             |

Example response:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalRecords": 45,
    "totalPages": 3
  }
}
```

The backend must validate pagination and sorting parameters.

---

## 17. Authentication and Authorization

TeamFlow will use server-side authentication and Role-Based Access Control (RBAC).

### Authentication

Protected endpoints will require a valid authenticated session.

The session will be maintained using a secure HttpOnly cookie.

### Authorization

The backend will validate:

1. Whether the user is authenticated.
2. Whether the requested resource exists.
3. Whether the user belongs to the relevant workspace.
4. Whether the user has the required role or permission.
5. Whether the requested operation is allowed.

### Workspace Isolation

Users must not access resources belonging to workspaces where they do not have appropriate access.

Authorization checks must be performed on the backend for every protected operation.

---

## 18. API Error Handling

The backend will use centralized error-handling middleware.

Errors will be handled consistently across all API modules.

Expected error categories include:

- Validation errors.
- Authentication errors.
- Authorization errors.
- Resource not found.
- Duplicate or conflicting operations.
- Database errors.
- Unexpected server errors.

Internal stack traces and sensitive implementation details must not be exposed to clients in production.

---

## 19. API Documentation and Testing

### API Documentation

OpenAPI will be used to document:

- Endpoint paths.
- HTTP methods.
- Request parameters.
- Request bodies.
- Response schemas.
- Authentication requirements.
- HTTP status codes.

Swagger UI will provide an interactive interface for exploring the API.

### API Testing

The following tools will be used:

- **Postman:** Manual API testing.
- **Vitest:** Unit testing.
- **Supertest:** API integration testing.
- **Playwright:** End-to-end application testing.

Testing will cover successful requests, invalid inputs, authentication failures, authorization failures and data isolation.

---

## 20. Future API Enhancements

The following capabilities may be introduced in later releases:

- WebSocket-based real-time updates.
- Real-time notifications.
- Advanced analytics endpoints.
- CSV report exports.
- AI-assisted task summaries.
- Calendar integrations.
- Background job processing.
- Advanced search functionality.

---

## 21. Conclusion

The TeamFlow API will provide a structured communication layer between the frontend and backend.

The RESTful API design will support authentication, workspace management, membership, projects, tasks, collaboration, notifications and analytics.

Consistent response formats, validation, authorization and API documentation will help maintain security, reliability and long-term maintainability.

---

## 22. Document Status

**Status:** Initial Draft

This document defines the proposed API structure. Endpoint details, validation schemas, authorization policies and response models will be refined during backend implementation.

**End of Document.**
