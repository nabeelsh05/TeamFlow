# TeamFlow – Database Design

| Document Information | Details |
|---|---|
| Document Name | Database Design |
| File Name | `06-database-design.md` |
| Project | TeamFlow |
| Document Version | 1.0 |
| Project Version | 0.1.0 |
| Status | Initial Draft |
| Date | 24 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

This document describes the proposed database structure for TeamFlow, a hybrid project management SaaS platform supporting both personal and organizational workspaces.

It defines the main database entities, their attributes, relationships, constraints, and indexing requirements.

### 1.2 Database Technology

TeamFlow will use:

- **Database:** PostgreSQL
- **ORM:** Prisma
- **Migration Tool:** Prisma Migrate
- **Primary Key Strategy:** UUID
- **Data Format:** Relational tables with JSONB for flexible metadata where appropriate.

---

## 2. Database Entities

The proposed database consists of the following entities:

| Entity | Purpose |
|---|---|
| User | Stores user account and profile information. |
| Workspace | Represents personal or organizational workspaces. |
| WorkspaceMember | Manages workspace membership and roles. |
| Invitation | Stores private workspace invitations. |
| MembershipRequest | Stores requests to join public workspaces. |
| Project | Stores projects belonging to workspaces. |
| ProjectMember | Manages project-level membership and roles. |
| Task | Stores project tasks and their details. |
| Subtask | Stores smaller tasks within a parent task. |
| Comment | Stores comments on tasks. |
| Attachment | Stores metadata for files attached to tasks. |
| Notification | Stores user notifications. |
| ActivityLog | Records important workspace activities. |
| Session | Manages authenticated user sessions. |
| PasswordResetToken | Supports password recovery. |

---

## 3. Table Structure

### 3.1 User

Stores registered user information.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| passwordHash | TEXT | NOT NULL |
| avatarUrl | TEXT | NULL |
| theme | ENUM | SYSTEM, LIGHT, DARK |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.2 Workspace

Stores personal and organizational workspaces.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| type | ENUM | PERSONAL, ORGANIZATION |
| visibility | ENUM | PRIVATE, PUBLIC |
| ownerId | UUID | Foreign Key → User.id |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.3 WorkspaceMember

Connects users to workspaces and defines their workspace roles.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| workspaceId | UUID | Foreign Key → Workspace.id |
| userId | UUID | Foreign Key → User.id |
| role | ENUM | OWNER, ADMIN, MEMBER |
| joinedAt | TIMESTAMP | NOT NULL |

**Unique constraint:** `(workspaceId, userId)`

### 3.4 Invitation

Stores invitations sent to users to join private workspaces.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| workspaceId | UUID | Foreign Key → Workspace.id |
| invitedById | UUID | Foreign Key → User.id |
| email | VARCHAR(255) | NOT NULL |
| tokenHash | TEXT | UNIQUE, NOT NULL |
| status | ENUM | PENDING, ACCEPTED, DECLINED, EXPIRED |
| expiresAt | TIMESTAMP | NOT NULL |
| createdAt | TIMESTAMP | NOT NULL |

### 3.5 MembershipRequest

Stores requests from users who want to join public workspaces.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| workspaceId | UUID | Foreign Key → Workspace.id |
| userId | UUID | Foreign Key → User.id |
| status | ENUM | PENDING, APPROVED, REJECTED |
| reviewedById | UUID | Foreign Key → User.id, NULL |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.6 Project

Stores projects created within workspaces.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| workspaceId | UUID | Foreign Key → Workspace.id |
| name | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| status | ENUM | ACTIVE, ARCHIVED |
| deadline | TIMESTAMP | NULL |
| createdById | UUID | Foreign Key → User.id |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.7 ProjectMember

Connects users to projects and defines their project-level roles.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| projectId | UUID | Foreign Key → Project.id |
| userId | UUID | Foreign Key → User.id |
| role | ENUM | MANAGER, MEMBER |
| joinedAt | TIMESTAMP | NOT NULL |

**Unique constraint:** `(projectId, userId)`

### 3.8 Task

Stores tasks belonging to projects.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| projectId | UUID | Foreign Key → Project.id |
| title | VARCHAR(200) | NOT NULL |
| description | TEXT | NULL |
| status | ENUM | TODO, IN_PROGRESS, IN_REVIEW, DONE |
| priority | ENUM | LOW, MEDIUM, HIGH, URGENT |
| assigneeId | UUID | Foreign Key → User.id, NULL |
| createdById | UUID | Foreign Key → User.id |
| deadline | TIMESTAMP | NULL |
| position | INTEGER | NOT NULL |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.9 Subtask

