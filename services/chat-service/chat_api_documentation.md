# YoYo Chat - Chat Service API Specification

This document defines the REST API endpoints, HTTP methods, payloads, and WebSocket events for the **Chat Service (`chat-service`)**.

---

## 1. REST Routes (Grouped by Category)

### Group & Direct Chat Channels

#### Create Group Conversation
* **Route**: `POST /api/v1/chats/groups`
* **Description**: Creates a new group conversation with name, description, avatar, initial members, and privacy settings.
* **Payload**:
  ```json
  {
    "name": "Project YoYo",
    "bio": "Official development channel for YoYo Chat",
    "imageUrl": "https://storage.yoyo.chat/avatars/group-yoyo.png",
    "memberIds": ["user-emma", "user-noah"],
    "isPrivate": false
  }
  ```
* **Response**: `201 Created`

#### Fetch Chat Details
* **Route**: `GET /api/v1/chats/details/:conversationId`
* **Description**: Retrieves metadata details, bio, avatar, and settings of a specific chat (group or direct).
* **Response**:
  ```json
  {
    "id": "conv-2",
    "name": "Project YoYo",
    "bio": "Official development channel for YoYo Chat",
    "imageUrl": "https://storage.yoyo.chat/avatars/group-yoyo.png",
    "type": "group",
    "isPrivate": false,
    "createdBy": "user-alex",
    "createdAt": "2026-07-01T08:00:00Z"
  }
  ```

#### Fetch Group Participants
* **Route**: `GET /api/v1/chats/:conversationId/participants`
* **Description**: Retrieves the list of participants/members in a group chat.
* **Response**:
  ```json
  [
    {
      "id": "user-emma",
      "username": "emma_t",
      "fullName": "Emma Thompson",
      "avatar": "https://...",
      "role": "member"
    }
  ]
  ```

#### Update Group Details
* **Route**: `PATCH /api/v1/chats/groups/:conversationId`
* **Description**: Updates group details such as name, bio, avatar image, or updates the member list.
* **Payload**:
  ```json
  {
    "name": "YoYo Front Team",
    "bio": "Updated front-end team discussion bio",
    "imageUrl": "https://storage.yoyo.chat/avatars/group-yoyo-new.png",
    "addMemberIds": ["user-sophia"],
    "removeMemberIds": []
  }
  ```
* **Response**: `200 OK`

#### Create Direct Conversation
* **Route**: `POST /api/v1/chats`
* **Description**: Starts a new direct message conversation channel with a single user contact.
* **Payload**:
  ```json
  {
    "recipientId": "user-emma"
  }
  ```
* **Response**: `201 Created`

#### Lists Conversation Previews
* **Route**: `GET /api/v1/chats`
* **Description**: Lists active user direct/group conversation previews (with last message previews, unread counts, and user presence states).
* **Response**:
  ```json
  [
    {
      "id": "conv-1",
      "name": "Emma Thompson",
      "type": "direct",
      "avatar": "https://...",
      "lastMessage": "Hey Alex! Let's sync tomorrow.",
      "lastMessageTime": "2026-07-07T11:00:00Z",
      "unreadCount": 2,
      "isOnline": true
    }
  ]
  ```

#### Mark Messages as Read
* **Route**: `PATCH /api/v1/chats/:conversationId/read`
* **Description**: Marks all incoming messages in the conversation as read (persists state to DB).
* **Response**: `200 OK`

#### Delete / Leave Chat
* **Route**: `DELETE /api/v1/chats/:conversationId`
* **Description**: Deletes a conversation history locally or leaves a group conversation room.
* **Response**: `200 OK`

---

### Messages, Media & Uploads

#### Fetch Paginated Messages
* **Route**: `GET /api/v1/chats/messages/:conversationId`
* **Description**: Retrieves paginated historical messages list.
* **Query Parameters**: `beforeTimestamp=2026-07-07T00:00:00Z&limit=50`
* **Response**:
  ```json
  [
    {
      "id": "msg-123",
      "senderId": "user-emma",
      "type": "text",
      "content": "Hey Alex! Let's sync tomorrow.",
      "createdAt": "2026-07-07T11:00:00Z",
      "replyToMessageId": "msg-111",
      "attachments": []
    }
  ]
  ```

#### Send Message
* **Route**: `POST /api/v1/chats/messages/:conversationId`
* **Description**: Sends a text message, image, or file attachment.
* **Payload**:
  ```json
  {
    "type": "text",
    "content": "Sounds good!",
    "replyToMessageId": "msg-123",
    "attachments": [
      {
        "url": "https://...",
        "mimeType": "image/png",
        "size": 250000,
        "name": "screenshot.png"
      }
    ]
  }
  ```
* **Response**: `201 Created`

#### Edit Message
* **Route**: `PATCH /api/v1/chats/messages/:messageId`
* **Description**: Edits content of an existing message.
* **Payload**:
  ```json
  {
    "content": "Sounds great!"
  }
  ```
* **Response**: `200 OK`

#### Delete Message
* **Route**: `DELETE /api/v1/chats/messages/:messageId`
* **Description**: Deletes a specific message.
* **Response**: `200 OK`

#### File Upload
* **Route**: `POST /api/v1/chats/upload`
* **Description**: Uploads image/file attachment.
* **Content-Type**: `multipart/form-data`
* **Response**:
  ```json
  {
    "url": "https://storage.yoyo.chat/files/uuid.png",
    "mimeType": "image/png",
    "size": 250000,
    "name": "uuid.png"
  }
  ```

---

### History & Bookmarks

