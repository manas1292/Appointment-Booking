# pages/

Route-level page components split by role. Admin pages live under `Admin/`, Doctor pages under `Doctor/`.

---

## Login.jsx — `/`

Shared login form for both Admin and Doctor.

- Toggles between **Admin** and **Doctor** modes via a link at the bottom.
- Admin login calls `POST /api/admin/login` and stores the token as `aToken`.
- Doctor login calls `POST /api/doctor/login` and stores the token as `dToken`.
- After login, `App.jsx` detects the token and renders the appropriate dashboard.

---

## Admin/

### Dashboard.jsx — `/admin-dashboard`

Overview page for the admin.

- Fetches dashboard data via `getDashData()` from `AdminContext` on mount.
- Displays three stat cards: **Doctors**, **Appointments**, **Patients**.
- Shows the 5 most recent bookings with doctor name, booking date, and status.
- Active bookings show a cancel icon; cancelled/completed show a text badge.

### AllAppointments.jsx — `/all-appointments`

Full paginated list of all appointments in the system.

- Fetches all appointments via `getAllAppointments()`.
- Displays patient name, age, doctor name, date/time, fees, and payment status.
- Admin can cancel any active appointment.

### AddDoctor.jsx — `/add-doctor`

Form to create a new doctor profile.

- Fields: name, email, password, speciality (dropdown), degree, experience (dropdown), fees, address (line 1 & 2), about, and profile image.
- Submits as `multipart/form-data` to `POST /api/admin/add-doctor`.
- Image preview shown before upload.

### DoctorsList.jsx — `/doctor-list`

Lists all registered doctors.

- Fetches doctors via `getAllDoctors()`.
- Each card shows the doctor's image, name, specialty, and availability status.
- Clicking the availability toggle calls `changeAvailability(docId)`.

---

## Doctor/

### DoctorDashboard.jsx — `/doctor-dashboard`

Overview page for the logged-in doctor.

- Fetches dashboard data via `getDashData()` from `DoctorContext` on mount.
- Displays three stat cards: **Earnings**, **Appointments**, **Patients**.
- Shows the 5 most recent bookings with patient name, booking date, and status.
- Active bookings show cancel and complete action icons.

### DoctorAppointments.jsx — `/doctor-appointments`

Full list of the doctor's own appointments.

- Fetches appointments via `getAppointments()`.
- Displays patient image, name, age, date/time, payment mode, and status.
- Doctor can mark appointments as complete or cancel them.

### DoctorProfile.jsx — `/doctor-profile`

Editable profile page for the logged-in doctor.

- Fetches profile via `getProfileData()` on mount.
- Displays name, degree, experience, about, address, fees, and availability.
- **Edit** button enables inline editing of fees, address, about, and availability toggle.
- Saves changes via `POST /api/doctor/update-profile`.
