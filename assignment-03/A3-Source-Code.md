# A3 — Source Code

This page documents the implemented source code structure for the Snap Or Slap MVP. It covers the mobile app, backend API, landing page source, major implementation flows, and known limitations based on the repository snapshot.

---

## Repository Overview

| Folder | Purpose |
|---|---|
| `snap-or-slap-mobile/` | React Native / Expo mobile application, design system, feature screens, service layer, tests, EAS config, and landing page source under `docs/`. |
| `Backend/` | Next.js App Router backend API, PostgreSQL migrations, route handlers, services, schemas, tests, Railway deployment config, and OpenAPI JSON. |
| `snap-or-slap-mobile.wiki/` | GitHub Wiki documentation. |

---

## Tech Stack

| Layer | Technology | Purpose | Evidence/source path |
|---|---|---|---|
| Mobile framework | React Native | Native mobile UI. | `snap-or-slap-mobile/package.json` |
| Mobile tooling | Expo SDK 55, EAS | Development, device APIs, APK/AAB builds, OTA config. | `package.json`, `app.json`, `eas.json` |
| Language | TypeScript | Typed frontend and backend code. | `tsconfig.json` in both projects |
| State | Redux Toolkit, RTK Query | App auth state and API cache/mutations. | `src/store/index.ts`, `src/store/api/*` |
| Local storage | AsyncStorage | Session persistence. | `src/services/api/session.ts` |
| Device camera | `expo-camera` | Photo-proof check-in capture. | `CheckInCameraScreen.tsx`, `package.json` |
| Notifications package | `expo-notifications` | Mobile notification capability dependency. | `package.json` |
| Backend framework | Next.js 15 App Router | API route handlers under `/api`. | `Backend/package.json`, `Backend/src/app/api/**/route.ts` |
| Database | PostgreSQL via `pg` | Persistent app data. | `Backend/src/lib/db.ts`, migrations |
| Validation | Zod | Request validation. | `Backend/src/lib/schemas/*` |
| Auth | bcrypt, jsonwebtoken, refresh token hashes | Password hashing and token issuance. | `Backend/src/app/api/auth/*`, `Backend/src/lib/auth/tokens.ts` |
| Media storage | Cloudinary | Check-in proof image upload. | `Backend/src/lib/services/proofUploadService.ts` |
| Testing | Jest, Testing Library, ts-jest, jest-expo | Unit/component/API tests. | `jest.config.js`, `Backend/jest.config.ts` |
| Code quality | SonarCloud config | Coverage and quality reporting. | `sonar-project.properties` in both projects |
| Backend deployment | Railway / Nixpacks | Backend build and run. | `Backend/railway.toml` |
| Landing page | Static HTML/CSS/JS | Public project site. | `snap-or-slap-mobile/docs/*` |

---

## Frontend Structure

```text
snap-or-slap-mobile/
├── App.tsx
├── index.ts
├── app.json
├── eas.json
├── src/
│   ├── app/
│   ├── design-system/
│   ├── features/
│   │   ├── auth/
│   │   ├── challenges/
│   │   ├── friends/
│   │   ├── home/
│   │   ├── notifications/
│   │   ├── onboarding/
│   │   ├── profile/
│   │   └── widget/
│   ├── services/
│   │   ├── api/
│   │   ├── analytics/
│   │   ├── notifications/
│   │   └── storage/
│   ├── shared/
│   ├── store/
│   ├── test-utils/
│   └── types/
└── docs/
```

| Area | Source |
|---|---|
| App entry | `App.tsx`, `index.ts`, `src/app/RootLayout.tsx` |
| Provider setup | `src/app/AppProvider.tsx` |
| Runtime flow | `src/app/AppNavigator.tsx` |
| Navigation shell | `src/features/home/screens/HomeScreen.tsx`, `HomeBottomTabBar.tsx` |
| Design system | `src/design-system/components`, `src/design-system/tokens`, `src/design-system/theme`, `src/design-system/icons` |
| API client | `src/services/api/apiClient.ts`, `apiRoutes.ts`, `session.ts`, `mappers.ts` |
| State management | `src/store/index.ts`, `src/store/slices/authSlice.ts`, `src/store/api/*` |
| Feature services | `src/features/*/services/*.ts` |
| Assets | `assets/`, `src/figma-screen-references/`, `docs/assets/` |
| Config/env | `.env.example`, `app.json`, `eas.json`, `sonar-project.properties`, `jest.config.js` |

---

## Backend Structure

```text
Backend/
├── src/
│   ├── app/
│   │   └── api/
│   └── lib/
│       ├── auth/
│       ├── db/
│       │   └── migrations/
│       ├── middleware/
│       ├── schemas/
│       └── services/
├── scripts/
├── package.json
├── railway.toml
├── jest.config.ts
└── sonar-project.properties
```

