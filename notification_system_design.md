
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
# Stage 3

## Query Analysis

```sql
SELECT * FROM notifications
WHERE studentID = 1042
AND isRead = false
ORDER BY createdAt ASC;
```

The query is correct because it fetches unread notifications of a student.

The query may become slow when the number of notifications increases because the database has to check many rows before finding matching records.

A better approach is to create an index on studentID, isRead and createdAt.

```sql
CREATE INDEX idx_notification_search
ON notifications(studentID, isRead, createdAt);
```

Without an index, the database may perform a full table scan.

Adding indexes on every column is not a good idea because it increases storage and slows down insert and update operations.

To find students who received placement notifications in the last 7 days:

```sql
SELECT DISTINCT studentID
FROM notifications
WHERE notificationType = 'Placement'
AND createdAt >= CURRENT_DATE - INTERVAL '7 days';
```
# Stage 4

When notifications are fetched on every page load, the database receives many repeated requests. This can reduce performance and increase response time.

To improve performance:

1. Use caching for frequently accessed notifications.
2. Use pagination instead of loading all notifications.
3. Fetch only unread or recent notifications.
4. Add proper indexes on commonly used columns.
5. Use WebSocket for real-time updates instead of repeated API calls.

Trade-offs:

- Caching improves speed but requires extra memory.
- Pagination reduces database load but users need multiple requests to see all records.
- WebSocket provides real-time updates but is more complex to manage.

Using a combination of indexing, caching, pagination and WebSocket can significantly improve the performance of the notification system.

# Stage 5

## Issues in Current Implementation

The current implementation processes notifications one by one. If email delivery fails in the middle, some students receive notifications while others do not.

The process is also slow because email sending, database insertion, and app notifications are executed sequentially.

## Improved Design

Notifications should be processed using a queue and background workers.

## Revised Pseudocode

```text
function notify_all(student_ids, message):

    create_notification_job(student_ids, message)

worker():

    while jobs_available:

        job = get_next_job()

        for student_id in job.student_ids:

            save_to_db(student_id, message)

            send_email(student_id, message)

            push_to_app(student_id, message)
```

## Failure Handling

Failed email deliveries should be retried automatically.

Failed operations should be logged for monitoring and debugging.

## Database Save and Email Processing

Notification data should be stored in the database first.

Email delivery should be handled separately by background workers.

This prevents data loss when the email service is unavailable.

## Benefits

- Faster processing
- Better reliability
- Easy retry mechanism
- Improved scalability
- Reduced server load

-  ## Stage 6

### Priority Inbox - Approach

Top N unread notifications ko priority ke basis pe dikhana hai.

**Priority Formula:**
- Score = Type Weight × 1000 + Recency Score
- Recency Score = max(0, 999 - age_in_seconds)

**Type Weights:**
| Type | Weight |
|------|--------|
| Placement | 3 |
| Result | 2 |
| Event | 1 |

**Example:**
- Placement (2 sec ago) → Score: 3997 ✅ Top
- Result (5 sec ago) → Score: 2994
- Event (1 sec ago) → Score: 1998

**Maintaining Top 10 Efficiently:**
Jab nayi notification aati hai, use priority queue (min-heap) me insert karo size 10 ke saath. Agar nayi notification ka score heap ke minimum se bada ho, minimum ko remove karke nayi insert karo. This gives O(log N) insertion instead of re-sorting entire list.

**Code File:** `stage6_priority_inbox.js`
