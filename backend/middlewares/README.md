# middlewares/

Express middleware functions for authentication and file uploads. Applied per-route in the router files.

---

## authAdmin.js

Verifies that the request comes from a logged-in admin.

**Reads token from:** `req.headers.atoken` or `Authorization: Bearer <token>`

**Validation:**
- Token must be a valid JWT signed with `JWT_SECRET`.
- Decoded payload must contain `role: 'admin'`.

**On failure:** Returns `{ success: false, message: 'Not Authorized Login Again' }` (HTTP 200).

---

## authDoctor.js

Verifies that the request comes from a logged-in doctor.

**Reads token from:** `Authorization: Bearer <token>` or `req.headers.dtoken`

**Validation:**
- Token must be a valid JWT signed with `JWT_SECRET`.
- Decoded payload must contain `id` (doctor's MongoDB `_id`).

**On success:** Attaches `req.user = { id }` for use in controller functions.

**On failure:** Returns `{ success: false, message: 'Invalid or expired token' }` (HTTP 401).

---

## authUser.js

Verifies that the request comes from a logged-in patient.

**Reads token from:** `req.headers.token`

**Validation:**
- Token must be a valid JWT signed with `JWT_SECRET`.
- Decoded payload must contain `id` (user's MongoDB `_id`).

**On success:** Injects `req.body.userId` so controllers can identify the caller without a separate lookup.

**On failure:** Returns `{ success: false, message: 'Not Authorized Login Again' }` (HTTP 200).

---

## multer.js

Configures Multer for handling `multipart/form-data` file uploads.

- Uses `diskStorage` — files are saved to the OS temp directory with their original filename.
- Exported as `upload`; used as `upload.single('image')` on routes that accept a single image.

**Used on:**
- `POST /api/admin/add-doctor` — doctor profile image
- `POST /api/user/update-profile` — patient profile image

> Files are uploaded to Cloudinary immediately after Multer saves them, so no permanent local storage is needed.