| Area | Source |
|---|---|
| API entry points | `Backend/src/app/api/**/route.ts` |
| Routing/controllers | Next.js route handlers grouped by folder path. |
| Services | `Backend/src/lib/services/*` |
| Database connection | `Backend/src/lib/db.ts` |
| Database schema | `Backend/src/lib/db/migrations/*.sql` |
| Validation schemas | `Backend/src/lib/schemas/*.ts` |
| Auth helpers | `Backend/src/lib/auth/tokens.ts`, `Backend/src/lib/middleware/withAuth.ts` |
| File/media upload | `Backend/src/lib/services/proofUploadService.ts` |
| Config/env | `Backend/src/lib/config.ts`, `Backend/.env.example` |
| API docs | `Backend/src/app/api/docs/openapi.json`, `Backend/src/app/api/docs/ui/route.ts` |

---

## Key Implemented Features

| Feature | User value | Main files | Implementation status |
|---|---|---|---|
| Onboarding | Explains product concept before account creation. | `src/features/onboarding/*` | Implemented |
| Login/Register | Account-based access. | `src/features/auth/*`, `Backend/src/app/api/auth/*` | Implemented |
| Profile setup | Lets new users complete profile and setup flow. | `src/features/profile/*`, `Backend/src/app/api/users/me*` | Implemented |
| Friends | Build social graph for invitations. | `src/features/friends/*`, `Backend/src/app/api/friends/*`, `users/search` | Implemented |
| Challenge hub | View active, formation, and history challenges. | `ChallengeHubScreen.tsx`, `challengeApi.ts`, `/api/challenges` | Implemented |
| Create challenge | Configure title, schedule, rules, privacy, invited friends. | `CreateChallengeScreen.tsx`, `createChallengeValidation.ts`, `/api/challenges` | Implemented |
| Challenge detail | View members, hearts, readiness, stats, evidence, management actions. | `ChallengeDetailScreen.tsx`, `/api/challenges/{id}` | Implemented |
| Photo check-in | Capture proof photo and submit for current cycle. | `CheckInCameraScreen.tsx`, `checkin.service.ts`, `/checkins`, `proofUploadService.ts` | Implemented |
| Nudge/Slap | Remind pending members. | `ChallengeDetailScreen.tsx`, `/nudge/{memberId}` | Implemented as in-app notification |
| Notifications | Show and manage in-app notifications. | `src/features/notifications/*`, `/api/notifications`, `/api/sync` | Implemented |
| History/recreate | View finished challenges and clone settings. | `/api/users/me/challenges/history`, `/api/challenges/{id}/history`, `/recreate` | Implemented |
| Push notification registration | Device push delivery. | No route found. | Future improvement |

---

## Important Implementation Flows

### Authentication

```mermaid
sequenceDiagram
  participant U as User
  participant App as Mobile app
  participant API as Backend API
  participant DB as PostgreSQL
  U->>App: Login/Register
  App->>API: POST /api/auth/login or /register
  API->>DB: Read/create user and refresh token hash
  API-->>App: user + access_token + refresh_token
  App->>App: Persist session in AsyncStorage
  App->>API: Feature API calls with user_id query and Authorization header
```

### Challenge Creation and Joining

The create flow lives in `CreateChallengeScreen.tsx`, validates the form, maps it to the backend payload, and calls `challengesService.createChallenge`. The backend inserts the challenge, creates the host membership, and creates invited member rows and notifications when invitees are supplied.

Joining is handled through `/api/challenges/{id}/join`, while readiness is handled by `/api/challenges/{id}/ready`.

### Photo Check-in

`CheckInCameraScreen.tsx` requests camera permission, captures a photo, optionally accepts a caption, and submits multipart form data through `submitCheckinWithPhoto`. The backend validates membership and active challenge state, prevents duplicate cycle check-ins, uploads the proof to Cloudinary, and inserts a `checkins` row.

### Nudge / Slap

The UI uses slap language. The backend endpoint is `/api/challenges/{id}/nudge/{memberId}`. It only creates a reminder notification; it does not mark a member done or deduct hearts. It prevents self-nudge, nudging a member who already checked in, and repeated nudges in the same cycle.

### History

Challenge history is supported through a current-user finished challenge list and per-challenge history detail. The recreate endpoint can create a new formation challenge from a finished challenge.

---

## Code Quality Notes

| Area | Notes |
|---|---|
| Separation of concerns | Feature folders keep screens, components, services, types, tests, and utilities close together. |
| Reusable UI | The app uses `Screen`, `AppText`, `Button`, `Card`, `Badge`, shared components, and design tokens. |
| API abstraction | `apiRoutes.ts`, `apiClient.ts`, service files, DTO mappers, and RTK Query endpoint injection centralize network calls. |
| Environment configuration | Frontend `.env.example` contains `EXPO_PUBLIC_API_BASE_URL`; backend `.env.example` contains DB/JWT/cron/app variables. |
| Tests | Both frontend and backend use Jest with coverage reporters and thresholds. |
| Known limitations | Feature APIs still rely heavily on `user_id` query params; push token registration is not implemented; Cloudinary env vars are not documented in backend `.env.example`; no `.github/workflows` folder was present in this workspace snapshot. |

---

### Navigation

- Previous: [A2 — API Docs](../assignment-02/A2-API-Docs)
- Next: [A3 — Testing Report](A3-Testing-Report)
- Home: [Home](../Home)
