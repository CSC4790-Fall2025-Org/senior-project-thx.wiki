# API Documentation

## Overview

This document describes the REST API endpoints for the booking service platform. The API supports user profiles, service management, and booking operations.

## Authentication

The API uses a flexible authentication system with the following priority:

1. **Django authenticated user** - Standard session/token authentication
2. **Header-based user ID** - `X-User-Id` or `userId` header
3. **Demo user mode** - `X-Demo-User` header or `?demo=` query parameter
4. **Default demo user** - Fallback for unauthenticated requests

### Common Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `Authorization` | string | Optional | Standard authentication token |
| `X-User-Id` | integer | Optional | User ID for header-based authentication |
| `userId` | integer | Optional | Alternative user ID header |
| `X-Demo-User` | string | Optional | Activate demo user mode |
| `Content-Type` | string | Varies | `application/json`, `multipart/form-data`, etc. |

---

## Endpoints

### 1. User Profile

#### GET `/api/profile/me/`

Get the current user's profile information along with their services.

**Authentication:** Optional (falls back to demo user)

**Request Headers:**
```
X-User-Id: <user_id> (optional)
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "John Doe",
  "bio": "Professional service provider",
  "profile_picture": "https://example.com/media/profiles/pic.jpg",
  "services": [
    {
      "id": 1,
      "name": "Haircut",
      "type": "Beauty",
      "description": "Professional haircut service",
      "price": "50.00",
      "duration": 60,
      "images": [],
      "availability": []
    }
  ]
}
```

---

#### PATCH `/api/profile/me/`

Update the current user's profile information.

**Authentication:** Optional (falls back to demo user)

**Request Headers:**
```
Content-Type: application/json
# OR
Content-Type: multipart/form-data
```

**Request Body (JSON):**
```json
{
  "name": "Jane Doe",
  "bio": "Updated bio text",
  "email": "newemail@example.com"
}
```

**Request Body (Multipart):**
```
name: Jane Doe
bio: Updated bio text
profile_picture: <file>
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "email": "newemail@example.com",
  "name": "Jane Doe",
  "bio": "Updated bio text",
  "profile_picture": "https://example.com/media/profiles/new_pic.jpg",
  "services": [...]
}
```

**Error Response:** `400 Bad Request`
```json
{
  "detail": "Invalid data",
  "errors": {
    "email": ["Enter a valid email address."]
  }
}
```

---

### 2. Services

#### GET `/api/services/`

List all services with optional filtering.

**Authentication:** Not required

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tag` | string | Optional | Filter by service type (case-insensitive) |
| `name` | string | Optional | Filter by service name (case-insensitive, partial match) |

**Example Request:**
```
GET /api/services/?tag=Beauty&name=hair
```

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "name": "Haircut & Styling",
    "type": "Beauty",
    "description": "Professional haircut with styling",
    "price": "50.00",
    "duration": 60,
    "user": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com"
    },
    "images": [
      {
        "id": 1,
        "image": "https://example.com/media/services/haircut.jpg",
        "created_at": "2025-10-15T10:30:00Z"
      }
    ],
    "availability": [
      {
        "id": 1,
        "date": "2025-11-01",
        "start_time": "09:00:00",
        "end_time": "10:00:00",
        "is_booked": false
      }
    ]
  }
]
```

---

#### POST `/api/services/`

Create a new service.

**Authentication:** Required

**Request Headers:**
```
Content-Type: application/json
# OR
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

**Request Body (JSON):**
```json
{
  "name": "Massage Therapy",
  "type": "Wellness",
  "description": "60-minute therapeutic massage",
  "price": "80.00",
  "duration": 60,
  "availability": [
    {
      "date": "2025-11-01",
      "start_time": "09:00:00",
      "end_time": "10:00:00"
    }
  ]
}
```

**Request Body (Multipart):**
```
name: Massage Therapy
type: Wellness
description: 60-minute therapeutic massage
price: 80.00
duration: 60
images: <file1>
images: <file2>
availability: [{"date": "2025-11-01", "start_time": "09:00:00", "end_time": "10:00:00"}]
```

**Response:** `201 Created`
```json
{
  "id": 2,
  "name": "Massage Therapy",
  "type": "Wellness",
  "description": "60-minute therapeutic massage",
  "price": "80.00",
  "duration": 60,
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "images": [],
  "availability": [
    {
      "id": 2,
      "date": "2025-11-01",
      "start_time": "09:00:00",
      "end_time": "10:00:00",
      "is_booked": false
    }
  ]
}
```

**Error Response:** `401 Unauthorized`
```json
{
  "detail": "Authentication required."
}
```

---

#### GET `/api/services/{id}/`

Retrieve details of a specific service.

**Authentication:** Not required

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Service ID |

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Haircut & Styling",
  "type": "Beauty",
  "description": "Professional haircut with styling",
  "price": "50.00",
  "duration": 60,
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "images": [],
  "availability": []
}
```

**Error Response:** `404 Not Found`
```json
{
  "detail": "Not found."
}
```

---

#### PATCH `/api/services/{id}/`

Update an existing service.

**Authentication:** Required

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Service ID |

**Request Headers:**
```
Content-Type: application/json
# OR
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

**Request Body (JSON - Partial Update):**
```json
{
  "price": "60.00",
  "description": "Updated description",
  "availability": [
    {
      "date": "2025-11-02",
      "start_time": "10:00:00",
      "end_time": "11:00:00"
    }
  ]
}
```

**Notes:**
- All fields are optional for partial updates
- If `availability` is provided, it **replaces** all existing availability slots
- If `images` are uploaded, they are **added** to existing images

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Haircut & Styling",
  "type": "Beauty",
  "description": "Updated description",
  "price": "60.00",
  "duration": 60,
  "user": {...},
  "images": [],
  "availability": [
    {
      "id": 3,
      "date": "2025-11-02",
      "start_time": "10:00:00",
      "end_time": "11:00:00",
      "is_booked": false
    }
  ]
}
```

