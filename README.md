# WinkGet Backend — Project Overview

> **Note:** This document is a demonstration of a project from a private repository in my GitHub profile and is shared for informational purposes only.

---

## About

**WinkGet** (also referred to as **WinkGetJob**) is a full-stack job and freelance marketplace platform built for the Indian market. This repository contains the **REST API backend** that powers the entire ecosystem — from public job listings and talent discovery to authenticated portals for freelancers, employers, and platform administrators.

The backend is designed as a **multi-tenant, role-based API** serving five distinct user experiences from a single Express.js application, backed by MongoDB.

---

## Key Highlights

| Area | Description |
|------|-------------|
| **Platform type** | Job board + freelance marketplace with escrow payments |
| **Target market** | India (INR currency, Indian mobile validation) |
| **Architecture** | Monolithic REST API with modular route/controller layers |
| **Authentication** | JWT access + refresh tokens, role-scoped middleware |
| **Database** | MongoDB via Mongoose ODM |
| **Deployment** | Node.js server (Vercel-compatible) |
| **API surface** | 100+ endpoints across 6 API namespaces |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js ≥ 18 |
| Framework | Express.js 5 |
| Database | MongoDB 7 + Mongoose 9 |
| Authentication | JSON Web Tokens (`jsonwebtoken`) + bcrypt password hashing |
| File storage | Vercel Blob (`@vercel/blob`) for content uploads |
| File uploads | Multer |
| Security | CORS, rate limiting, token blacklisting, role/permission checks |
| Dev tooling | Nodemon |

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     WinkGet Backend (Express)                    │
├─────────────┬─────────────┬──────────────┬──────────────────────┤
│  Public API │ User Portal │ Employer     │ Admin / Super Admin  │
│  /api/v1    │ /api/user   │ /api/employer│ /api/admin           │
│             │             │              │ /api/super-admin     │
├─────────────┴─────────────┴──────────────┴──────────────────────┤
│              Middleware: Auth · Roles · Rate Limit · CORS        │
├─────────────────────────────────────────────────────────────────┤
│                    Controllers + Business Logic                  │
├─────────────────────────────────────────────────────────────────┤
│              Mongoose Models (40+ collections)                   │
├─────────────────────────────────────────────────────────────────┤
│                         MongoDB                                  │
└─────────────────────────────────────────────────────────────────┘
```

Each request passes through a **connection-cached MongoDB middleware** before reaching route handlers. Authentication is enforced per namespace using dedicated JWT middleware (`userAuth`, `employerAuth`, `adminAuth`, `auth`).

---

## API Modules

### 1. Public API — `/api/v1`

Unauthenticated and lightly authenticated endpoints for the marketing site and public discovery pages.

| Module | Base Path | Capabilities |
|--------|-----------|--------------|
| Auth | `/api/v1/auth` | Register/login for job seekers and employers, token refresh |
| Public | `/api/v1/public` | Homepage stats, featured content, newsletter |
| Jobs | `/api/v1/jobs` | Browse, search, and view job listings |
| Freelancers | `/api/v1/freelancers` | Public freelancer profiles and listings |
| Employers | `/api/v1/employers` | Company profiles and hire-talent flows |
| Companies | `/api/v1/companies` | Company posts and directory |
| Categories | `/api/v1/categories` | Job/skill category lookups |
| Blog | `/api/v1/blog` | Blog posts and articles |
| Contact | `/api/v1/contact` | Contact form submissions |
| Search | `/api/v1/search` | Unified search across jobs, freelancers, employers |

**Conventions:** Paginated list responses, standardized `{ success, data, message }` format, monetary values in INR.

---

### 2. Freelancer Portal — `/api/user`

Authenticated API for job seekers and freelancers managing their careers on the platform.

| Module | Path | Features |
|--------|------|----------|
| Auth | `/api/user/auth` | Login, logout, refresh, password change |
| Dashboard | `/api/user/dashboard` | Overview stats, active jobs, earnings summary |
| Jobs | `/api/user/jobs` | Browse and manage assigned freelance jobs |
| Proposals | `/api/user/proposals` | Submit and track job proposals |
| Applications | `/api/user/applications` | Job application lifecycle |
| Invitations | `/api/user/invitations` | Employer invitations to projects |
| Earnings | `/api/user/earnings` | Income tracking, withdrawals, bank accounts |
| Reviews | `/api/user/reviews` | Leave and receive employer reviews |
| Work Tracking | `/api/user/work-tracking` | Time sessions, screenshots, work logs |
| Messages | `/api/user/messages` | In-platform messaging |
| Profile | `/api/user/profile` | Profile, skills, portfolio management |
| Settings | `/api/user/settings` | Notification and account preferences |

---

### 3. Employer Portal — `/api/employer`

Authenticated API for companies posting jobs, hiring talent, and managing projects.

| Module | Path | Features |
|--------|------|----------|
| Auth | `/api/employer/auth` | Login, logout, refresh, password change |
| Dashboard | `/api/employer/dashboard` | Hiring pipeline, spend, active contracts |
| Jobs | `/api/employer/jobs` | Create, publish, and manage job posts |
| Applications | `/api/employer/applications` | Review and shortlist applicants |
| Proposals | `/api/employer/proposals` | Review freelancer proposals, accept/reject |
| Payments | `/api/employer/payments` | Escrow funding, invoices, transactions |
| Work Tracking | `/api/employer/work-tracking` | Approve tracked hours and screenshots |
| Messages | `/api/employer/messages` | Communication with freelancers |
| Reviews | `/api/employer/reviews` | Rate and review freelancers |
| Profile | `/api/employer/profile` | Company profile and branding |
| Settings | `/api/employer/settings` | Account and billing settings |

**Business rule:** Platform fee of **2.5%** applied on escrow funding.

---

### 4. Admin Console — `/api/admin`

Middle-tier operations panel for platform staff with granular role-based permissions.

**Roles:** `Admin` · `Moderator` · `Finance`

| Module | Path | Features |
|--------|------|----------|
| Dashboard | `/api/admin/dashboard` | Operational KPIs and alerts |
| Monitoring | `/api/admin/monitoring` | Platform health and activity monitoring |
| Users | `/api/admin/users` | View, flag, and manage platform users |
| Disputes | `/api/admin/disputes` | Dispute triage and escalation |
| Payments | `/api/admin/payments` | Payment verification and flagging |
| Reports | `/api/admin/reports` | Generate operational and financial reports |

Permissions are enforced server-side via a `permissionCheck` middleware — frontend role hints are not trusted.

---

### 5. Super Admin Console — `/api/super-admin`

Highest-privilege control plane for platform owners.

| Module | Path | Features |
|--------|------|----------|
| Dashboard | `/api/super-admin/dashboard` | Platform-wide analytics |
| Admins | `/api/super-admin/admins` | Create and manage admin accounts |
| Users | `/api/super-admin/users` | Full user lifecycle (ban, delete, verify) |
| Settings | `/api/super-admin/settings` | System settings, feature toggles, 2FA policy |
| Disputes | `/api/super-admin/disputes` | Final dispute resolution |
| Payments | `/api/super-admin/payments` | Escrow release, hold, refund control |
| Audit Logs | `/api/super-admin/audit-logs` | Immutable audit trail |
| Content | `/api/super-admin/content` | CMS content and media uploads |

Supports optional **TOTP two-factor authentication** when enforced via system settings.

---

### 6. Legacy Projects API — `/api/projects`

Existing project management endpoints (pre-v1 module).

---

## Core Business Features

### Escrow & Payments
- Escrow contracts with lifecycle states: `Held` → `Pending Release` → `Released` / `On Hold` / `Disputed` / `Refunded`
- Transaction and invoice tracking
- Withdrawal requests and bank account management
- Multi-tier payment verification (Admin flags → Super Admin final action)

### Work Tracking
- Real-time work sessions (`running`, `paused`, `stopped`)
- Screenshot capture (base64 JPEG, up to 6 MB request body)
- Employer approval workflow for tracked time
- Work logs and submission management

### Job & Freelance Marketplace
- Traditional job posts and freelance project listings
- Proposals, applications, and employer invitations
- Extension requests for project deadlines
- Reviews and ratings (bidirectional employer ↔ freelancer)

### Dispute Resolution
- Dispute filing and evidence collection
- Admin triage with escalation to Super Admin
- Escrow hold during active disputes

### Messaging & Notifications
- Conversation-based messaging between users
- User notification system

### Content & Discovery
- Blog CMS
- Company directory and posts
- Category-based browsing
- Unified search API

### Audit & Compliance
- Comprehensive audit logging for super-admin actions
- Report generation and history
- Token blacklisting on logout

---

## Data Models

The backend defines **40+ Mongoose models**, including:

| Domain | Models |
|--------|--------|
| Users | `PlatformUser`, `FreelancerProfile`, `EmployerProfile`, `Admin` |
| Jobs | `Job`, `JobPost`, `FreelanceJob`, `Application`, `FreelanceApplication`, `Proposal`, `Invitation` |
| Payments | `EscrowContract`, `Transaction`, `Invoice`, `Withdrawal`, `BankAccount`, `PaymentMethod` |
| Work | `WorkTrackingSession`, `WorkTrackingScreenshot`, `WorkLog`, `WorkSubmission`, `ExtensionRequest` |
| Communication | `Message`, `Conversation`, `UserNotification`, `ContactTicket` |
| Reviews | `Review`, `EmployerReview` |
| Platform | `Company`, `CompanyPost`, `Category`, `BlogPost`, `HireRequest`, `NewsletterSubscriber` |
| Operations | `Dispute`, `AuditLog`, `ReportHistory`, `SystemSettings`, `Counter`, `Project` |

Custom ID generation utilities produce human-readable identifiers (e.g. `usr_`, `esc_`, `ADM-` prefixes).

---

## Security Design

| Concern | Implementation |
|---------|----------------|
| Authentication | JWT bearer tokens with separate refresh token secrets |
| Authorization | Role-scoped middleware per portal; granular permission keys for admins |
| Password storage | bcrypt hashing |
| Session invalidation | Server-side token blacklist on logout |
| Rate limiting | In-memory per-IP rate limiter (configurable per route) |
| Input validation | Skills validation, structured error responses |
| Error handling | Global error handler; stack traces hidden in production |
| File uploads | Vercel Blob with token-gated writes |

---

## Project Structure

```
winkget-backend/
├── index.js                 # Application entry point & route mounting
├── controllers/             # Request handlers by domain
│   ├── admin/               # Admin console controllers
│   ├── employer/            # Employer portal controllers
│   ├── superAdmin/          # Super admin controllers
│   ├── user/                # Freelancer portal controllers
│   └── v1/                  # Public API controllers
├── middleware/              # Auth, roles, permissions, rate limiting
├── models/                  # Mongoose schemas (40+ models)
├── routes/                  # Express routers mirroring controller domains
├── utils/                   # DB connect, ID gen, formatters, audit logger
├── scripts/                 # Seed data, maintenance scripts
├── docs/                    # API requirement specifications
│   ├── BACKEND_API_REQUIREMENTS.md
│   ├── user-api-requirements.md
│   ├── employer-api-requirements.md
│   ├── admin-api-requirements.md
│   └── super-admin-api-requirements.md
├── vercel.json              # Vercel serverless deployment config
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js 18 or higher
- MongoDB instance (local or Atlas)

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/winkget
JWT_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-secret   # optional; defaults to JWT_SECRET + '_refresh'
NODE_ENV=development
BLOB_READ_WRITE_TOKEN=                   # required for super-admin content uploads
```

### Install & Run

```bash
npm install
npm run dev      # development with nodemon
npm start        # production
```

The server starts on `https://winkgetjob.vercel.app`. Health check: `GET /` → `Backend Running Successfully`.

### Seed Data

A seed script is available at `scripts/seed.js` for populating development data.

---



## Deployment

The project includes a `vercel.json` configuration for deployment on **Vercel** as a serverless Node.js function. MongoDB connection pooling is cached globally to avoid cold-start reconnects.

---

## API Response Conventions

### Success (v1 public API)
```json
{
  "success": true,
  "data": { },
  "message": "Optional message"
}
```

### Pagination
```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 12,
    "total": 156,
    "totalPages": 13,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### Error
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message",
    "status": 400
  }
}
```

---

## Skills Demonstrated

This project showcases experience with:

- Designing and implementing **large-scale REST APIs** with consistent conventions
- **Role-based access control** with multi-tier admin hierarchies
- **Financial/escrow workflows** with audit trails and dispute resolution
- **Real-time work tracking** with media upload handling
- **MongoDB schema design** for complex marketplace domains
- **JWT authentication** patterns with refresh tokens and blacklisting
- **Production deployment** configuration (Vercel serverless)
- **API-first development** with comprehensive requirement documents and Postman collections

---

*Last updated: June 2026*
