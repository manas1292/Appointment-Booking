# context/

Three context providers that together manage all global state for the admin portal. All three are composed in `main.jsx`.

---

## AdminContext.jsx

Manages state and API calls for the Admin role.

### State

| State | Description |
|---|---|
| `aToken` | Admin JWT, initialised from `localStorage` |
| `doctors` | Array of all doctor documents |
| `appointments` | Array of all appointment documents |
| `dashData` | Dashboard stats object, or `false` before first load |

### Exposed Functions

| Function | API Call | Description |
|---|---|---|
| `getAllDoctors()` | `GET /api/admin/all-doctors` | Fetches and sets all doctors |
| `changeAvailability(docId)` | `POST /api/admin/change-availability` | Toggles a doctor's availability, then re-fetches doctors |
| `getAllAppointments()` | `GET /api/admin/appointments` | Fetches all appointments (reversed for newest-first) |
| `cancelAppointment(appointmentId)` | `POST /api/admin/cancel-appointment` | Cancels an appointment, then re-fetches appointments |
| `getDashData()` | `GET /api/admin/dashboard` | Fetches dashboard stats |

**Auth header:** All requests send `{ aToken }` as a plain header key.

---

## DoctorContext.jsx

Manages state and API calls for the Doctor role.

### State

| State | Description |
|---|---|
| `dToken` | Doctor JWT, initialised from `localStorage` |
| `appointments` | Doctor's own appointments |
| `dashData` | Doctor's dashboard stats, or `false` before first load |
| `profileData` | Doctor's own profile, or `false` before first load |

### Exposed Functions

| Function | API Call | Description |
|---|---|---|
| `getAppointments()` | `GET /api/doctor/appointments` | Fetches doctor's appointments (reversed) |
| `completeAppointment(id)` | `POST /api/doctor/complete-appointment` | Marks appointment complete, refreshes appointments and dashboard |
| `cancelAppointment(id)` | `POST /api/doctor/cancel-appointment` | Cancels appointment, refreshes appointments and dashboard |
| `getDashData()` | `GET /api/doctor/dashboard` | Fetches earnings, counts, and latest bookings |
| `getProfileData()` | `GET /api/doctor/profile` | Fetches doctor's own profile |

**Auth header:** All requests send `Authorization: Bearer <dToken>`.

---

## AppContext.jsx

Provides shared utility values used by both Admin and Doctor pages.

| Value | Description |
|---|---|
| `backendUrl` | `VITE_BACKEND_URL` env variable |
| `currency` | Currency symbol (e.g. `'₹'`) |
| `slotDateFormat(slotDate)` | Converts `"D_M_YYYY"` strings to `"5 Jun 2025"` format |