Stores smaller tasks associated with a parent task.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| taskId | UUID | Foreign Key → Task.id |
| title | VARCHAR(200) | NOT NULL |
| isCompleted | BOOLEAN | DEFAULT FALSE |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.10 Comment

Stores comments posted on tasks.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| taskId | UUID | Foreign Key → Task.id |
| authorId | UUID | Foreign Key → User.id |
| content | TEXT | NOT NULL |
| createdAt | TIMESTAMP | NOT NULL |
| updatedAt | TIMESTAMP | NOT NULL |

### 3.11 Attachment

Stores metadata for files attached to tasks.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| taskId | UUID | Foreign Key → Task.id |
| uploadedById | UUID | Foreign Key → User.id |
| fileName | VARCHAR(255) | NOT NULL |
| fileUrl | TEXT | NOT NULL |
| fileSize | BIGINT | NOT NULL |
| mimeType | VARCHAR(100) | NOT NULL |
| createdAt | TIMESTAMP | NOT NULL |

**Note:** Actual file storage will be handled through external file storage. PostgreSQL will store the file metadata and reference URL.

### 3.12 Notification

Stores notifications received by users.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| recipientId | UUID | Foreign Key → User.id |
| actorId | UUID | Foreign Key → User.id, NULL |
| type | VARCHAR(50) | NOT NULL |
| message | TEXT | NOT NULL |
| isRead | BOOLEAN | DEFAULT FALSE |
| createdAt | TIMESTAMP | NOT NULL |

### 3.13 ActivityLog

Records important actions performed within workspaces.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| workspaceId | UUID | Foreign Key → Workspace.id |
| actorId | UUID | Foreign Key → User.id |
| entityType | VARCHAR(50) | NOT NULL |
| entityId | UUID | NOT NULL |
| action | VARCHAR(100) | NOT NULL |
| metadata | JSONB | NULL |
| createdAt | TIMESTAMP | NOT NULL |

### 3.14 Session

Stores authenticated session information.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Foreign Key → User.id |
| tokenHash | TEXT | UNIQUE, NOT NULL |
| expiresAt | TIMESTAMP | NOT NULL |
| createdAt | TIMESTAMP | NOT NULL |

### 3.15 PasswordResetToken

Stores password recovery token information.

| Field | Data Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| userId | UUID | Foreign Key → User.id |
| tokenHash | TEXT | UNIQUE, NOT NULL |
| expiresAt | TIMESTAMP | NOT NULL |
| usedAt | TIMESTAMP | NULL |

---

## 4. Entity Relationships

The proposed database relationships are:

1. A User can own multiple Workspaces.
2. A User can join multiple Workspaces through WorkspaceMember.
3. A Workspace can have multiple WorkspaceMembers.
4. A Workspace can contain multiple Projects.
5. A Project can have multiple ProjectMembers.
6. A Project can contain multiple Tasks.
7. A Task can have one assigned User.
8. A Task can contain multiple Subtasks.
9. A Task can have multiple Comments.
10. A Task can have multiple Attachments.
11. A Workspace can have multiple Invitations and MembershipRequests.
12. A User can receive multiple Notifications.
13. A Workspace can contain multiple ActivityLogs.
14. A User can have multiple Sessions and PasswordResetTokens.

---

## 5. Entity Relationship Diagram (ERD)

The following diagram represents the proposed database structure.

```mermaid
erDiagram
    USER ||--o{ WORKSPACE : owns
    USER ||--o{ WORKSPACE_MEMBER : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBER : contains

    WORKSPACE ||--o{ PROJECT : contains
    PROJECT ||--o{ PROJECT_MEMBER : has
    USER ||--o{ PROJECT_MEMBER : joins

    PROJECT ||--o{ TASK : contains
    USER ||--o{ TASK : assigned_to

    TASK ||--o{ SUBTASK : contains
    TASK ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes

    TASK ||--o{ ATTACHMENT : contains
    USER ||--o{ ATTACHMENT : uploads

    WORKSPACE ||--o{ INVITATION : sends
    WORKSPACE ||--o{ MEMBERSHIP_REQUEST : receives

    USER ||--o{ NOTIFICATION : receives
    WORKSPACE ||--o{ ACTIVITY_LOG : records

    USER ||--o{ SESSION : has
    USER ||--o{ PASSWORD_RESET_TOKEN : requests
```

