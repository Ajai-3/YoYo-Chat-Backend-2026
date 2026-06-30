# Application Features & API Documentation

## 1. Features List

### Auth
- Register (email + username + display name)
- Verify user (token, password) — email, username, display name embedded in token
- Resend verify link
- Login (email or username + password)
- Logout
- Forgot password (send reset link/OTP)
- Reset password
- Change password (while logged in)

### User / Profile
- View own profile
- Edit profile (display name, avatar)
- Search users (by username/display name)
- Deactivate/delete account (status → suspended/deleted)
- Add/remove contact
- Block/unblock user

### Conversations (Direct)
- Start a direct conversation
- View conversation list (last message preview, last message time)
- Delete/leave a direct conversation

### Groups
- Create group
- Rename group
- Add member to group
- Remove member from group
- Leave group
- Promote member to admin
- Demote admin to member
- Delete group (admin only)
- View group members list

### Messages
- Send text message
- Send message with attachment (image/file)
- Edit message
- Delete message (soft delete, `deletedAt`)
- Reply to a message (`replyTo`)
- Mark message as delivered
- Mark message as read (`readBy`)
- Typing indicator
- Load message history (pagination)

### Search
- Search users
- Search messages/conversations (Elasticsearch-backed, if kept)

---

## 2. API Documentation

Base URL: `/api/v1`
Auth: routes marked **🔒** require a valid JWT (`Authorization: Bearer <token>`).

### Auth Service

| Method | Route | Description |
|---|---|---|
| POST | `/auth/register` | Register with email, username, display name, password |
| GET | `/auth/verify?token=...` | Verify account using token (decodes email/username/display name) |
| POST | `/auth/resend-verification` | Resend verification email/link |
| POST | `/auth/login` | Login with `{ identifier, password }` (identifier = email or username) |
| POST | `/auth/logout` 🔒 | Logout, invalidate current session/token |
| POST | `/auth/forgot-password` | Send reset link/OTP to email |
| POST | `/auth/reset-password` | Reset password using token/OTP + new password |
| POST | `/auth/change-password` 🔒 | Change password (requires current password) |

### User / Profile Service

| Method | Route | Description |
|---|---|---|
| GET | `/users/me` 🔒 | Get own profile |
| PATCH | `/users/me` 🔒 | Edit profile (display name, avatar) |
| GET | `/users/search?q=...` 🔒 | Search users by username/display name |
| DELETE | `/users/me` 🔒 | Deactivate/delete own account |
| POST | `/users/contacts/{userId}` 🔒 | Add contact |
| DELETE | `/users/contacts/{userId}` 🔒 | Remove contact |
| POST | `/users/block/{userId}` 🔒 | Block a user |
| DELETE | `/users/block/{userId}` 🔒 | Unblock a user |

### Conversation Service (Direct)

| Method | Route | Description |
|---|---|---|
| POST | `/conversations/direct` 🔒 | Start a direct conversation with a user |
| GET | `/conversations` 🔒 | View conversation list (read model: `conversation_view`) |
| DELETE | `/conversations/{conversationId}` 🔒 | Delete/leave a direct conversation |

### Group Service

| Method | Route | Description |
|---|---|---|
| POST | `/groups` 🔒 | Create group |
| PATCH | `/groups/{groupId}` 🔒 | Rename group |
| POST | `/groups/{groupId}/members` 🔒 | Add member to group |
| DELETE | `/groups/{groupId}/members/{userId}` 🔒 | Remove member from group |
| POST | `/groups/{groupId}/leave` 🔒 | Leave group |
| PATCH | `/groups/{groupId}/members/{userId}/promote` 🔒 | Promote member to admin |
| PATCH | `/groups/{groupId}/members/{userId}/demote` 🔒 | Demote admin to member |
| DELETE | `/groups/{groupId}` 🔒 | Delete group (admin only) |
| GET | `/groups/{groupId}/members` 🔒 | View group members list |

### Message Service

| Method | Route | Description |
|---|---|---|
| POST | `/conversations/{conversationId}/messages` 🔒 | Send text message |
| POST | `/conversations/{conversationId}/messages/attachment` 🔒 | Send message with attachment (image/file) |
| PATCH | `/messages/{messageId}` 🔒 | Edit message |
| DELETE | `/messages/{messageId}` 🔒 | Delete message (soft delete) |
| POST | `/messages/{messageId}/reply` 🔒 | Reply to a message |
| PATCH | `/messages/{messageId}/delivered` 🔒 | Mark message as delivered |
| PATCH | `/messages/{messageId}/read` 🔒 | Mark message as read |
| WS | `/ws/typing` 🔒 | Typing indicator (via Socket Gateway, not REST) |
| GET | `/conversations/{conversationId}/messages?cursor=...&limit=...` 🔒 | Load message history (paginated) |

### Search Service

| Method | Route | Description |
|---|---|---|
| GET | `/search/users?q=...` 🔒 | Search users |
| GET | `/search/messages?q=...&conversationId=...` 🔒 | Search messages/conversations (Elasticsearch-backed) |

---

## Notes
- Real-time events (typing, message delivery, presence) go through the **Socket Gateway** via WebSocket, not plain REST.
- `verify`, `resend-verification`, `forgot-password`, and `reset-password` routes are intentionally unauthenticated (pre-login).
- Group admin checks (`promote`, `demote`, `delete group`) should be enforced server-side against `conversation_members.role`, not trusted from client input.
