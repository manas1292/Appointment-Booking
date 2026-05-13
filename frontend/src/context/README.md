# context/

React context providers for global state management.

---

## AppContext.jsx

The single global context for the patient-facing frontend. Wraps the entire app in `main.jsx`.

### State

| State | Initial Value | Description |
|---|---|---|
| `doctors` | `[]` | Full list of doctors from the backend |
| `token` | `localStorage.getItem('token') \|\| ''` | Patient JWT, persisted across sessions |
| `userData` | `false` | Authenticated patient's profile object, or `false` if not loaded |

### Exposed Values

| Value | Type | Description |
|---|---|---|
| `doctors` | Array | All doctors |
| `getDoctorsData` | Function | Fetches `/api/doctor/list` and updates `doctors` |
| `token` | String | Current auth token |
| `setToken` | Function | Update token (triggers profile reload via `useEffect`) |
| `userData` | Object \| false | Patient profile data |
| `setUserData` | Function | Directly mutate user data (used for optimistic UI in profile edit) |
| `loadUserProfileData` | Function | Fetches `/api/user/get-profile` and updates `userData` |
| `backendUrl` | String | `VITE_BACKEND_URL` env variable |
| `currencySymbol` | String | `'₹'` |

### Side Effects

- `getDoctorsData` is called once on mount.
- `loadUserProfileData` is called whenever `token` changes (login, page refresh with stored token).
- `userData.address`, `userData.gender`, and `userData.dob` are defaulted to safe empty values if missing from the API response.
