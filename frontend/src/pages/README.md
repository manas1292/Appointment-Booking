# pages/

Route-level page components. Each maps to a URL defined in `App.jsx`.

---

## Home.jsx — `/`

Composes the four main home page sections in order:
1. `Header` — hero banner
2. `SpecialityMenu` — specialty filter cards
3. `TopDoctors` — featured doctors grid
4. `Banner` — sign-up CTA

---

## Doctors.jsx — `/doctors` and `/doctors/:speciality`

Displays all available doctors with an optional specialty filter.

- Reads the `:speciality` URL param via `useParams`.
- Filters the `doctors` array from `AppContext` when a specialty is active.
- Clicking a specialty again deselects it (navigates back to `/doctors`).
- On mobile, filters are hidden behind a **Filters** toggle button.
- Each doctor card links to `/appointment/:docId`.

---

## Appointment.jsx (in `src/`) — `/appointment/:docId`

Doctor detail page and appointment booking interface.

- Finds the doctor by `docId` from the `doctors` array in context.
- Generates available 30-minute time slots for the next 7 days (10:00 AM – 9:00 PM), skipping already-booked slots from `doctor.slots_booked`.
- User selects a day and a time slot, then clicks **Book an appointment**.
- If not logged in, redirects to `/login` with a warning toast.
- On successful booking, navigates to `/my-appointments`.
- Shows `RelatedDoctors` at the bottom.

---

## Login.jsx — `/login`

Combined login and registration form.

- Toggles between **Sign Up** and **Login** modes.
- On success, saves the JWT to `localStorage` and calls `setToken`.
- Redirects to `/` after login/registration.

---

## MyProfile.jsx — `/my-profile`

Editable patient profile page. Requires authentication.

- Displays profile picture, name, email, phone, address, gender, and date of birth.
- **Edit** button switches all fields to editable inputs/selects.
- Profile picture can be replaced by clicking the image in edit mode.
- **Save information** submits a `multipart/form-data` POST to `/api/user/update-profile`.
- Reloads profile data from the backend after a successful save.

---

## MyAppointment.jsx — `/my-appointments`

Lists all of the patient's appointments. Requires authentication.

- Fetches appointments from `/api/user/appointments` on mount and when `token` changes.
- Displays doctor name, specialty, address, and formatted date/time for each appointment.
- **Payment states per appointment:**
  - Unpaid + active → **Pay Online** button → reveals Razorpay button
  - Paid → **Paid** badge
  - Completed → **Completed** badge (green)
  - Cancelled → **Appointment cancelled** badge (red)
- **Cancel appointment** button available for active, unpaid, incomplete appointments.
- Slot date format: `"D_M_YYYY"` strings are converted to `"5 Jun 2025"` for display.

---

## About.jsx — `/about`

Static page describing Appointy's mission and the "Why Choose Us" section.

---

## Contact.jsx — `/contact`

Static page with office address, contact details, and a job opportunities section.
