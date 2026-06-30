# Database Design (Simplified)

Stores used: **PostgreSQL** (Auth + User services), **MongoDB** (Chat service, CQRS-style).

---

## 1. Auth Service — PostgreSQL — `auth`

| Column | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| user_id | UUID (FK → users.id) | |
| password_hash | VARCHAR(255) | bcrypt/argon2 |
| created_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |

> If you ever support OAuth (Google etc.) alongside password login, add a `provider` column instead of assuming one row per user.

---

## 2. User Service — PostgreSQL (CQRS)

### Write model — `users` (source of truth)

| Column | Type | Notes |
|---|---|---|
| id | UUID (PK) | |
| username | VARCHAR(50) UNIQUE | |
| email | VARCHAR(255) UNIQUE | |
| display_name | VARCHAR(100) | |
| avatar_url | TEXT | |
| status | VARCHAR(20) | active / suspended / deleted |
| created_at | TIMESTAMPTZ | |
| updated_at | TIMESTAMPTZ | |

This is what you write to on signup/profile edits — normalized, constraints enforced (unique email/username), no extra fields.

### Read model — `user_search_view` (denormalized, for search/lookup)

| Column | Type | Notes |
|---|---|---|
| user_id | UUID (PK) | references `users.id` |
| username | VARCHAR(50) | |
| display_name | VARCHAR(100) | |
| avatar_url | TEXT | |
| status | VARCHAR(20) | |
| search_text | TEXT | combined `username + display_name`, indexed for fast lookup |

Indexed with a GIN/trigram index (`pg_trgm`) on `search_text` so "find user by name" queries are fast without touching the write table. Updated via the same event-driven sync pattern as the chat read model — any change to `users` publishes an event, a consumer updates `user_search_view`.

If search volume grows large, this read view can later move to Elasticsearch instead of staying in Postgres, without changing the write side at all.

### Login flow (email OR username + password)

1. Client sends `{ identifier, password }` — `identifier` can be email or username.
2. Auth Service queries User Service: `SELECT id FROM users WHERE email = $1 OR username = $1`.
3. Using the returned `id`, look up `auth.user_id = id` to get `password_hash`.
4. Verify password hash. If valid → issue JWT and return to client.
5. If invalid → reject.

---

## 3. Chat Service — MongoDB (CQRS)

Write model (source of truth, normalized) and read model (denormalized projection for the client) are kept separate and synced via events.

### Write model

**`conversations`**
```json
{
  "_id": "ObjectId",
  "type": "direct | group",
  "createdBy": "userId",
  "createdAt": "ISODate",
  "name": "Group name (if group)"
}
```

**`conversation_members`**
```json
{
  "_id": "ObjectId",
  "conversationId": "ObjectId",
  "userId": "userId1",
  "role": "admin | member",
  "joinedAt": "ISODate",
  "leftAt": "ISODate | null"
}
```
Splitting members into their own collection avoids messy array mutations on the conversation doc when roles change or members are added/removed, and makes "all groups user X admins" a simple query.

**`messages`**
```json
{
  "_id": "ObjectId",
  "conversationId": "ObjectId",
  "senderId": "userId",
  "type": "text | image | file | system",
  "content": "string",
  "attachments": [{ "url": "string", "mimeType": "string", "size": 12345 }],
  "status": "sent | delivered | read",
  "readBy": [{ "userId": "string", "readAt": "ISODate" }],
  "replyTo": "messageId (optional)",
  "createdAt": "ISODate",
  "editedAt": "ISODate",
  "deletedAt": "ISODate"
}
```

### Read model (query side — what the client actually fetches)

**`conversation_view`** (denormalized, rebuilt on writes, not edited directly)
```json
{
  "_id": "conversationId",
  "type": "direct | group",
  "name": "Group name (if group)",
  "participants": [
    { "userId": "userId1", "role": "admin" },
    { "userId": "userId2", "role": "member" }
  ],
  "lastMessageAt": "ISODate",
  "lastMessagePreview": "string"
}
```

### How sync works

Any write to `conversations` or `conversation_members` (new member, promote/kick, new message) publishes an event (via RabbitMQ, already in the architecture). A consumer updates `conversation_view` accordingly. This keeps writes fast and normalized while reads stay fast and flat — same pattern the Search Service already uses with Elasticsearch as a derived store.

---

## Summary

| Service | Store | Tables/Collections |
|---|---|---|
| Auth Service | PostgreSQL | `auth` |
| User Service (write) | PostgreSQL | `users` |
| User Service (read) | PostgreSQL | `user_search_view` |
| Chat Service (write) | MongoDB | `conversations`, `conversation_members`, `messages` |
| Chat Service (read) | MongoDB | `conversation_view` |
