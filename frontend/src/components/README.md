# components/

Reusable UI components shared across pages. All components consume data from `AppContext` where needed.

---

## Navbar.jsx

Top navigation bar rendered on every page.

**Features:**
- Logo click navigates to `/`.
- Desktop nav links: Home, All Doctors, About, Contact — active link gets a primary-color underline.
- If logged in: shows user avatar with a dropdown menu (My Profile, My Appointments, Logout).
- If not logged in: shows a **Create Account** button linking to `/login`.
- On the home page (`/`), shows an **Admin Panel** button that opens the admin portal in a new tab.
- Mobile: hamburger menu with a full-screen slide-in overlay.

**Context used:** `token`, `setToken`, `userData`

---

## Footer.jsx

Site-wide footer with navigation links and contact info.

---

## Header.jsx

Hero section displayed at the top of the home page. Contains the main headline, a call-to-action button, and the header image.

---

## Banner.jsx

Call-to-action banner section on the home page, prompting users to create an account and book an appointment.

---

## SpecialityMenu.jsx

Horizontal scrollable list of specialty cards on the home page. Each card links to `/doctors/:speciality` to filter the doctors listing.

**Specialties:** General physician, Gynecologist, Dermatologist, Pediatricians, Neurologist, Gastroenterologist

---

## TopDoctors.jsx

Displays a grid of the first 10 doctors fetched from the backend. Each card links to `/appointment/:docId`. Includes a **More** button to navigate to the full doctors listing.

**Context used:** `doctors`

---

## RelatedDoctors.jsx

Shown at the bottom of the `Appointment` page. Displays up to 5 other doctors with the same specialty, excluding the currently viewed doctor.

**Props:**
| Prop | Type | Description |
|---|---|---|
| `speciality` | String | Specialty to filter by |
| `docId` | String | Current doctor's ID to exclude |

**Context used:** `doctors`
