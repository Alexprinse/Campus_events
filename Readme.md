# CampusEvents (Campus Event Management)

A web app for discovering, managing, and participating in campus events — with authentication, role-based access, and event workflows.

**Live site:** https://campusvents.vercel.app

---

## Tech Stack

- **Frontend:** React + TypeScript
- **Build tool:** Vite
- **Routing:** React Router (HashRouter)
- **Styling:** Tailwind CSS (+ PostCSS)
- **Auth & Database:** Firebase Authentication + Firestore
- **UI Icons:** lucide-react / react-feather

---

## Key Features (from current routes/pages)

- **Browse events** (`/events`)
- **Authentication**
  - Login (`/login`)
  - Sign up (`/signup`)
  - Email verification flow (`/verify-email`)
- **Dashboard** (protected, `/`)
- **Event details** (`/event/:eventId`, `/event-details/:eventId`)
- **Create event** (role-gated: organizer/admin) (`/create-event`)
- **Notifications** (protected) (`/notifications`)
- **Profile** (protected) (`/profile`)
- **Admin requests** (admin-only) (`/admin`)
- **Manage events** (protected) (`/manage-events`)
- **Event participants view** (protected) (`/event-participants/:eventId`)

Access control is enforced via protected routes and an additional email-verification gate for certain pages.

---

## Roles & Permissions

User role is stored in Firestore under:

- Collection: `users`
- Document id: `user.uid`
- Field used: `role`

Role-based UI and route access includes:
- `admin`: can access admin request page
- `organizer` or `admin`: can access event creation

---

## Project Structure (high level)

- `src/main.tsx` — app entry
- `src/App.tsx` — layout + routing
- `src/pages/` — application pages (Dashboard, Events, Admin, etc.)
- `src/components/` — reusable UI and route guards (e.g., `PrivateRoute`, `RequireEmailVerification`)
- `src/firebaseConfig.ts` — Firebase initialization (Auth + Firestore)
- `src/lib/` — shared libraries (e.g., Supabase client)

---

## Getting Started (Local Development)

### 1) Install dependencies
```bash
npm install
```

### 2) Run the dev server
```bash
npm run dev
```

### 3) Build for production
```bash
npm run build
```

### 4) Preview production build locally
```bash
npm run preview
```

---

## Firebase Setup Notes

This repo is configured for Firebase and uses:
- **Firebase Auth**
- **Firestore**
- Firebase project id (in config): `campus-event-cfe80`

The project also contains Firebase configuration files:
- `.firebaserc`
- `firebase.json` (includes a `functions` block and Firestore rules reference)

> Security note: If you plan to make this repository public or accept outside contributors, consider moving sensitive config values to environment variables and locking down Firebase rules.

---

## Scripts

- `npm run dev` — start Vite dev server
- `npm run build` — build the app
- `npm run lint` — run ESLint
- `npm run preview` — preview build output

---

## Deployment

The live app is currently hosted at:
- https://campusvents.vercel.app

You can also deploy using your preferred static hosting platform for Vite builds.

---

## License

No license file is currently detected in the repository. If you plan to open-source this project, add a `LICENSE` file (e.g., MIT, Apache-2.0, GPL-3.0).

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes + test locally
4. Open a pull request with a clear description
