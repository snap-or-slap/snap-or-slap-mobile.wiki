# A2 — Architecture

This page documents the Assignment 2 design architecture for **Snap Or Slap**, based on the current mobile frontend, backend API, database migrations, and project documentation in this workspace.

The architecture is designed around a proof-based social habit loop: users join challenges with friends, submit photo evidence, track group progress, and use playful nudges/slaps to keep members accountable.

---

## Architecture Goals

| Goal | Design meaning |
|---|---|
| Social accountability | A challenge is not only a personal habit; it belongs to a group of accepted members. |
| Photo-proof check-in | A check-in requires image evidence instead of a simple checkbox. |
| Fast mobile interaction | Core actions are short: open app, check status, take photo, submit, nudge. |
| Clear challenge lifecycle | Challenges move through formation, active, completed, failed, or cancelled states. |
| Scalable separation | Mobile UI, API route handlers, PostgreSQL data, and media storage are separated. |
| Implementation traceability | The design maps to concrete source folders, API routes, migrations, and tests. |

---

## High-Level System Diagram

```mermaid
flowchart LR
  User["Mobile user"] --> App["React Native / Expo app"]
  App --> Store["Redux Toolkit + RTK Query"]
  Store --> Services["Feature services + API client"]
  Services --> API["Next.js backend API /api"]
  API --> DB[("PostgreSQL database")]
  API --> Media["Cloudinary image storage"]
  API --> Notifications[("In-app notifications table")]
  API --> Cron["Cron route handlers"]
  App --> Camera["Expo Camera"]
  App --> LocalStorage["AsyncStorage session"]
```

---

## Mobile App Layer Diagram

```mermaid
flowchart TB
  Entry["App.tsx / index.ts"] --> Provider["AppProvider"]
  Provider --> Theme["ThemeProvider + design tokens"]
  Provider --> Redux["Redux store"]
  Provider --> Navigator["AppNavigator"]

  Navigator --> Onboarding["OnboardingScreen"]
  Navigator --> Auth["AuthNavigator: Login / Register"]
  Navigator --> Setup["CompleteProfile / SetupPermissions"]
  Navigator --> Home["HomeScreen"]

  Home --> Challenges["ChallengeHub / Detail / Create / Camera"]
  Home --> Friends["FriendsHub / Requests / Add Friend / Profile Preview"]
  Home --> Notifications["NotificationsScreen"]
  Home --> Profile["ProfileScreen"]

  Redux --> RTK["RTK Query injected APIs"]
  RTK --> Services["auth, challenge, checkin, friend, profile, notification services"]
  Services --> ApiClient["apiClient + apiRoutes + session"]
```

---

## Feature-to-Module Mapping

| Feature | Mobile source | Backend/API source | Notes |
|---|---|---|---|
| Auth | `snap-or-slap-mobile/src/features/auth`, `src/store/api/authApi.ts` | `Backend/src/app/api/auth/*`, `Backend/src/lib/schemas/auth.ts` | Login, register, username check, refresh/signout, change password. |
| Friends | `src/features/friends`, `src/store/api/friendApi.ts` | `Backend/src/app/api/friends/*`, `Backend/src/app/api/users/search/route.ts` | Friend list, search, requests, accept/decline, unfriend. |
| Challenges | `src/features/challenges`, `src/store/api/challengeApi.ts` | `Backend/src/app/api/challenges/*`, `Backend/src/lib/schemas/challenge.ts` | Formation, active, history, invite, ready, leave, cancel, recreate. |
| Check-in | `src/features/challenges/screens/CheckInCameraScreen.tsx`, `src/features/challenges/services/checkin.service.ts` | `Backend/src/app/api/challenges/[id]/checkins/route.ts`, `Backend/src/lib/services/proofUploadService.ts` | Expo Camera captures proof; multipart upload is handled by check-in endpoint. |
| Nudge / Slap | `ChallengeDetailScreen.tsx`, `src/store/api/checkinApi.ts` | `Backend/src/app/api/challenges/[id]/nudge/[memberId]/route.ts` | UI label is slap; backend action is a nudge notification. |
| History | `ChallengeHubScreen.tsx`, `ChallengeDetailScreen.tsx` | `Backend/src/app/api/users/me/challenges/history/route.ts`, `Backend/src/app/api/challenges/[id]/history/route.ts` | Finished challenge list and history detail. |
| Notifications | `src/features/notifications`, `src/store/api/notificationApi.ts` | `Backend/src/app/api/notifications/*`, `Backend/src/app/api/sync/route.ts` | In-app notification list, mark read, delete, overlay sync. |
| Widget summary | `src/store/api/widgetApi.ts` | `Backend/src/app/api/widget/summary/route.ts` | Compact current-streak, active challenge, unread notification data. |

