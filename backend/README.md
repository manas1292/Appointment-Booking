# Backend — Appointy API Server

Node.js/Express REST API powering the Appointy doctor appointment platform. Handles authentication, appointment management, doctor profiles, and Razorpay payment processing.

---

## Tech Stack

| Package | Purpose |
|---|---|
| Express 5 | HTTP server and routing |
| Mongoose | MongoDB ODM |
| bcrypt | Password hashing |
| jsonwebtoken | JWT auth tokens |
| Cloudinary | Image upload and storage |
| Multer | Multipart file handling |
| Razorpay | Payment order creation and verification |
| validator | Input validation (email, etc.) |
| dotenv | Environment variable loading |

---

## Folder Structure

```
backend/
├── config/
│   ├── mongodb.js        # Mongoose connection setup
│   └── cloudinary.js     # Cloudinary SDK configuration
├── controllers/
│   ├── adminController.js    # Admin business logic
│   ├── doctorController.js   # Doctor business logic
│   └── userController.js     # Patient business logic
├── middlewares/
│   ├── authAdmin.js      # Admin JWT verification
│   ├── authDoctor.js     # Doctor JWT verification
│   ├── authUser.js       # Patient JWT verification
│   └── multer.js         # File upload middleware
├── models/
│   ├── appointmentModel.js   # Appointment schema
│   ├── doctorModel.js        # Doctor schema
│   └── userModel.js          # Patient/user schema
├── routes/
│   ├── adminRoute.js     # /api/admin routes
│   ├── doctorRoute.js    # /api/doctor routes
│   └── userRoute.js      # /api/user routes
└── server.js             # App entry point
```

---

## Environment Variables

Create a `.env` file in the `backend/` directory:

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
```

> Never commit `.env` to version control.

---

## Running the Server

```bash
# Install dependencies
npm install

# Development (with nodemon auto-reload)
npm run server

# Production
npm start
```

Server starts on `http://localhost:4000` by default.

---

## API Overview

### Base URL
```
http://localhost:4000/api
```

### Admin Routes — `/api/admin`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/login` | None | Admin login, returns JWT |
| POST | `/add-doctor` | Admin | Add a new doctor (multipart/form-data with image) |
| GET | `/all-doctors` | Admin | List all doctors (passwords excluded) |
| POST | `/change-availability` | Admin | Toggle a doctor's availability |
| GET | `/appointments` | Admin | List all appointments |
| POST | `/cancel-appointment` | Admin | Cancel an appointment by ID |
| GET | `/dashboard` | Admin | Dashboard stats (counts + latest bookings) |

### Doctor Routes — `/api/doctor`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/login` | None | Doctor login, returns JWT |
| GET | `/list` | None | Public list of all doctors (no password/email) |
| GET | `/appointments` | Doctor | Doctor's own appointments |
| POST | `/complete-appointment` | Doctor | Mark an appointment as completed |
| POST | `/cancel-appointment` | Doctor | Cancel an appointment |
| POST | `/change-availability` | Doctor | Toggle own availability |
| GET | `/dashboard` | Doctor | Earnings, appointment count, patient count, latest bookings |
| GET | `/profile` | Doctor | Get own profile |
| POST | `/update-profile` | Doctor | Update fees, address, availability, about |

### User Routes — `/api/user`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | None | Register a new patient |
| POST | `/login` | None | Patient login, returns JWT |
| GET | `/get-profile` | User | Get own profile |
| POST | `/update-profile` | User | Update profile (multipart/form-data with optional image) |
| POST | `/book-appointment` | User | Book an appointment slot |
| GET | `/appointments` | User | List own appointments |
| POST | `/cancel-appointment` | User | Cancel own appointment |
| POST | `/payment-razorpay` | User | Create a Razorpay order for an appointment |
| POST | `/verifyRazorpay` | User | Verify Razorpay payment and mark as paid |

---

## Authentication

Three separate JWT flows:

| Role | Token Header | Token Payload |
|---|---|---|
| Admin | `atoken` | `{ role: 'admin', email }` |
| Doctor | `Authorization: Bearer <token>` | `{ id: doctorId }` |
| Patient | `token` | `{ id: userId }` |

Tokens have no expiry set — consider adding `expiresIn` for production.

---

## Data Models

### User
```
name, email, password (hashed), image (base64 default),
phone, address { line1, line2 }, gender, dob
```

### Doctor
```
name, email, password (hashed), image (Cloudinary URL),
speciality, degree, experience, about, available (bool),
fees, slots_booked (object), address { line1, line2 }, date
```

### Appointment
```
userId, docId, slotDate (string: "D_M_YYYY"), slotTime (string),
userData (snapshot), docData (snapshot), amount,
date (timestamp), cancelled (bool), payment (bool), isCompleted (bool)
```

> `userData` and `docData` are point-in-time snapshots stored at booking time. They will not reflect later profile updates.
