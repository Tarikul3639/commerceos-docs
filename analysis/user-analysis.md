# User Analysis

## Overview

CommerceOS supports multiple user roles.

Each user has different responsibilities and access permissions based on their assigned role.

---

# User Hierarchy

```text
Owner
   │
   ▼
Admin
   │
   ▼
Manager
   │
   ▼
Employee
```

---

# User Types

| User     | Description                                     |
| -------- | ----------------------------------------------- |
| Owner    | Business owner with full system access          |
| Admin    | Manages users, settings and business operations |
| Manager  | Manages products, customers and orders          |
| Employee | Handles day-to-day sales and operations         |

---

# User Responsibilities

| Module    | Owner | Admin | Manager | Employee |
| --------- | :---: | :---: | :-----: | :------: |
| Dashboard |   ✅   |   ✅   |    ✅    |     ✅    |
| Settings  |   ✅   |   ✅   |    ❌    |     ❌    |
| User      |   ✅   |   ✅   |    ❌    |     ❌    |
| Role      |   ✅   |   ✅   |    ❌    |     ❌    |
| Employee  |   ✅   |   ✅   |    ✅    |     ❌    |
| Category  |   ✅   |   ✅   |    ✅    |     ✅    |
| Product   |   ✅   |   ✅   |    ✅    |     ✅    |
| Customer  |   ✅   |   ✅   |    ✅    |     ✅    |
| Order     |   ✅   |   ✅   |    ✅    |     ✅    |
| Report    |   ✅   |   ✅   |    ✅    |     ❌    |

---

# Authentication Flow

```text
Login
   │
   ▼
Verify Email
   │
   ▼
Verify Password
   │
   ▼
Generate Access Token
   │
   ▼
Generate Refresh Token
   │
   ▼
Access Dashboard
```

---

# User Journey

```text
Login
   │
   ▼
Dashboard
   │
   ├── Products
   ├── Categories
   ├── Customers
   ├── Orders
   ├── Reports
   └── Settings
```

---

# Owner Permissions

| Feature             | Access |
| ------------------- | :----: |
| Full Dashboard      |    ✅   |
| Business Settings   |    ✅   |
| User Management     |    ✅   |
| Role Management     |    ✅   |
| Employee Management |    ✅   |
| Product Management  |    ✅   |
| Customer Management |    ✅   |
| Order Management    |    ✅   |
| Reports             |    ✅   |

---

# Admin Permissions

| Feature             | Access |
| ------------------- | :----: |
| Dashboard           |    ✅   |
| User Management     |    ✅   |
| Employee Management |    ✅   |
| Product Management  |    ✅   |
| Customer Management |    ✅   |
| Order Management    |    ✅   |
| Reports             |    ✅   |
| Business Settings   |    ✅   |

---

# Manager Permissions

| Feature             | Access |
| ------------------- | :----: |
| Dashboard           |    ✅   |
| Product Management  |    ✅   |
| Category Management |    ✅   |
| Customer Management |    ✅   |
| Order Management    |    ✅   |
| Employee View       |    ✅   |
| Reports             |    ✅   |
| Settings            |    ❌   |

---

# Employee Permissions

| Feature             | Access |
| ------------------- | :----: |
| Dashboard           |    ✅   |
| Product View        |    ✅   |
| Category View       |    ✅   |
| Customer Management |    ✅   |
| Order Management    |    ✅   |
| Reports             |    ❌   |
| User Management     |    ❌   |
| Settings            |    ❌   |

---

# User Rules

| Rule                           | Status |
| ------------------------------ | ------ |
| Every user must have one role  | ✅      |
| Email must be unique           | ✅      |
| Password must be hashed        | ✅      |
| One user has one role          | ✅      |
| Inactive users cannot log in   | ✅      |
| JWT authentication is required | ✅      |
| Refresh token is required      | ✅      |

---

# Future Features

| Feature                         | Status |
| ------------------------------- | ------ |
| Profile Management              | Future |
| Avatar Upload                   | Future |
| Email Verification              | Future |
| Forgot Password                 | Future |
| Two-Factor Authentication (2FA) | Future |
| Google Login                    | Future |
| Activity History                | Future |
| Login History                   | Future |
| Session Management              | Future |
