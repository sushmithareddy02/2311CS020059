# Notification System Design

# Stage 1

## Overview

The notification system is used to send important updates to users. It allows users to receive, read, delete, and manage notifications. Admins can also send notifications to individual users or to all users.

---

## Authentication

All APIs require a valid JWT token.

```
Authorization: Bearer <jwt_token>
```

Only users with **Admin** privileges can create or broadcast notifications.

---

## Notification Model

```json
{
  "id":"uuid",
  "title":"Interview Schedule",
  "message":"Your interview is scheduled for tomorrow.",
  "type":"placement",
  "priority":"medium",
  "sender":"admin001",
  "receiver":"student101",
  "read":false,
  "createdAt":"2026-07-01T09:00:00Z"
}
```

---

## API Endpoints

These APIs allow users to view and manage notifications.

### Get Notifications

```http
GET /notifications?page=1&size=20
```

Returns all notifications with pagination.

```json
{
  "items":[
    {
      "id":"101",
      "title":"Interview Schedule",
      "read":false
    }
  ],
  "total":15,
  "unread":4
}
```

---

### Get Unread Notifications

```http
GET /notifications/unread
```

Returns only unread notifications.

---

### Get Unread Count

```http
GET /notifications/unread-count
```

```json
{
  "count":4
}
```

---

### Mark Notification as Read

```http
PATCH /notifications/{id}
```

```json
{
  "status":"success"
}
```

---

### Mark All as Read

```http
PATCH /notifications/read-all
```

Marks every unread notification as read.

---

### Delete Notification

```http
DELETE /notifications/{id}
```

Removes a notification from the user's list.

---

### Create Notification (Admin)

```http
POST /notifications
```

```json
{
  "receiver":"student101",
  "title":"Offer Letter",
  "message":"Congratulations!",
  "type":"placement"
}
```

---

### Broadcast Notification

```http
POST /notifications/broadcast
```

```json
{
  "users":"all",
  "title":"Holiday Notice",
  "message":"Campus closed tomorrow."
}
```

Broadcast is useful for sending the same notification to multiple users.

---

## Real-Time Updates

Socket.IO is used so users receive notifications instantly without refreshing the page.

```javascript
const socket = io("https://server.com",{
    auth:{
        token:"<jwt_token>"
    }
});

socket.on("newNotification",(notification)=>{
    console.log(notification);
});
```

If Socket.IO is unavailable, the client checks for new notifications every 30 seconds.

```http
GET /notifications/unread-count
```

---

# Stage 2

## Database

PostgreSQL is used because notification data is structured and requires reliable storage with fast queries.

---

## Database Tables

### notifications

Stores the notification details.

| Column | Type |
|---------|------|
| id | UUID |
| title | TEXT |
| message | TEXT |
| type | VARCHAR |
| priority | VARCHAR |
| sender_id | UUID |
| created_at | TIMESTAMP |

### user_notifications

Stores which user received the notification and its read status.

| Column | Type |
|---------|------|
| notification_id | UUID |
| user_id | UUID |
| is_read | BOOLEAN |

---

## SQL Schema

```sql
CREATE TABLE notifications(
 id UUID PRIMARY KEY,
 title TEXT,
 message TEXT,
 type VARCHAR(30),
 priority VARCHAR(20),
 sender_id UUID,
 created_at TIMESTAMP
);

CREATE TABLE user_notifications(
 notification_id UUID,
 user_id UUID,
 is_read BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_user_read
ON user_notifications(user_id,is_read);
```

---

## Common Queries

### Create Notification

```sql
INSERT INTO notifications(title,message,type,priority,sender_id)
VALUES($1,$2,$3,$4,$5);
```

### Assign Notification to User

```sql
INSERT INTO user_notifications(notification_id,user_id)
VALUES($1,$2);
```

### Fetch Notifications

```sql
SELECT n.title,
       n.message,
       n.created_at,
       u.is_read
FROM notifications n
JOIN user_notifications u
ON n.id=u.notification_id
WHERE u.user_id=$1
ORDER BY n.created_at DESC
LIMIT 20;
```

### Mark as Read

