# FixIt — Community Problem Detection & Resolution Platform

A **full-stack civic technology platform** built as a college minor project that demonstrates realistic problem-centric issue management, community verification, security-aware backend, and role-based access control.

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB running locally on port 27017

### 1. Start MongoDB
Make sure MongoDB is running:
```
mongod
```

### 2. Start the Backend
```bash
cd server
npm install
npm run seed     # Seed demo data (optional but recommended)
npm start        # Starts on http://localhost:5000
```

### 3. Start the Frontend
```bash
cd client
npm install
npm run dev      # Starts on http://localhost:5173
```

Open http://localhost:5173 in your browser.

---

## 🔐 Demo Accounts

All demo accounts use password: **Demo@1234**

| Role         | Email                    | Access |
|-------------|--------------------------|--------|
| User         | user@fixit.demo          | Report, confirm issues |
| Moderator    | mod@fixit.demo           | Review reports, security alerts |
| Authority    | authority@fixit.demo     | Assign, resolve issues |
| Super Admin  | admin@fixit.demo         | Full access |

---

## 🛠️ Technology Stack

**Frontend:** React, Vite, Tailwind CSS, React Router, Lucide React, Leaflet/OpenStreetMap, Axios, Recharts

**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, Helmet, CORS, express-rate-limit, Multer

---

## 🔒 Security Features

- **RBAC**: Backend-enforced role middleware on all protected endpoints
- **JWT Auth**: Stateless auth with HTTP-only cookie + localStorage
- **Rate Limiting**: Auth (10/15min), issues (20/hour), confirmations (30/hour)
- **Secure Upload**: MIME type + extension validation, UUID filenames, size limits
- **Audit Logging**: All security-sensitive actions logged with user, IP, result
- **Suspicious Activity Detection**: Auto-detects rapid reports, repeated failures
- **Privacy-Preserving Location**: Coordinates fuzzed ~50m for public, exact for authorized

---

## 📊 Key Features

### Duplicate/Same-Problem Detection
When a user reports an issue, the system checks nearby issues (within 50m) of the same category. If found, it prompts:
- **Confirm Existing Issue** (recommended)
- **Report as New Issue** (if genuinely different)

### Priority Engine
Dynamic score calculated from:
- Severity weight (40%)
- Community confirmations (30%)
- Affected users (20%)
- Issue age (10%)

### Issue Lifecycle
`REPORTED → UNDER_REVIEW → VERIFIED → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED`

---

## 📁 Project Structure

```
FixIt/
├── client/          # React + Vite + Tailwind frontend
│   └── src/
│       ├── components/
│       ├── contexts/
│       ├── pages/
│       │   └── admin/
│       ├── services/
│       └── utils/
└── server/          # Node.js + Express + MongoDB backend
    ├── controllers/
    ├── middleware/
    ├── models/
    ├── routes/
    └── services/
```

---

## 📝 API Endpoints

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me

GET    /api/issues
GET    /api/issues/nearby
GET    /api/issues/my
POST   /api/issues
GET    /api/issues/:id
PATCH  /api/issues/:id
DELETE /api/issues/:id
POST   /api/issues/:id/confirm
POST   /api/issues/:id/assign
POST   /api/issues/:id/resolve

GET   /api/admin/stats
GET   /api/admin/users
PATCH /api/admin/users/:id
GET   /api/admin/audit-logs
GET   /api/admin/security-alerts
PATCH /api/admin/security-alerts/:id/resolve
GET   /api/admin/security-stats
```
