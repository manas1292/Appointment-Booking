# routes/

Express routers that map HTTP endpoints to controller functions and apply the appropriate middleware chain.

---

## adminRoute.js → mounted at `/api/admin`

| Method | Path | Middleware | Controller |
|---|---|---|---|
| POST | `/login` | — | `loginAdmin` |
| POST | `/add-doctor` | `authAdmin`, `upload.single('image')` | `addDoctor` |
| GET | `/all-doctors` | `authAdmin` | `allDoctors` |
| POST | `/change-availability` | `authAdmin` | `changeAvailability` |
| GET | `/appointments` | `authAdmin` | `appointmentsAdmin` |
| POST | `/cancel-appointment` | `authAdmin` | `appointmentCancel` |
| GET | `/dashboard` | `authAdmin` | `adminDashboard` |

---

## doctorRoute.js → mounted at `/api/doctor`

| Method | Path | Middleware | Controller |
|---|---|---|---|
| POST | `/login` | — | `loginDoctor` |
| GET | `/list` | — | `doctorList` |
| GET | `/appointments` | `authDoctor` | `appointmentsDoctor` |
| POST | `/complete-appointment` | `authDoctor` | `appointmentComplete` |
| POST | `/cancel-appointment` | `authDoctor` | `appointmentCancel` |
| POST | `/change-availability` | `authDoctor` | `changeAvailability` |
| GET | `/dashboard` | `authDoctor` | `doctorDashboard` |
| GET | `/profile` | `authDoctor` | `doctorProfile` |
| POST | `/update-profile` | `authDoctor` | `updateDoctorProfile` |

---

## userRoute.js → mounted at `/api/user`

| Method | Path | Middleware | Controller |
|---|---|---|---|
| POST | `/register` | — | `registerUser` |
| POST | `/login` | — | `loginUser` |
| GET | `/get-profile` | `authUser` | `getProfile` |
| POST | `/update-profile` | `upload.single('image')`, `authUser` | `updateProfile` |
| POST | `/book-appointment` | `authUser` | `bookAppointment` |
| GET | `/appointments` | `authUser` | `listAppointment` |
| POST | `/cancel-appointment` | `authUser` | `cancelAppointment` |
| POST | `/payment-razorpay` | `authUser` | `paymentRazorpay` |
| POST | `/verifyRazorpay` | `authUser` | `verifyRazorpay` |

---

## Middleware Order Note

On `POST /api/user/update-profile`, Multer runs **before** `authUser`. This is intentional — Multer must parse the multipart body before `authUser` can read the token from headers and inject `userId` into `req.body`.
