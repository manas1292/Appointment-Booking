# Appointy — Doctor Appointment Web App

Appointy is a full-stack MERN application that simplifies booking doctor appointments. It has three separate portals — **Patient**, **Doctor**, and **Admin** — each with role-specific features. Payments are handled via **Razorpay**.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend (Patient) | React 19, React Router 7, Tailwind CSS, Vite |
| Admin / Doctor Portal | React 19, React Router 7, Tailwind CSS, Vite |
| Backend | Node.js, Express 5 |
| Database | MongoDB (Mongoose) |
| Auth | JSON Web Tokens (JWT) |
| Image Storage | Cloudinary |
| Payments | Razorpay |

---

## Project Structure

```
appointy/
├── frontend/        # Patient-facing React app
├── admin/           # Admin + Doctor portal (single React app, role-based)
└── backend/         # Node.js/Express REST API
```

Each subfolder has its own `README.md` with detailed documentation.

- [`frontend/README.md`](frontend/README.md) — setup, routing, context, payment flow
- [`admin/README.md`](admin/README.md) — setup, role-based routing, auth flow
- [`backend/README.md`](backend/README.md) — API reference, models, middleware, env vars

---

## Features

### Patient Portal (`/frontend`)
- Register and log in with email and password
- Browse all doctors, filter by specialty
- View doctor profiles with qualifications, experience, and fees
- Book 30-minute appointment slots (next 7 days, 10 AM – 9 PM)
- Pay online via Razorpay or choose cash
- View, cancel, and track appointment status
- Edit profile (name, phone, address, gender, DOB, profile picture)

### Doctor Portal (`/admin`)
- Log in and view personal dashboard (earnings, appointment count, patient count)
- View and manage own appointments (complete or cancel)
- Edit profile (fees, address, about, availability status)

### Admin Portal (`/admin`)
- Log in with fixed credentials (set via environment variables)
- Add new doctor profiles with image upload
- View and manage all doctors (toggle availability)
- View all appointments across the platform (cancel any)
- Dashboard with platform-wide stats

---

## Local Setup

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account
- Razorpay account

### 1. Clone the repository

```bash
git clone https://github.com/your-username/appointy.git
cd appointy
```

### 2. Backend

```bash
cd backend
npm install
```

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

Key variables in `backend/.env`:

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_api_secret
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=your_admin_password
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
CURRENCY=INR
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:5174
```

Start the server:

```bash
npm run server      # development (nodemon)
npm start           # production
```

API runs on `http://localhost:4000`.

### 3. Frontend (Patient Portal)

```bash
cd frontend
npm install
```

Copy and configure:

```bash
cp .env.example .env
# Set VITE_BACKEND_URL and VITE_RAZORPAY_KEY_ID
```

```bash
npm run dev         # http://localhost:5173
```

### 4. Admin Portal

```bash
cd admin
npm install
```

```bash
cp .env.example .env
# Set VITE_BACKEND_URL=http://localhost:4000
```

```bash
npm run dev         # http://localhost:5174
```

---

## Docker Setup

A `docker-compose.yml` is included at the root. It spins up MongoDB, the backend, frontend, and admin portal together.

```bash
# Copy and fill in backend env vars first
cp backend/.env.example backend/.env

# Build and start all services
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend (Patient) | http://localhost:5173 |
| Admin Portal | http://localhost:5174 |
| Backend API | http://localhost:4000 |
| MongoDB | Internal only (port not exposed) |

---

## API Summary

All endpoints are prefixed with `/api`.

| Prefix | Description |
|---|---|
| `/api/admin` | Admin login, doctor management, appointment management |
| `/api/doctor` | Doctor login, own appointments, profile, dashboard |
| `/api/user` | Patient register/login, profile, appointments, payments |

See [`backend/README.md`](backend/README.md) for the full endpoint reference.

---

## Authentication

Three independent JWT flows:

| Role | Token stored as | Header sent |
|---|---|---|
| Patient | `token` in localStorage | `token: <jwt>` |
| Doctor | `dToken` in localStorage | `Authorization: Bearer <jwt>` |
| Admin | `aToken` in localStorage | `atoken: <jwt>` |

---

## Folder-Level Documentation

Each subfolder contains a `README.md` that documents its internals:

```
backend/
├── README.md              ← API reference, env vars, data models
├── config/README.md       ← MongoDB and Cloudinary setup
├── controllers/README.md  ← All controller functions explained
├── middlewares/README.md  ← Auth and upload middleware
├── models/README.md       ← Schema field tables
└── routes/README.md       ← Route tables with middleware chains

frontend/
├── README.md              ← Setup, routing, context, payment flow
├── src/components/README.md
├── src/context/README.md
└── src/pages/README.md

admin/
├── README.md              ← Setup, role-based routing, auth flow
├── src/components/README.md
├── src/context/README.md
└── src/pages/README.md
```

---

## Contributing

Issues, forks, and pull requests are welcome. Please open an issue first for significant changes.
