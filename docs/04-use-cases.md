# TeamFlow – Use Case Specifications

**Document:** 04-use-cases.md  
**Version:** 1.0  
**Status:** Initial Draft

---

## UC-01: User Registration

**Primary Actor:** Guest

**Preconditions:**
- The user does not have an existing account with the provided email address.
- The registration service is available.

**Main Flow:**
1. Guest opens the registration page.
2. Guest enters the required account information.
3. Guest submits the registration form.
4. System validates the submitted information.
5. System checks whether the email address is already registered.
6. System securely hashes the password.
7. System creates the user account.
8. System confirms successful registration.

**Alternative Flows:**
- If required fields are missing, the system displays validation errors.
- If the email address already exists, the system rejects registration.
- If registration fails, the system displays an appropriate error.

**Postconditions:**
- A user account is created successfully.
- Credentials are stored securely.

---

## UC-02: Create a Personal Workspace

**Primary Actor:** Authenticated User

**Preconditions:**
- The user is authenticated.

**Main Flow:**
1. User opens the workspace creation interface.
2. User selects Personal Workspace.
3. User enters a workspace name.
4. User submits the form.
5. System validates the information.
6. System creates the personal workspace.
7. System establishes the user's ownership relationship.
8. System displays the new workspace.

**Postconditions:**
- A personal workspace exists.
- The user has ownership permissions.

---

## UC-03: Create an Organization Workspace

**Primary Actor:** Authenticated User

**Preconditions:**
- The user is authenticated.

**Main Flow:**
1. User selects Create Organization Workspace.
2. User enters the organization name and description.
3. User selects workspace visibility.
4. User submits the form.
5. System validates the request.
6. System creates the workspace.
7. System adds the creator as its owner.
8. System displays the new workspace.

**Alternative Flows:**
- Invalid workspace information is rejected.
- The system reports database or server errors appropriately.

**Postconditions:**
- An organization workspace is created.
- Its creator becomes the workspace owner.
- Workspace visibility is stored.

---

## UC-04: Discover and Request Membership in a Public Workspace

**Primary Actor:** Authenticated User

**Preconditions:**
- The user is authenticated.
- The target workspace is public.

**Main Flow:**
1. User opens the workspace discovery page.
2. System displays discoverable public workspaces.
3. User selects a workspace.
4. System displays its public information.
5. User selects Request to Join.
6. System checks whether the user is already a member or has a pending request.
7. System creates a membership request.
8. System notifies authorized workspace administrators.

**Alternative Flows:**
- Private workspaces are excluded from public discovery.
- Existing members cannot request membership again.
- Duplicate pending requests are prevented.

**Postconditions:**
- A membership request is recorded.
- The user does not receive access until the request is approved.

---

## UC-05: Invite a User to a Private Workspace

**Primary Actor:** Workspace Owner

**Preconditions:**
- The owner is authenticated.
- The owner has permission to invite members.
- The target workspace is private.

**Main Flow:**
1. Owner opens workspace member management.
2. Owner selects Invite Member.
3. Owner enters the invitee's email address.
4. System validates the email address.
5. System checks membership and pending invitation records.
6. System creates an invitation.
7. System sends an invitation notification.
8. Invitee accepts the invitation.
9. System validates the invitation token and expiration.
10. System creates the workspace membership.
11. System marks the invitation as accepted.

**Alternative Flows:**
- Invalid invitations are rejected.
- Expired invitations cannot be accepted.
- Existing members cannot be invited again.
- Duplicate pending invitations are prevented.

**Postconditions:**
- An accepted invitation results in workspace membership.
- The new member receives the appropriate default role.

---

## UC-06: Create a Project

**Primary Actor:** Authorized Workspace Member / Project Manager

**Preconditions:**
- The user is authenticated.
- The user belongs to the workspace.
- The user has project creation permission.

**Main Flow:**
1. User opens the workspace.
2. User selects Create Project.
3. User enters project information.
4. User submits the form.
5. System validates the information.
6. System verifies workspace membership and permissions.
7. System creates the project.
8. System displays the project.

**Postconditions:**
- A project is created within the selected workspace.
- Project ownership and membership information is recorded.

---

## UC-07: Create and Assign a Task

**Primary Actor:** Authorized Project Manager

**Preconditions:**
- The project exists.
- The actor has task creation permission.

**Main Flow:**
1. User opens a project.
2. User selects Create Task.
3. User enters the task title and description.
4. User selects priority and deadline.
5. User selects an eligible assignee.
6. User submits the task.
7. System validates task information.
8. System verifies the assignee's project membership.
9. System creates the task.
10. System records the assignment.
11. System displays the new task.

**Alternative Flows:**
- Invalid task information is rejected.
- Unauthorized assignees cannot be selected.
- Invalid deadlines are rejected.

**Postconditions:**
- The task is stored.
- The task is associated with the project.
- Assignment information is recorded.

---

## UC-08: Update Task Status

**Primary Actor:** Authorized Team Member

**Preconditions:**
- The task exists.
- The user has permission to update its status.

**Main Flow:**
1. User opens the Kanban board.
2. User selects a task.
3. User changes its status or moves it to another column.
4. System validates the requested transition.
5. System updates the task.
6. System displays the updated status.

**Alternative Flows:**
- Unauthorized status changes are rejected.
- Invalid status transitions are rejected.
- Failed updates do not incorrectly display a saved state.

**Postconditions:**
- The task status reflects the successful update.

---

## UC-09: Comment on a Task

**Primary Actor:** Authorized Project Member

**Preconditions:**
- The task exists.
- The user has access to its project.

**Main Flow:**
1. User opens the task details.
2. User enters a comment.
3. User submits the comment.
4. System validates the content.
5. System stores the comment.
6. System displays the comment.

**Postconditions:**
- The comment is associated with the task and its author.

---

## UC-10: View Dashboard

**Primary Actor:** Authenticated User

**Preconditions:**
- The user is authenticated.

**Main Flow:**
1. User opens the dashboard.
2. System identifies the selected workspace.
3. System retrieves relevant projects and tasks.
4. System calculates relevant progress statistics.
5. System displays the dashboard.

**Postconditions:**
- The user sees information they are authorized to access.

---

## 5. General Security Requirements

Every use case involving protected resources must enforce:

- Authentication.
- Authorization.
- Workspace data isolation.
- Input validation.
- Appropriate error handling.
- Data integrity.

Frontend restrictions alone must never be treated as authorization controls.

---

## 6. Future Use Cases

The following use cases will be specified during later releases:

- Real-time notifications.
- File attachments.
- Advanced analytics.
- CSV report generation.
- Email notifications.
- AI-assisted task summaries.

**End of Document.**