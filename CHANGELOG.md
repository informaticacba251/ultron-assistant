# Changelog

## 3.2.0 — React frontend completion

- Completed the React + TypeScript SPA migration across authentication, dashboard, assistant, tasks, memory, agents, background, vision, integrations, tools, administration and settings.
- Preserved the Node.js Enterprise API and legacy HTML aliases while serving the compiled Vite bundle from `frontend/dist`.
- Added responsive application shell, role-aware navigation, protected routes and explicit backend-unavailable/auth-bootstrap states.
- Restored task, memory, conversation and agent exports; added confirmed bulk clearing, result copy/export and persistent focus mode.
- Added realtime job invalidation with REST polling fallback, local webcam lifecycle cleanup and explicit opt-in facial recognition.
- Added React test suites for API/auth, reCAPTCHA, vision profiles, downloads, focus mode and workflow actions.
- Build and Vitest execution remain pending dependency installation because this environment cannot resolve `registry.npmjs.org`; CI generates the lockfile and runs the actual build/tests.


## 3.1.0 — React Enterprise Frontend

- Migrated the main application to a React 19 + TypeScript + Vite single-page application.
- Added typed same-origin API access, cookie-based auth context and protected/admin routes.
- Migrated dashboard, assistant, tasks, memory, multi-agent, background, vision, integrations, tools, administration and settings views.
- Added React Query state synchronization and authenticated WebSocket invalidation with REST polling as fallback.
- Preserved legacy `.html` route aliases for existing bookmarks and OAuth callback navigation.
- Added client-side tests for API errors/session credentials, auth bootstrap, backend-unavailable state, reCAPTCHA configuration and facial profile validation.
- Added local Vite development proxy, Node/Vite type declarations and multi-stage Docker frontend build.
- Kept React/Vite packages in development dependencies; production image installs backend dependencies only.

### Verification notes

The backend/HTTP test suite can run without installing frontend packages. A real Vite build and Vitest execution require `npm install`/`npm ci`; the current working environment could not complete dependency resolution against the npm registry, and no synthetic lockfile was added.


## 3.1.1 — React workflow completion

- Added confirmed bulk actions for deleting completed tasks, clearing workspace tasks and memories, and clearing chat history.
- Added backend endpoint tests and source-contract checks for the React actions.
- Clarified first-time frontend dependency installation in the development guide.

- Restored task, memory, conversation and multi-agent result export actions in React.
- Added shared focus-mode control in the shell and Settings.
- Added safe browser JSON download and clipboard fallback services.


## 3.1.2 — React feature parity

- Restored JSON export for tasks, memory, conversation, local preferences and agent runs.
- Added copy-to-clipboard with browser fallback for agent results.
- Added persistent focus mode to the application shell and Settings.
- Added safe browser export utility tests and React workflow action tests.