---

## 6. Database Constraints and Business Rules

The database and backend must enforce the following rules:

1. A user's email address must be unique.
2. A user cannot join the same workspace more than once.
3. A user cannot join the same project more than once.
4. Every project must belong to a valid workspace.
5. Every task must belong to a valid project.
6. A task assignee must be eligible to participate in the corresponding project.
7. Only public workspaces should appear in public workspace discovery.
8. Private workspaces require valid invitations for membership.
9. Invitations must have expiration dates.
10. Membership requests must be approved before access is granted.
11. Only authorized workspace members should access workspace resources.
12. Users must not access data belonging to workspaces they are not authorized to access.
13. Foreign key relationships must maintain referential integrity.

**Important:** Foreign keys alone cannot enforce every business rule. Rules involving multiple tables, such as verifying that a task assignee belongs to the correct project, must also be validated by backend authorization logic or suitable database constraints.

---

## 7. Indexing Strategy

Indexes will improve query performance as the application grows.

Proposed indexes:

| Table | Indexed Fields | Purpose |
|---|---|---|
| User | email | Faster user lookup and authentication |
| Workspace | ownerId | Find workspaces owned by a user |
| Workspace | visibility | Filter public and private workspaces |
| WorkspaceMember | workspaceId, userId | Membership lookups |
| Project | workspaceId | Retrieve workspace projects |
| ProjectMember | projectId, userId | Project membership checks |
| Task | projectId | Retrieve project tasks |
| Task | assigneeId | Retrieve assigned tasks |
| Task | status | Filter tasks by status |
| Task | deadline | Deadline-based queries |
| Comment | taskId | Retrieve task comments |
| Notification | recipientId | Retrieve user notifications |

A composite index on Task fields such as `(projectId, status, position)` may improve Kanban board queries.

Indexes should be evaluated using actual query patterns rather than added indiscriminately.

---

## 8. Transaction Management

Certain operations involve multiple database changes and should be executed using database transactions.

Examples:

### 8.1 Workspace Creation

1. Create a workspace.
2. Add the creator as its owner/member.
3. Commit both operations together.

### 8.2 Invitation Acceptance

1. Validate the invitation.
2. Verify that it has not expired or already been used.
3. Create workspace membership.
4. Update invitation status.
5. Commit both changes together.

### 8.3 Membership Request Approval

1. Validate the membership request.
2. Create workspace membership.
3. Update the request status.
4. Commit both changes together.

### 8.4 Project Creation

1. Create the project.
2. Add initial project members if provided.
3. Commit the operations together.

Transactions help prevent partially completed operations and maintain data consistency.

---

## 9. Database Security Considerations

The following security practices will be followed:

- Passwords must be stored as secure password hashes, never as plaintext.
- Session tokens and password reset tokens should be stored as hashes.
- Database access credentials must be stored in environment variables.
- All user input must be validated before database operations.
- Prisma queries should be used safely to prevent SQL injection.
- Backend authorization must verify workspace and project membership.
- Sensitive data must not be exposed through API responses.
- Database backups should be maintained.
- Database connections should use appropriate access permissions.

---

## 10. Database Implementation Plan

The database will be implemented in stages:

| Phase | Implementation |
|---|---|
| Phase 1 | Configure PostgreSQL and Prisma |
| Phase 2 | Create User and authentication-related models |
| Phase 3 | Implement Workspace and WorkspaceMember |
| Phase 4 | Implement Project and ProjectMember |
| Phase 5 | Implement Task and Subtask |
| Phase 6 | Implement Invitation and MembershipRequest |
| Phase 7 | Implement Comment, Attachment and ActivityLog |
| Phase 8 | Implement Notification |
| Phase 9 | Add indexes, constraints and migrations |
| Phase 10 | Test relationships, transactions and data isolation |

---

## 11. Conclusion

The proposed TeamFlow database design uses PostgreSQL and Prisma to provide a structured and scalable relational database.

The design supports personal and organizational workspaces, project management, task tracking, collaboration, membership management, notifications and activity tracking.

The database will be implemented incrementally, with particular attention to referential integrity, authorization, multi-tenant data isolation and maintainability.

---

## 12. Document Status

**Status:** Initial Draft

This document represents the proposed logical database design. Further refinements may be made during Prisma schema implementation and backend development.

**End of Document.**