# controllers/

Business logic layer. Each controller file maps to one user role and exports handler functions consumed by the corresponding router.

---

## adminController.js

Handles all admin-only operations.

### `loginAdmin(req, res)`
Validates the submitted email and password against `ADMIN_EMAIL` / `ADMIN_PASSWORD` env vars. On success, signs and returns a JWT with `{ role: 'admin', email }`.

### `addDoctor(req, res)`
Creates a new doctor profile. Validates all required fields, hashes the password with bcrypt (10 rounds), uploads the profile image to Cloudinary, and saves the doctor document.

**Expects:** `multipart/form-data` with fields: `name`, `email`, `password`, `speciality`, `degree`, `experience`, `about`, `fees`, `address` (JSON string), and `image` file.

### `allDoctors(req, res)`
Returns all doctor documents with the `password` field excluded.

### `appointmentsAdmin(req, res)`
Returns all appointment documents in the database.

### `appointmentCancel(req, res)`
Marks an appointment as `cancelled: true` and releases the corresponding time slot from the doctor's `slots_booked` map.

### `adminDashboard(req, res)`
Returns aggregate stats: total doctor count, total appointment count, total patient count, and the 5 most recent appointments.

---

## doctorController.js

Handles doctor-facing operations. Most functions read `req.user.id` (set by `authDoctor` middleware) to scope queries to the authenticated doctor.

### `loginDoctor(req, res)`
Finds a doctor by email, compares the password with bcrypt, and returns a JWT with `{ id: doctor._id }`.

### `doctorList(req, res)`
Public endpoint — returns all doctors with `password` and `email` excluded. Used by the frontend to populate the doctors listing.

### `appointmentsDoctor(req, res)`
Returns all appointments where `docId` matches the authenticated doctor.

### `appointmentComplete(req, res)`
Sets `isCompleted: true` on an appointment after verifying it belongs to the authenticated doctor.

### `appointmentCancel(req, res)`
Sets `cancelled: true` on an appointment after verifying it belongs to the authenticated doctor.

### `changeAvailability(req, res)`
Toggles the `available` boolean on a doctor document. Accepts `docId` in the request body. Used by both admin and doctor routes.

### `doctorProfile(req, res)`
Returns the authenticated doctor's profile (password excluded).

### `updateDoctorProfile(req, res)`
Updates `fees`, `address`, `available`, and `about` for the authenticated doctor.

### `doctorDashboard(req, res)`
Returns earnings (sum of `amount` for completed or paid appointments), total appointment count, unique patient count, and the 5 most recent appointments.

---

## userController.js

Handles patient-facing operations. Most functions read `req.body.userId` (injected by `authUser` middleware).

### `registerUser(req, res)`
Validates name, email format, and password length (min 8 chars). Hashes the password and saves a new user document. Returns a JWT with `{ id: user._id }`.

### `loginUser(req, res)`
Finds a user by email, compares the password with bcrypt, and returns a JWT with `{ id: user._id }`.

### `getProfile(req, res)`
Returns the authenticated user's document with `password` excluded.

### `updateProfile(req, res)`
Updates name, phone, address (JSON-parsed), dob, and gender. If an image file is provided, uploads it to Cloudinary and updates the `image` field.

### `bookAppointment(req, res)`
Checks doctor availability and slot availability, creates an appointment document with embedded user/doctor snapshots, and updates the doctor's `slots_booked` map.

### `listAppointment(req, res)`
Returns all appointments for the authenticated user.

### `cancelAppointment(req, res)`
Verifies the appointment belongs to the requesting user, marks it `cancelled: true`, and releases the slot from the doctor's `slots_booked` map.

### `paymentRazorpay(req, res)`
Creates a Razorpay order for the appointment amount. Returns the order object to the frontend for checkout initialization.

### `verifyRazorpay(req, res)`
Fetches the Razorpay order by ID and checks its status. If `paid`, marks the appointment's `payment` field as `true`.
