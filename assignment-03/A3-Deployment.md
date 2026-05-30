# A3 — Deployment (Triển khai)

> Trang này mô tả cách build, cấu hình, deploy và release SnapOrSlap dựa trên source hiện tại.

---

## 1) Deployment architecture

```mermaid
flowchart LR
  APK[Android APK / Expo EAS Build] --> API[Backend API - Railway]
  API --> DB[(PostgreSQL)]
  API --> Cloudinary[Cloudinary - Photo Proof Storage]
  Landing[Static Landing Page - Vercel] --> Users[Public Visitors]
  Users --> APK
```

Release links chính:

| Resource | Link |
|---|---|
| APK build | [Expo EAS build](https://expo.dev/accounts/bkmobilesos/projects/MyApp/builds/7e78fbca-7780-4dec-90b7-6934cae6aa95) |
| Landing page | [snap-or-slap-mobile.vercel.app](https://snap-or-slap-mobile.vercel.app/) |
| Poster | [Google Drive folder](https://drive.google.com/drive/folders/1Ix5UyfjznxxsPvKkDBvxZtRiphQmpPta?usp=sharing) |
| Survey | [Google Drive folder](https://drive.google.com/drive/folders/1kHJX-jNnLlRA00rm7P4avKug2FL-CYL6?usp=sharing) |

---

## 2) Environment variables

Không commit secret thật. `.env.example` chỉ dùng placeholder; production secrets nên cấu hình trong Railway/EAS/Vercel.

### Frontend

Source: `snap-or-slap-mobile/.env.example`

| Variable | Mục đích |
|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | Backend API base URL. `apiClient.ts` tự normalize thêm `/api` nếu cần. |

`snap-or-slap-mobile/eas.json` hiện set backend Railway URL cho development, preview và production profiles.

### Backend

Source: `Backend/.env.example`, `Backend/src/lib/config.ts`, `Backend/src/lib/services/proofUploadService.ts`

| Variable | Mục đích |
|---|---|
| `NODE_ENV` | `development`, `production`, hoặc `test`. |
| `PORT` | Port backend. |
| `APP_BASE_URL` | Base URL của app/backend. |
| `DATABASE_URL` | PostgreSQL connection string. |
| `DIRECT_URL` | Optional direct URL cho migrations. |
| `DATABASE_SSL` | Optional SSL config. |
| `DATABASE_SSL_REJECT_UNAUTHORIZED` | Optional SSL certificate behavior. |
| `JWT_ACCESS_SECRET` | Secret ký access token. |
| `JWT_REFRESH_SECRET` | Refresh-token-related secret. |
| `CRON_SECRET` | Secret cho cron route. |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret. |

Ghi chú: Cloudinary vars được code sử dụng nhưng chưa có trong `Backend/.env.example`; nên bổ sung trước khi bàn giao production.

---

## 3) Frontend build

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

### Preview APK

Profile `preview` trong `eas.json`:

- distribution: internal,
- Android build type: `apk`,
- dùng `EXPO_PUBLIC_API_BASE_URL` trỏ tới Railway backend.

Build command:

```bash
eas build --platform android --profile preview
```

### Production Android build

Profile `production` build Android app bundle:

```bash
eas build --platform android --profile production
```

### OTA updates

`app.json` có Expo Updates URL. Tuy nhiên `package.json` chưa có script update riêng, nên nếu dùng OTA cần chạy theo Expo/EAS update workflow do team chọn.

---

## 4) Backend deployment

Source: `Backend/railway.toml`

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

Commands:

```bash
cd Backend
npm install
npm run typecheck
npm run test:coverage:ci
npm run build
npm run db:migrate
npm start
```

Migration command:

```bash
npm run db:migrate
```

Migration script dùng `DIRECT_URL` hoặc `DATABASE_URL`.

---

## 5) Landing page deployment

Source: `snap-or-slap-mobile/docs/README.md`

Landing page là static site trong `snap-or-slap-mobile/docs`.

| Vercel setting | Value |
|---|---|
| Framework Preset | Other |
| Root Directory | `docs` |
| Build Command | Leave empty |
| Output Directory | `.` |

Public URL:

[https://snap-or-slap-mobile.vercel.app/](https://snap-or-slap-mobile.vercel.app/)

---

## 6) CI/CD và Quality

| Area | Evidence |
|---|---|
| Mobile tests | `snap-or-slap-mobile/jest.config.js`, `package.json` scripts. |
| Backend tests | `Backend/jest.config.ts`, `package.json` scripts. |
| SonarCloud mobile | `snap-or-slap-mobile/sonar-project.properties`. |
| SonarCloud backend | `Backend/sonar-project.properties`. |
| GitHub Actions | Workspace snapshot không có `.github/workflows`; README có nhắc CI evidence nhưng cần xác nhận trên GitHub repo thật. |

Expected checks:

```bash
npm run typecheck
npm run test:coverage
```

Backend:

```bash
npm run typecheck
npm run test:coverage:ci
```

---

## 7) Release checklist

| Item | Status |
|---|---|
| Mobile tests pass | Coverage report generated in `snap-or-slap-mobile/coverage`; attach final run log if required |
| Backend tests pass | Coverage report generated in `Backend/coverage`; attach final run log if required |
| TypeScript checks pass | Cần final run log nếu giảng viên yêu cầu evidence riêng |
| Backend env vars configured in Railway | Cần xác nhận trên Railway project |
| PostgreSQL migrations run | Cần xác nhận trên production database |
| Cloudinary env vars configured | Cần xác nhận trên Railway environment |
| `EXPO_PUBLIC_API_BASE_URL` points to deployed backend | Configured in `eas.json` |
| Preview APK generated | [Expo EAS build](https://expo.dev/accounts/bkmobilesos/projects/MyApp/builds/7e78fbca-7780-4dec-90b7-6934cae6aa95) |
| APK uploaded to release location | Done via Expo EAS build page |
| Landing page public | Done |
| Behance case study public | Done |
| Survey link ready | [Google Drive folder](https://drive.google.com/drive/folders/1kHJX-jNnLlRA00rm7P4avKug2FL-CYL6?usp=sharing) |
| Poster link ready | [Google Drive folder](https://drive.google.com/drive/folders/1Ix5UyfjznxxsPvKkDBvxZtRiphQmpPta?usp=sharing) |

---

## 8) Known operational limitations

- Feature APIs còn phụ thuộc vào `user_id` query param.
- Cloudinary upload cần env vars chưa được document đầy đủ trong `.env.example`.
- Chưa thấy `.github/workflows` trong workspace snapshot.
- Legacy placeholder routes không nên dùng trong app runtime.

---

### Điều hướng

- Trước: [A3 — User Guide](A3-User-Guide)
- Home: [Home](../Home)
