# Epic "Project Management (backend)"
## Overview

Implemented complete Projects feature for the startup investment platform, including CRUD API, file attachments, FSM-based status management, and asynchronous notification system.

---

## Completed Tasks

### ✅ Task 1: Data Model & Migrations

**Delivered:**
- `Project` model with FSM status field, soft delete, funding tracking
- `ProjectAttachment` model for images and documents
- `ProjectAudit` model for change history
- 5 database migrations applied cleanly

---

### ✅ Task 2: CRUD API

**Delivered:**
- 6 REST endpoints: Create, List, Retrieve, Update, Partial Update, Delete
- Custom permissions: `IsOwnerOrReadOnly`, `IsStartupOwner`
- 3 serializers optimized for different use cases
- Pagination support

**Endpoints:**
```
POST   /api/startups/{id}/projects/     - Create (owner only)
GET    /api/startups/{id}/projects/     - List (public/filtered)
GET    /api/projects/{id}/               - Retrieve detail
PATCH  /api/projects/{id}/               - Partial update (owner)
PUT    /api/projects/{id}/               - Full update (owner)
DELETE /api/projects/{id}/               - Soft delete (owner)
```

**Permissions:**
- Public read access for `visibility=public` projects
- Owner-only write access
- Authentication required for create/update/delete
---

### ✅ Task 3: Attachments & Uploads

**Delivered:**
- Multipart form-data upload support (Option B)
- File validation: type (images/documents) and size (max 10MB)
- Auto-detect file type from extension
- Multiple files support with captions and ordering
- Full URLs in API responses

**Supported Formats:**
- **Images:** .jpg, .jpeg, .png, .gif, .webp (with PIL verification)
- **Documents:** .pdf, .doc, .docx

**Storage:**
- Dev: Local storage (`/media/project_attachments/`)
- Prod: Ready for S3 integration

**API Usage:**
```http
POST /api/startups/{id}/projects/
Content-Type: multipart/form-data

```

---

### ✅ Task 4: Business Rules & Status Transitions

**Delivered:**
- FSM state machine with django-fsm
- 5 states with controlled transitions
- Auto-funding logic
- Overfunding validation
- Status update API endpoint

**Status Flow:**
```
idea → mvp → fundraising → funded
  ↓      ↓         ↓          ↓
  └──────┴─────────┴──────→ closed
```

**Business Rules:**
- Only valid transitions allowed (with clear error messages)
- Auto-transition to `funded` when `raised_amount >= target_amount`
- Overfunding blocked unless `allow_overfunding=True`
- `funded_at` timestamp recorded automatically
- Force override option for admins

**API:**
```http
PATCH /api/projects/{id}/status/
{
  "status": "fundraising",
  "force": false
}
```

---

### ✅ Task 5: Notifications & Event Publishing

**Delivered:**
- Celery-based asynchronous notification system
- Django signals for project events
- Notification DB entries for followers
- Email templates (HTML + TXT)
- Notification management API

**Architecture:**
```
Project Event → Django Signal → Celery Task → Notification DB + Email
```

**Supported Events:**
- Project created (public visibility)
- Status changed to `fundraising`
- Status changed to `funded`

**Components:**
- **Celery tasks:** `send_project_notification`, `send_notification_email_task`
- **Email templates:** 3 templates (created, fundraising, funded)
- **Email testing:** MailHog integration (dev)
- **Notification API:** List, mark read, mark all read

**Features:**
- Asynchronous processing (non-blocking)
- Retry logic with fixed delays (60s)
- HTML + plain text emails
- Bulk notification creation

**Notification API:**
```
GET    /api/notifications/                - List user notifications
PATCH  /api/notifications/{id}/mark-read/ - Mark as read
POST   /api/notifications/mark-all-read/  - Mark all as read
```
