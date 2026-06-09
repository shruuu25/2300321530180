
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
