# API Design

## Overview

CommerceOS follows a **REST API** architecture.

All API responses use a consistent response format.

---

# Base URL

| Environment | URL       |
| ----------- | --------- |
| Development | `/api/v1` |
| Production  | `/api/v1` |

---

# API Modules

```text
/api/v1
│
├── auth/
├── users/
├── roles/
├── employees/
├── settings/
├── categories/
├── products/
├── customers/
├── orders/
├── reports/
└── dashboard/
```

---

# Module Endpoints

| Module     | Base Endpoint |
| ---------- | ------------- |
| Auth       | `/auth`       |
| Users      | `/users`      |
| Roles      | `/roles`      |
| Employees  | `/employees`  |
| Settings   | `/settings`   |
| Categories | `/categories` |
| Products   | `/products`   |
| Customers  | `/customers`  |
| Orders     | `/orders`     |
| Reports    | `/reports`    |
| Dashboard  | `/dashboard`  |

---

# HTTP Methods

| Method | Purpose       |
| ------ | ------------- |
| GET    | Retrieve Data |
| POST   | Create Data   |
| PATCH  | Update Data   |
| DELETE | Delete Data   |

---

# Response Structure

## Success Response

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {},
  "meta": {}
}
```

---

## Error Response

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": [
    {
      "field": "email",
      "message": "Email is required."
    }
  ]
}
```

---

# Authentication

| Item           | Standard     |
| -------------- | ------------ |
| Authentication | JWT          |
| Refresh Token  | ✅            |
| Access Token   | Bearer Token |
| Password Hash  | bcrypt       |

---

# Authorization

| Role     | Access                 |
| -------- | ---------------------- |
| Owner    | Full Access            |
| Admin    | Business Management    |
| Manager  | Operational Management |
| Employee | Limited Access         |

---

# Query Parameters

| Parameter   | Purpose          |
| ----------- | ---------------- |
| `page`      | Pagination       |
| `limit`     | Items Per Page   |
| `search`    | Search Keyword   |
| `sortBy`    | Sort Field       |
| `sortOrder` | `asc` / `desc`   |
| `status`    | Filter by Status |

---

# Standard Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 409  | Conflict              |
| 422  | Validation Error      |
| 500  | Internal Server Error |

---

# Pagination Response

```json
{
  "success": true,
  "message": "Products retrieved successfully.",
  "data": [],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

---

# CRUD Pattern

| Operation | Method | Example         |
| --------- | ------ | --------------- |
| List      | GET    | `/products`     |
| Details   | GET    | `/products/:id` |
| Create    | POST   | `/products`     |
| Update    | PATCH  | `/products/:id` |
| Delete    | DELETE | `/products/:id` |

---

# File Upload

| Item            | Standard            |
| --------------- | ------------------- |
| Upload Type     | Multipart/Form-Data |
| Storage         | Cloudinary          |
| Supported Files | Image               |
| Max Size        | Configurable        |

---

# API Principles

| Principle           | Description                   |
| ------------------- | ----------------------------- |
| RESTful             | Follow REST conventions       |
| Versioning          | `/api/v1`                     |
| Stateless           | No server session             |
| Consistent Response | Same response structure       |
| Validation          | Validate every request        |
| Security            | Authenticate protected routes |
| Pagination          | Required for list endpoints   |
| Filtering           | Query parameters              |
| Searching           | Query parameters              |
| Sorting             | Query parameters              |

---

# Module Development Order

```text
Auth
   ↓
Role
   ↓
User
   ↓
Employee
   ↓
Settings
   ↓
Category
   ↓
Product
   ↓
Customer
   ↓
Order
   ↓
Dashboard
   ↓
Report
```
