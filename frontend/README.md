# Frontend — Appointy Patient Portal

The patient-facing React application. Allows users to browse doctors, book appointments, manage their profile, and pay via Razorpay.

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
frontend/src/
├── assets/
│   └── assets.js         # Centralised asset imports (images, icons)
├── components/
│   ├── Banner.jsx         # CTA banner section
│   ├── Footer.jsx         # Site-wide footer
│   ├── Header.jsx         # Hero section on the home page
│   ├── Navbar.jsx         # Top navigation bar
│   ├── RelatedDoctors.jsx # Related doctors shown on appointment page
│   ├── SpecialityMenu.jsx # Specialty filter cards on home page
│   └── TopDoctors.jsx     # Top doctors grid on home page
├── context/
│   └── AppContext.jsx     # Global state (doctors, auth token, user data)
├── pages/
│   ├── About.jsx          # About page
│   ├── Contact.jsx        # Contact page
│   ├── Doctors.jsx        # All doctors listing with specialty filter
│   ├── Home.jsx           # Home page (composes Header, SpecialityMenu, TopDoctors, Banner)
│   ├── Login.jsx          # Login / register toggle
│   ├── MyAppointment.jsx  # Patient's appointment list with payment actions
│   └── MyProfile.jsx      # Editable patient profile
├── Appointment.jsx        # Doctor detail + slot booking page
├── App.jsx                # Route definitions
├── main.jsx               # React entry point, wraps app in context providers
└── index.css              # Tailwind base styles
```

---

## Environment Variables

Create a `.env` file in the `frontend/` directory:

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

---

## Running the App

```bash
# Install dependencies
npm install

# Development server (accessible on local network)
npm run dev

# Production build
npm run build
```

---

## Routing

| Path | Component | Auth Required |
|---|---|---|
| `/` | `Home` | No |
| `/doctors` | `Doctors` | No |
| `/doctors/:speciality` | `Doctors` (filtered) | No |
| `/appointment/:docId` | `Appointment` | No (login required to book) |
| `/login` | `Login` | No |
| `/about` | `About` | No |
| `/contact` | `Contact` | No |
| `/my-profile` | `MyProfile` | Yes |
| `/my-appointments` | `MyAppointment` | Yes |

---

## Global State — `AppContext`

Provided to the entire app via `AppContextProvider` in `main.jsx`.

| Value | Type | Description |
|---|---|---|
| `doctors` | Array | All doctors fetched from `/api/doctor/list` |
| `getDoctorsData` | Function | Re-fetches the doctors list |
| `token` | String | JWT stored in `localStorage` under key `token` |
| `setToken` | Function | Updates token in state and triggers profile load |
| `userData` | Object \| false | Authenticated user's profile data |
| `setUserData` | Function | Directly update user data in state |
| `loadUserProfileData` | Function | Re-fetches user profile from `/api/user/get-profile` |
| `backendUrl` | String | Value of `VITE_BACKEND_URL` |
| `currencySymbol` | String | `'₹'` |

---

## Authentication Flow

1. User submits login/register form on `/login`.
2. On success, the JWT is saved to `localStorage` and `setToken` is called.
3. `AppContext` detects the token change and calls `loadUserProfileData`.
4. Protected pages read `token` from context; if absent, redirect to `/login`.
5. Logout removes `token` from `localStorage`, clears state, and navigates to `/login`.

---

## Payment Flow (Razorpay)

1. User clicks **Pay Online** on `/my-appointments`.
2. Frontend calls `POST /api/user/payment-razorpay` to create a Razorpay order.
3. The Razorpay checkout modal opens using `window.Razorpay` (loaded via CDN script in `index.html`).
4. On payment success, the handler calls `POST /api/user/verifyRazorpay` with the payment response.
5. Backend verifies the order status and marks `appointment.payment = true`.
