# config/

Initializes third-party service connections. Both functions are called once at server startup in `server.js`.

---

## mongodb.js

Connects Mongoose to MongoDB Atlas (or any MongoDB URI).

```js
connectDB()
```

- Reads `MONGODB_URI` from `.env` and appends `/appointy` as the database name.
- Calls `process.exit(1)` on connection failure so the server does not start in a broken state.

**Required env var:** `MONGODB_URI`

---

## cloudinary.js

Configures the Cloudinary v2 SDK with project credentials.

```js
connectCloudinary()
```

- Must be called before any image upload operations (used in `addDoctor` and `updateProfile`).
- Does not return anything; configures the global Cloudinary instance.

**Required env vars:** `CLOUDINARY_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_SECRET_KEY`