#### Fetch Call History
* **Route**: `GET /api/v1/calls`
* **Description**: Retrieves call logs history (incoming, outgoing, missed) for the logged-in user.
* **Response**:
  ```json
  [
    {
      "id": "call-1",
      "type": "incoming",
      "name": "Emma Thompson",
      "time": "2 hours ago"
    }
  ]
  ```

#### Fetch Bookmarks
* **Route**: `GET /api/v1/bookmarks`
* **Description**: Retrieves user's saved/bookmarked files and links.
* **Response**:
  ```json
  [
    {
      "id": "bmark-1",
      "filename": "Figma-Design-System.fig",
      "source": "Emma Thompson chat"
    }
  ]
  ```

---

### Anonymous Chat Pairing

#### Pair with Stranger
* **Route**: `POST /api/v1/chats/anonymous/pair`
* **Description**: Requests the system to match the user with an online stranger.
* **Response**:
  ```json
  {
    "anonymousChatId": "anon-5682",
    "partnerMaskColor": "#a855f7"
  }
  ```

#### Leave Anonymous Chat
* **Route**: `DELETE /api/v1/chats/anonymous/:anonymousChatId`
* **Description**: Closes the anonymous chat session.
* **Response**: `200 OK`

#### Report Partner
* **Route**: `POST /api/v1/chats/anonymous/:anonymousChatId/report`
* **Description**: Submits a safety violation report against the anonymous partner.
* **Payload**:
  ```json
  {
    "reason": "Harassment"
  }
  ```
* **Response**: `200 OK`

---

### Administrative Group Controls

#### Fetch Group List (Admin)
* **Route**: `GET /api/v1/admin/groups`
* **Description**: Queries all group chats (with search filters by group name, type, and status).
* **Query Parameters**: `page=1&limit=5&search=Team&type=public&status=active`
* **Response**:
  ```json
  {
    "groups": [
      {
        "id": "group-1",
        "name": "Design Team",
        "type": "public",
        "membersCount": 8,
        "status": "active",
        "createdDate": "2026-06-18"
      }
    ],
    "totalCount": 25,
    "totalPages": 5
  }
  ```

#### Toggle Group Restriction (Admin)
* **Route**: `PATCH /api/v1/admin/groups/:groupId/status`
* **Description**: Toggles group status between `"active"` and `"restricted"`.
* **Payload**:
  ```json
  {
    "status": "restricted"
  }
  ```
* **Response**: The updated group object:
  ```json
  {
    "id": "group-1",
    "name": "Design Team",
    "type": "public",
    "membersCount": 8,
    "status": "restricted",
    "createdDate": "2026-06-18"
  }
  ```

---

## 2. Real-time Gateway WebSocket Events

### Client-Sent Events
* **`message:send`** — Sends a real-time message to a specific conversation
* **`user:typing`** — Broadcasts active typing state to conversation participants
* **`message:read`** — Marks all incoming messages in a conversation as read
* **`user:presence_update`** — Sets user network status manually (e.g. online, offline, away)

### Server-Emitted Events
* **`message:new`** — Notifies client of a newly received message
* **`message:edited`** — Broadcasts updated text of a message to trigger inline bubble refreshes
* **`message:deleted`** — Informs conversation participants that a message was deleted
* **`message:read_sync`** — Syncs read receipts ticks to conversation participants in real-time
* **`user:presence_sync`** — Broadcasts presence status change of contacts

---

## 3. Chat Service Route Summary

### User - Conversations & Groups
* `GET` `/api/v1/chats` — Lists user direct/group conversation previews
* `POST` `/api/v1/chats` — Starts a new direct message conversation channel
* `POST` `/api/v1/chats/groups` — Creates a new group conversation
* `GET` `/api/v1/chats/details/:conversationId` — Retrieves metadata details of a chat (group or direct)
* `GET` `/api/v1/chats/:conversationId/participants` — Retrieves the list of participants/members in a group chat
* `PATCH` `/api/v1/chats/groups/:conversationId` — Updates group details (e.g. name, description, avatar or members list)
* `PATCH` `/api/v1/chats/:conversationId/read` — Marks all messages in the conversation as read (persists to DB)
* `DELETE` `/api/v1/chats/:conversationId` — Deletes or leaves a conversation room

### User - Messages & Attachments
* `GET` `/api/v1/chats/messages/:conversationId` — Retrieves paginated historical messages list
* `POST` `/api/v1/chats/messages/:conversationId` — Sends a text message, image, or file attachment
* `PATCH` `/api/v1/chats/messages/:messageId` — Edits content of an existing message
* `DELETE` `/api/v1/chats/messages/:messageId` — Deletes a specific message
* `POST` `/api/v1/chats/upload` — Uploads file/image attachment using form-data

### User - History & Bookmarks
* `GET` `/api/v1/calls` — Retrieves call logs history (incoming, outgoing, missed)
* `GET` `/api/v1/bookmarks` — Retrieves user's saved/bookmarked files and links

### User - Anonymous Chat Pairing
* `POST` `/api/v1/chats/anonymous/pair` — Matches the user with an online stranger
* `DELETE` `/api/v1/chats/anonymous/:anonymousChatId` — Closes the active anonymous chat session
* `POST` `/api/v1/chats/anonymous/:anonymousChatId/report` — Submits a safety violation report against the anonymous partner

### Admin - Group Controls
* `GET` `/api/v1/admin/groups` — Queries all group chats (with name, type, and status filters)
* `PATCH` `/api/v1/admin/groups/:groupId/status` — Toggles group status between `"active"` and `"restricted"`
