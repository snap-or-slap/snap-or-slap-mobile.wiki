# A3 — Deployment

This page documents how Snap Or Slap is configured, built, deployed, and distributed based on the source files in the current workspace.

The deployment scope includes a mobile APK, backend API, PostgreSQL database, Cloudinary media upload, and static landing page.

---

## Deployment Architecture

```mermaid
flowchart LR
  APK["Android APK / Expo build"] --> API["Backend API on Railway"]
  API --> DB[("Railway PostgreSQL")]
  API --> Cloudinary["Cloudinary proof image storage"]
  API --> Sonar["SonarCloud quality project"]
  Landing["Static landing page on Vercel"] --> Users["Public visitors"]
  Users --> APK
```

---

## Environment Variables

Never commit real secret values. Use `.env` locally and provider-level secret management in Railway, EAS, or Vercel.

### Frontend

Source: `snap-or-slap-mobile/.env.example`

| Variable | Purpose |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | Base URL for backend API. `apiClient.ts` normalizes it to include `/api`. |

`snap-or-slap-mobile/eas.json` currently sets `EXPO_PUBLIC_API_BASE_URL` to the Railway backend for development, preview, and production profiles.

### Backend

Source: `Backend/.env.example`, `Backend/src/lib/config.ts`, `Backend/src/lib/services/proofUploadService.ts`

| Variable | Purpose |
|---|---|
| `NODE_ENV` | `development`, `production`, or `test`. |
| `PORT` | Backend port. |
| `APP_BASE_URL` | Public backend/app base URL used by backend config. |
| `DATABASE_URL` | PostgreSQL connection string. |
| `DIRECT_URL` | Optional direct migration connection string used by migration scripts. |
| `DATABASE_SSL` | Optional SSL behavior for database connections. |
| `DATABASE_SSL_REJECT_UNAUTHORIZED` | Optional SSL certificate behavior. |
| `JWT_ACCESS_SECRET` | Secret for signing access tokens. |
| `JWT_REFRESH_SECRET` | Refresh-token-related secret expected by config/tests. |
| `CRON_SECRET` | Secret used by cron job route authorization. |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for proof uploads. |
| `CLOUDINARY_API_KEY` | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret. |

Note: Cloudinary variables are required by `proofUploadService.ts` but are not currently listed in `Backend/.env.example`; they should be added before production handoff.

---

## Frontend Build

Source: `snap-or-slap-mobile/eas.json`

### Install

```bash
cd snap-or-slap-mobile
npm install
```

### Local development

```bash
npm start
npm run android
```

### EAS preview APK

The `preview` profile is configured with:

- internal distribution,
- Android build type `apk`,
- deployed backend API base URL.

Build command:

```bash
eas build --platform android --profile preview
```

### Production Android build

The `production` profile is configured for Android app bundle output:

```bash
eas build --platform android --profile production
```

### OTA updates

`app.json` includes Expo Updates config:

```json
{
  "updates": {
    "url": "https://u.expo.dev/898aea53-faa2-43f0-b5dd-7b8b1d589f3a"
  }
}
```

If OTA updates are used, publish with the Expo/EAS update workflow selected by the team. No explicit update script is present in `package.json`.

---

## Backend Deployment

Source: `Backend/railway.toml`

Railway config:

```toml
[build]
builder = "nixpacks"
buildCommand = "NODE_ENV=production npm run build"

[deploy]
startCommand = "NODE_ENV=production HOSTNAME=0.0.0.0 node .next/standalone/server.js"
healthcheckPath = "/api/health"
healthcheckTimeout = 60
restartPolicyType = "on_failure"
```

Backend commands:

```bash
cd Backend
npm install
npm run typecheck
npm run test:coverage:ci
npm run build
npm run db:migrate
npm start
```

Database migration command from `Backend/package.json`:

```bash
npm run db:migrate
```

The migration script uses `DIRECT_URL` or `DATABASE_URL`.

---

## Landing Page Deployment

Source: `snap-or-slap-mobile/docs/README.md`

The landing page is a static site under `snap-or-slap-mobile/docs`.

Recommended Vercel settings from the README:

| Setting | Value |
|---|---|
| Framework Preset | Other |
| Root Directory | `docs` |
| Build Command | Leave empty |
| Output Directory | `.` |

Public landing page:

[https://snap-or-slap-mobile.vercel.app/](https://snap-or-slap-mobile.vercel.app/)

---

## CI/CD and Quality

| Area | Current evidence |
|---|---|
| Mobile tests | `snap-or-slap-mobile/jest.config.js`, `package.json` scripts. |
| Backend tests | `Backend/jest.config.ts`, `package.json` scripts. |
| SonarCloud mobile | `snap-or-slap-mobile/sonar-project.properties`. |
| SonarCloud backend | `Backend/sonar-project.properties`. |
| GitHub Actions | README mentions workflow evidence, but no `.github/workflows` folder was present in this workspace snapshot. |

Expected CI checks:

```bash
npm run typecheck
npm run test:coverage
```

Backend CI equivalent:

```bash
npm run typecheck
npm run test:coverage:ci
```

---

## Release Checklist

| Item | Status |
|---|---|
| Mobile tests pass. | TODO: attach final run evidence. |
| Backend tests pass. | TODO: attach final run evidence. |
| TypeScript checks pass. | TODO: attach final run evidence. |
| Backend env vars configured in Railway. | TODO: verify deployment settings. |
| PostgreSQL migrations run. | TODO: verify migration output. |
| Cloudinary env vars configured. | TODO: add and verify. |
| Mobile `EXPO_PUBLIC_API_BASE_URL` points to deployed backend. | Configured in `eas.json`. |
| Preview APK generated. | TODO: add final APK link. |
| APK uploaded to Google Drive or release location. | TODO. |
| Landing page public. | `https://snap-or-slap-mobile.vercel.app/` |
| Behance case study public. | Available. |
| Survey link ready. | TODO. |
| Poster link ready. | TODO. |

---

## Known Operational Limitations

- Feature APIs mostly use `user_id` query params rather than enforcing Bearer token middleware.
- Push notification token registration is not implemented in the backend.
- Cloudinary upload requires environment variables not listed in `Backend/.env.example`.
- No APK download link was found in the repository snapshot.
- No GitHub Actions workflow file was present in the workspace snapshot, although README text references CI evidence.
- Backend media upload accepts proof images through the check-in endpoint; legacy proof/team placeholder routes should not be used.

---

### Navigation

- Previous: [A3 — User Guide](A3-User-Guide)
- Home: [Home](../Home)