```sql
UPDATE user_notifications
SET is_read=TRUE
WHERE notification_id=$1
AND user_id=$2;
```

### Delete Notification

```sql
DELETE FROM user_notifications
WHERE notification_id=$1
AND user_id=$2;
```

### Unread Count

```sql
SELECT COUNT(*)
FROM user_notifications
WHERE user_id=$1
AND is_read=FALSE;
```

---

# Stage 3

## Query Optimization

The existing query works correctly but becomes slower as the number of notifications increases.

### Existing Query

```sql
SELECT *
FROM notifications
WHERE student_id=1042
AND is_read=FALSE
ORDER BY created_at;
```

### Optimized Query

Instead of selecting every column, retrieve only the required fields.

```sql
SELECT id,title,message,created_at
FROM notifications
WHERE student_id=1042
AND is_read=FALSE
ORDER BY created_at DESC;
```

### Index

```sql
CREATE INDEX idx_student_read
ON notifications(student_id,is_read,created_at DESC);
```

Using an index reduces the time taken to search and sort records.

### Placement Notifications

```sql
SELECT student_id,title
FROM notifications
WHERE type='placement'
AND created_at>=CURRENT_DATE-INTERVAL '7 days';
```

---

# Stage 4

## Performance Improvements

As the number of users grows, the system should be optimized for faster responses and lower database load.

### Pagination

```http
GET /notifications?page=1&size=20
```

Loads notifications in small batches.

---

### Redis Cache

```
Client
   |
 Redis
   |
PostgreSQL
```

Redis stores frequently accessed data and reduces database queries.

---

### Socket.IO

```javascript
socket.on("newNotification",(data)=>{
    console.log(data);
});
```

New notifications are delivered instantly.

---

### Background Queue

```javascript
notificationQueue.add({
    userId:101,
    title:"Placement Drive"
});
```

Background workers process bulk notifications without slowing down the API.

---

## Summary

| Feature | Purpose |
|---------|---------|
| Pagination | Fetch fewer records |
| Redis Cache | Faster data access |
| Socket.IO | Real-time notifications |
| Background Queue | Handle bulk requests efficiently |
# Stage 5

## Problems in Current Implementation

The current pseudocode processes each student one by one.

```text
for each student
    send_email()
    save_to_db()
    push_to_app()
```

This approach has a few issues:

- If `send_email()` fails, the remaining students will not receive notifications.
- The API waits until all 50,000 students are processed.
- Database operations and email sending are tightly coupled.
- A failure in one step can stop the entire process.

---

## What if 200 Emails Fail?

The notifications already saved in the database should not be removed.

Only the failed email requests should be retried.

A retry queue can be used to resend emails until they are delivered successfully.

---

## Should DB Save and Email Happen Together?

**No.**

Saving the notification and sending the email should be handled separately.

- First save the notification in PostgreSQL.
- Push the notification to the app using Socket.IO.
- Add the email request to a background queue.

This makes the API faster and avoids losing notifications if the email service is unavailable.

---

## Improved Flow

```
HR
 |
POST /notifications/broadcast
 |
Save Notification (PostgreSQL)
 |
Push to App (Socket.IO)
 |
Add Email Job (Queue)
 |
Worker
 |
Send Email
```

---

## Revised Pseudocode

```javascript
function notifyAll(studentIds, message) {

    // Save notification once
    const notificationId = saveNotification(message);

    for (const studentId of studentIds) {

        // Store notification for user
        assignNotification(notificationId, studentId);

        // Send in-app notification
        pushToApp(studentId, message);

        // Queue email
        emailQueue.add({
            studentId,
            message
        });
    }

    return {
        status: "Success"
    };
}
```

---

## Email Worker

```javascript
emailQueue.process(async(job) => {

    try{
        await sendEmail(job.studentId, job.message);
    }
    catch(error){
        emailQueue.retry(job);
    }

});
```

---

## Benefits

| Feature | Benefit |
|---------|---------|
| Queue | Faster API response |
| Retry Mechanism | Failed emails are resent |
| PostgreSQL | Notifications are safely stored |
| Socket.IO | Instant in-app notification |
| Separate Email Service | Email failure does not affect notifications |