**Error Response:** `401 Unauthorized`
```json
{
  "detail": "Authentication required."
}
```

---

#### DELETE `/api/services/{id}/`

Delete a service.

**Authentication:** Required

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Service ID |

**Response:** `204 No Content`

**Error Response:** `401 Unauthorized`
```json
{
  "detail": "Authentication required."
}
```

---

### 3. Service Images

#### GET `/api/service-images/{id}/`

Retrieve information about a specific service image.

**Authentication:** Not required

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Service image ID |

**Response:** `200 OK`
```json
{
  "id": 1,
  "image": "https://example.com/media/services/image.jpg",
  "service": 1,
  "created_at": "2025-10-15T10:30:00Z"
}
```

---

#### DELETE `/api/service-images/{id}/`

Delete a service image.

**Authentication:** Check your permission classes (add if needed)

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Service image ID |

**Response:** `204 No Content`

**Notes:**
- Deletes both the database record and the file from storage
- Consider adding permission checks to ensure only service owners can delete images

---

### 4. Bookings

#### GET `/api/bookings/`

List bookings for the current user.

**Authentication:** Optional (falls back to demo user)

**Request Headers:**
```
X-Bookings-Role: client | provider (optional)
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `role` | string | Optional | `client` (default) or `provider` |

**Role Behavior:**
- `client`: Returns bookings made by the current user
- `provider`: Returns bookings for services provided by the current user

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "service": {
      "id": 1,
      "name": "Haircut & Styling",
      "type": "Beauty",
      "price": "50.00"
    },
    "time": {
      "id": 1,
      "date": "2025-11-01",
      "start_time": "09:00:00",
      "end_time": "10:00:00"
    },
    "location": "123 Main St, Suite 100",
    "customer_name": "Jane Smith",
    "customer_email": "jane@example.com",
    "created_at": "2025-10-15T12:00:00Z",
    "user": 2
  }
]
```

**Error Response:** `400 Bad Request`
```json
{
  "detail": "Invalid role. Use 'client' or 'provider'."
}
```

---

#### POST `/api/bookings/`

Create a new booking.

**Authentication:** Optional (falls back to demo user)

**Request Body:**
```json
{
  "service": 1,
  "time": 1,
  "location": "123 Main St, Suite 100",
  "customer_name": "Jane Smith",
  "customer_email": "jane@example.com"
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `service` | integer | Yes | Service ID |
| `time` | integer | Yes | Availability slot ID |
| `location` | string | Yes | Booking location/address |
| `customer_name` | string | Yes | Customer's full name |
| `customer_email` | string | Yes | Customer's email address |

**Response:** `201 Created`
```json
{
  "id": 1,
  "service": {
    "id": 1,
    "name": "Haircut & Styling",
    "type": "Beauty",
    "price": "50.00"
  },
  "time": {
    "id": 1,
    "date": "2025-11-01",
    "start_time": "09:00:00",
    "end_time": "10:00:00"
  },
  "location": "123 Main St, Suite 100",
  "customer_name": "Jane Smith",
  "customer_email": "jane@example.com",
  "created_at": "2025-10-15T12:00:00Z",
  "user": 2
}
```

**Error Response:** `404 Not Found`
```json
{
  "detail": "Not found."
}
```

**Notes:**
- The availability slot must exist and not already be booked
- The slot's `is_booked` status is updated automatically upon successful booking

---

#### DELETE `/api/bookings/{id}/`

Delete a booking (client's own booking only).

**Authentication:** Optional (falls back to demo user)

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Booking ID |

**Response:** `204 No Content`

**Notes:**
- Only the user who created the booking can delete it
- The associated availability slot becomes available again after deletion
- Providers cannot delete client bookings through this endpoint

---

## Common Error Responses

### 400 Bad Request
```json
{
  "detail": "Invalid data",
  "errors": {
    "field_name": ["Error message"]
  }
}
```

### 401 Unauthorized
```json
{
  "detail": "Authentication required."
}
```

### 404 Not Found
```json
{
  "detail": "Not found."
}
```

### 500 Internal Server Error
```json
{
  "detail": "Internal server error."
}
```

---

## Data Models

### Service
- `id`: integer (auto)
- `name`: string (max 200 characters)
- `type`: string (max 50 characters)
- `description`: text
- `price`: decimal (max 10 digits, 2 decimal places)
- `duration`: integer (minutes)
- `user`: foreign key to User
- `images`: array of ServiceImage objects
- `availability`: array of Availability objects

### Availability
- `id`: integer (auto)
- `date`: date
- `start_time`: time
- `end_time`: time
- `is_booked`: boolean

### Booking
- `id`: integer (auto)
- `service`: foreign key to Service
- `time`: foreign key to Availability
- `location`: string
- `customer_name`: string
- `customer_email`: email
- `user`: foreign key to User
- `created_at`: datetime (auto)

### ServiceImage
- `id`: integer (auto)
- `service`: foreign key to Service
- `image`: image file
- `created_at`: datetime (auto)

---

## Notes

1. **File Uploads**: When uploading files (profile pictures, service images), use `multipart/form-data` content type
2. **Availability Replacement**: When updating service availability via PATCH, the entire availability array is replaced
3. **Image Addition**: When uploading images to services, new images are added without removing existing ones
4. **Demo Mode**: The API supports a demo mode for testing without authentication
5. **Booking Scope**: The GET bookings endpoint uses the `role` parameter to determine which bookings to return (client's bookings vs provider's bookings)
