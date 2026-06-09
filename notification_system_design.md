
# Stage 1

## Notification System Design

### Overview

This document defines the REST APIs, request and response structures, JSON schemas, and real-time notification mechanism for the Notification System.

## Core Actions

1. Create a notification
2. Get all notifications
3. Get notification by ID
4. Mark notification as read
5. Delete notification

## Notification Schema

```json
{
  "id": "uuid",
  "userId": "string",
  "title": "string",
  "message": "string",
  "type": "INFO",
  "isRead": false,
  "createdAt": "2026-06-09T10:00:00Z"
}
```

## API Endpoints

### Create Notification

Method: POST

Endpoint:

```http
/api/v1/notifications
```

Request Body:

```json
{
  "userId": "123",
  "title": "Interview Scheduled",
  "message": "Your interview is tomorrow",
  "type": "INFO"
}
```

Response:

```json
{
  "success": true,
  "message": "Notification created successfully"
}
```

### Get All Notifications

Method: GET

Endpoint:

```http
/api/v1/notifications
```

Response:

```json
{
  "success": true,
  "data": []
}
```

### Get Notification By ID

Method: GET

Endpoint:

```http
/api/v1/notifications/{id}
```

### Mark Notification As Read

Method: PATCH

Endpoint:

```http
/api/v1/notifications/{id}/read
```

Request Body:

```json
{
  "isRead": true
}
```

### Delete Notification

Method: DELETE

Endpoint:

```http
/api/v1/notifications/{id}
```

## Error Response

```json
{
  "success": false,
  "message": "Notification not found"
}
```

## Real-Time Notification Mechanism

WebSocket will be used for real-time notifications.

```text
Client <----> WebSocket Server <----> Notification Service
```

Whenever a new notification is created, the server immediately pushes the notification to connected users without requiring a page refresh.

## Assumptions

- Users are already authenticated.
- No login or registration APIs are required.
- All timestamps are stored in UTC format.
- Notifications are user specific.
- # Stage 2

## Database Choice

I would use PostgreSQL for storing notifications because it is reliable, easy to manage, and works well with structured data.

## Database Schema

Table Name: notifications

| Column | Type |
|----------|----------|
| id | UUID |
| user_id | VARCHAR(255) |
| title | VARCHAR(255) |
| message | TEXT |
| type | VARCHAR(50) |
| is_read | BOOLEAN |
| created_at | TIMESTAMP |

## Create Table Query

```sql
CREATE TABLE notifications (
  id UUID PRIMARY KEY,
  user_id VARCHAR(255) NOT NULL,
  title VARCHAR(255) NOT NULL,
  message TEXT NOT NULL,
  type VARCHAR(50) NOT NULL,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Queries

### Create Notification

```sql
INSERT INTO notifications(id,user_id,title,message,type)
VALUES(uuid_generate_v4(),'123','Interview Scheduled',
'Your interview is tomorrow','INFO');
```

### Get All Notifications

```sql
SELECT * FROM notifications
WHERE user_id='123';
```

### Get Notification By ID

```sql
SELECT * FROM notifications
WHERE id='notification-id';
```

### Mark Notification as Read

```sql
UPDATE notifications
SET is_read=TRUE
WHERE id='notification-id';
```

### Delete Notification

```sql
DELETE FROM notifications
WHERE id='notification-id';
```

## Problems When Data Increases

- Queries can become slower.
- Database storage will increase.
- Fetching notifications may take more time.

## Solutions

- Use indexing on user_id.
- Use pagination while fetching notifications.
- Archive old notifications.
- Scale the database when required.

## Index Query

```sql
CREATE INDEX idx_user_id
ON notifications(user_id);
```
