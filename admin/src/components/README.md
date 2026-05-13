# components/

Shared UI components used across both Admin and Doctor views.

---

## Navbar.jsx

Top navigation bar rendered on all authenticated pages.

**Features:**
- Displays the Appointy admin logo (clickable, navigates to `/`).
- Shows a role badge: **Admin** or **Doctor** based on which token is present.
- On dashboard pages (`/admin-dashboard` or `/doctor-dashboard`), displays a **User Panel** button that opens the patient-facing frontend in a new tab.
- **Logout** button clears the active token from state and `localStorage`, then navigates to `/`.

**Context used:** `aToken`, `setAToken`, `dToken`, `setDToken`

---

## Sidebar.jsx

Role-aware navigation sidebar.

**Admin menu:**
- Dashboard
- Appointments
- Add Doctor
- Doctors List

**Doctor menu:**
- Dashboard
- Appointments
- Profile

Each link uses `NavLink` from React Router with active styling (light blue background + primary border on the right).

**Context used:** `aToken`, `dToken`
