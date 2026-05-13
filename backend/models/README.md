# models/

Mongoose schema definitions for the three core entities. Each file exports a model using the `mongoose.models.X || mongoose.model(...)` pattern to prevent re-registration errors in hot-reload environments.

---

## userModel.js — `user` collection

Represents a patient account.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `name` | String | Yes | — | Display name |
| `email` | String | Yes | — | Unique, used for login |
| `password` | String | Yes | — | bcrypt hashed |
| `image` | String | No | Base64 PNG | Replaced with Cloudinary URL on upload |
| `phone` | String | No | `'000000000'` | |
| `address` | Object | No | `{ line1: '', line2: '' }` | |
| `gender` | String | No | `'Not Selected'` | |
| `dob` | String | No | `'Not Selected'` | Stored as date string |

---

## doctorModel.js — `doctor` collection

Represents a doctor profile created by the admin.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `name` | String | Yes | — | |
| `email` | String | Yes | — | Unique |
| `password` | String | Yes | — | bcrypt hashed |
| `image` | String | Yes | — | Cloudinary URL |
| `speciality` | String | Yes | — | e.g. `'Dermatologist'` |
| `degree` | String | Yes | — | e.g. `'MBBS'` |
| `experience` | String | Yes | — | e.g. `'5 Years'` |
| `about` | String | Yes | — | Bio / description |
| `available` | Boolean | No | `true` | Toggled by admin or doctor |
| `fees` | Number | Yes | — | Consultation fee |
| `slots_booked` | Object | No | `{}` | Map of `"D_M_YYYY"` → `[timeStrings]` |
| `address` | Object | Yes | — | `{ line1, line2 }` |
| `date` | Number | Yes | — | `Date.now()` at creation |

> Schema uses `{ minimize: false }` so that empty `slots_booked` objects are persisted correctly in MongoDB.

---

## appointmentModel.js — `appointment` collection

Represents a single booked appointment slot.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `userId` | String | Yes | — | References `user._id` (stored as string) |
| `docId` | String | Yes | — | References `doctor._id` (stored as string) |
| `slotDate` | String | Yes | — | Format: `"D_M_YYYY"` e.g. `"5_6_2025"` |
| `slotTime` | String | Yes | — | e.g. `"10:00 AM"` |
| `userData` | Object | Yes | — | Snapshot of user data at booking time |
| `docData` | Object | Yes | — | Snapshot of doctor data at booking time |
| `amount` | Number | Yes | — | Doctor's fee at time of booking |
| `date` | Number | Yes | — | `Date.now()` timestamp |
| `cancelled` | Boolean | No | `false` | Set by user, doctor, or admin |
| `payment` | Boolean | No | `false` | Set to `true` after Razorpay verification |
| `isCompleted` | Boolean | No | `false` | Set by doctor after consultation |

> `userData` and `docData` are embedded snapshots — they capture the state at booking time and will not reflect subsequent profile changes.
