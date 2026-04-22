# Copilot instructions for this repository

## Build, test, and lint commands

This repo has no root workspace scripts. Run commands from `frontend` or `backend`.

| Area | Command | Notes |
| --- | --- | --- |
| Frontend dev server | `cd frontend && npm start` | CRA app on port 3000 by default |
| Frontend build | `cd frontend && npm run build` | Production build |
| Frontend tests | `cd frontend && npm test -- --watchAll=false` | Jest via `react-scripts` |
| Single frontend test | `cd frontend && npm test -- --watchAll=false --runTestsByPath src\path\to\file.test.jsx` | Use when a test file exists |
| Backend dev server | `cd backend && npm run dev` | Uses local `nodemon` |
| Backend production-style start | `cd backend && npm start` | Runs `node index.js` |
| Seed sample data | `cd backend && npm run seed` | Populates MongoDB with sample data |

There is no dedicated lint script in either package. `backend\package.json` also contains a placeholder `npm test` script that always fails and should not be treated as a real test suite.

Local development assumes MongoDB is running, the backend reads `.env` from `backend`, the frontend reads `.env` from `frontend`, the backend serves on port `8000`, and the frontend targets it through `REACT_APP_BASE_URL`.

## High-level architecture

- The frontend is a React 18 + CRA app in `frontend\src`. `src\index.js` wraps the app with MUI `ThemeProvider`, Redux `Provider`, and a global `ToastContainer`.
- Routing lives in `frontend\src\App.js`. The app first dispatches `checkAuthAsync`, then builds different route trees for admins vs regular users based on `loggedInUser?.isAdmin`. Most pages are thin wrappers that compose feature components.
- Frontend domain logic is organized by feature folder under `frontend\src\features`. The common pattern is:
  - `*Api.jsx`: axios calls
  - `*Slice.jsx`: Redux Toolkit async thunks, reducers, selectors
  - `components\`: UI for that feature
- All frontend API calls go through `frontend\src\config\axios.js`, which sets `withCredentials: true` and uses `REACT_APP_BASE_URL`. Authentication depends on the backend cookie, not a token stored in local storage.
- App bootstrap is split between two hooks:
  - `useAuthCheck` runs once on load and checks the auth cookie
  - `useFetchLoggedInUserDetails` loads the full user record plus brands/categories, and for non-admin users also loads cart, address, and wishlist data
- The backend is an Express app in `backend\index.js`. It connects to MongoDB, applies shared middleware, and mounts per-resource routers at `/auth`, `/users`, `/products`, `/orders`, `/cart`, `/brands`, `/categories`, `/address`, `/reviews`, and `/wishlist`.
- Backend request handling is router -> controller -> Mongoose model. There is no separate service layer; controllers query/update models directly.
- Related documents are populated in controllers before being returned. Product, cart, wishlist, review, and order responses often already contain nested brand/category/product/user data, so new frontend code should not assume IDs-only payloads.

## Key conventions

- Product deletion is soft-delete, not hard-delete. `DELETE /products/:id` sets `isDeleted: true`, and restore uses `PATCH /products/undelete/:id`.
- Product filtering is role-sensitive through query params. In `backend\controllers\Product.js`, deleted products are filtered out only when the request includes `user` in the query string; user-facing product fetches should keep sending that flag.
- Redux selectors read from capitalized reducer keys such as `state.AuthSlice` and `state.ProductSlice` because the store registers reducers under those exact names in `frontend\src\app\store.js`.
- Async frontend APIs usually throw `error.response.data` from the `*Api.jsx` layer and let the slice store the rejected `action.error`. Match that pattern when adding a new feature unless you are intentionally refactoring error handling across the app.
- Auth responses are intentionally sanitized. Backend auth code uses `sanitizeUser` to reduce user payloads to `_id`, `email`, `isVerified`, and `isAdmin`; if a screen needs profile fields like `name`, fetch `/users/:id` after auth instead of expanding the login payload.
- Route protection is verification-based. `Protected` allows access only when `loggedInUser?.isVerified` is truthy, and admin routing is handled separately in `App.js`.
- Pagination counts are passed through the `X-Total-Count` response header. The backend explicitly exposes that header via CORS, and frontend product/wishlist flows already read totals from headers instead of the JSON body.
