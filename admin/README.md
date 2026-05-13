# Admin — Appointy Admin & Doctor Portal

A single React application that serves two distinct roles: **Admin** and **Doctor**. The active role is determined by which token is present in `localStorage` after login.

---

## Tech Stack

| Package | Purpose |
|---|---|
| React 19 | UI framework |
| React Router 7 | Client-side routing |
| Axios | HTTP requests to the backend |
| React Toastify | Toast notifications |
| Tailwind CSS 3 | Utility-first styling |
| Vite 6 | Build tool and dev server |

---

## Folder Structure

```
admin/src/
├── assets/
│   └── assets.js              # Centralised asset imports
├── components/
│   ├── Navbar.jsx             # Top bar with role label, logout, and User Panel link
│   └── Sidebar.jsx            # Role-aware navigation sidebar
├── context/
│   ├── AdminContext.jsx       # Admin state and API calls
│   ├── AppContext.jsx         # Shared utilities (date formatting, currency)
│   └── DoctorContext.jsx      # Doctor state and API calls
├── pages/
│   ├── Admin/
│   │   ├── AddDoctor.jsx      # Form to create a new doctor profile
│   │   ├── AllAppointments.jsx # Full appointment list with cancel action
│   │   ├── Dashboard.jsx      # Admin stats and latest bookings
│   │   └── DoctorsList.jsx    # All doctors with availability toggle
│   ├── Doctor/
│   │   ├── DoctorAppointments.jsx  # Doctor's own appointment list
│   │   ├── DoctorDashboard.jsx     # Earnings, stats, latest bookings
│   │   └── DoctorProfile.jsx       # Editable doctor profile
│   └── Login.jsx              # Shared login form for Admin and Doctor
├── App.jsx                    # Conditional routing based on active token
├── main.jsx                   # Entry point, wraps app in context providers
└── index.css                  # Tailwind base styles
```

---

## Environment Variables

Create a `.env` file in the `admin/` directory:

```env
VITE_BACKEND_URL=http://localhost:4000
```

---

## Running the App

```bash
# Install dependencies
npm install

# Development server
npm run dev

# Production build
npm run build
```

---

## Routing

### Admin Routes (when `aToken` is present)

| Path | Component | Description |
|---|---|---|
| `/admin-dashboard` | `Dashboard` | Stats overview and latest bookings |
| `/all-appointments` | `AllAppointments` | Full appointment list |
| `/add-doctor` | `AddDoctor` | Add a new doctor |
| `/doctor-list` | `DoctorsList` | All doctors with availability toggle |
| `*` | Redirect → `/admin-dashboard` | Catch-all |

### Doctor Routes (when `dToken` is present)

| Path | Component | Description |
|---|---|---|
| `/doctor-dashboard` | `DoctorDashboard` | Earnings, stats, latest bookings |
| `/doctor-appointments` | `DoctorAppointments` | Own appointment list |
| `/doctor-profile` | `DoctorProfile` | Edit own profile |
| `*` | Redirect → `/doctor-dashboard` | Catch-all |

### Unauthenticated

| Path | Component |
|---|---|
| `/` | `Login` |
| `*` | Redirect → `/` |

---

## Authentication Flow

1. User selects **Admin** or **Doctor** on the login page and submits credentials.
2. On success, the JWT is stored in `localStorage` as `aToken` or `dToken` and set in the corresponding context.
3. `App.jsx` reads both tokens and renders the appropriate layout and routes.
4. Logout clears both tokens from state and `localStorage` and navigates to `/`.

---

## Role Detection

`App.jsx` checks `aToken` and `dToken` from their respective contexts:

```
aToken present → Admin layout + Admin routes
dToken present → Doctor layout + Doctor routes
Neither        → Login page
```

The `Navbar` and `Sidebar` components also read these tokens to display the correct role label and navigation links.