---

## Technology Fit

The source confirms a React Native / Expo mobile frontend:

- `snap-or-slap-mobile/package.json` uses `expo`, `react-native`, `expo-camera`, `expo-image-picker`, `expo-notifications`, and `expo-updates`.
- `snap-or-slap-mobile/eas.json` defines EAS development, preview APK, and production Android build profiles.
- `snap-or-slap-mobile/src/app/AppProvider.tsx` wires `SafeAreaProvider`, theme provider, and Redux store.
- `snap-or-slap-mobile/src/store/index.ts` configures Redux Toolkit and RTK Query.

Expo is appropriate for this MVP because the product needs camera capture, Android APK distribution, fast iteration, and managed build profiles while still supporting native device capabilities.

---

## How the Architecture Supports MVP Flows

| MVP flow | Architecture support |
|---|---|
| Login / Register | Auth screens call auth services, which call `/api/auth/login` and `/api/auth/register`; session values are persisted through `src/services/api/session.ts`. |
| View / Join / Create Challenge | Challenge screens use `challengeApi` and `challenges.service.ts` against `/api/challenges`, `/join`, `/invite`, and `/ready`. |
| Invite friends / Accept friend request | Friends screens and challenge detail use friend APIs and challenge invite APIs. |
| Photo check-in | `CheckInCameraScreen` captures a photo with Expo Camera and submits multipart form data to `/api/challenges/{id}/checkins`. |
| Nudge / Slap member | `ChallengeDetailScreen` calls the nudge mutation; the backend creates a `nudge` notification with rate limiting. |
| View history | Challenge hub history segment calls `/api/users/me/challenges/history`; challenge detail can display evidence feed/gallery. |
| Receive notifications | Notifications are stored in PostgreSQL and read through `/api/notifications`; no push token registration route is present in the current backend. |

---

## Design vs Implementation Notes

| Area | Design intent | Implemented behavior found in source |
|---|---|---|
| Social habit squad | Group habit accountability with friends. | `challenge_members`, friend requests, challenge invite/join/ready APIs are implemented. |
| Photo proof | Users submit photo evidence for the current cycle. | Camera screen and multipart upload through `/checkins` are implemented; Cloudinary upload service is present. |
| Slap/Nudge | Playful pressure to remind members. | Slap UI maps to `POST /api/challenges/{id}/nudge/{memberId}` and creates an in-app notification. |
| Push notifications | Product concept includes notifications. | Current source supports in-app notifications; no Expo push token registration API was found. |
| Authentication | JWT/token-based authenticated app. | Auth endpoints issue JWT access tokens and refresh tokens; most feature APIs still require `user_id` query params. |
| Media storage | Cloud-based media storage for proof images. | `Backend/src/lib/services/proofUploadService.ts` uses Cloudinary, but Cloudinary variables are not listed in `Backend/.env.example`. |
| Navigation | Mobile-first flow navigation. | App uses a local route state inside `HomeScreen`; placeholder files `src/navigation/RootNavigator.tsx` and `routes.ts` are not active. |
| CI/CD | Automated quality checks. | Jest and SonarCloud configs exist; `.github/workflows` was not present in this workspace snapshot. |

---

## Evidence Inspected

- `snap-or-slap-mobile/package.json`
- `snap-or-slap-mobile/app.json`
- `snap-or-slap-mobile/eas.json`
- `snap-or-slap-mobile/src/app/AppNavigator.tsx`
- `snap-or-slap-mobile/src/store/index.ts`
- `snap-or-slap-mobile/src/store/api/*`
- `snap-or-slap-mobile/src/services/api/*`
- `snap-or-slap-mobile/src/features/*`
- `Backend/src/app/api/**/route.ts`
- `Backend/src/lib/db/migrations/*.sql`
- `Backend/src/lib/services/proofUploadService.ts`
- `Backend/railway.toml`

---

### Navigation

- Next: [A2 — Database](A2-Database)
- Home: [Home](../Home)
