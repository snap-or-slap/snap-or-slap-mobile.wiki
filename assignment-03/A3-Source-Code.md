# A3 — Source Code (Mã nguồn triển khai)

> Trang này mô tả cấu trúc source code đã triển khai cho SnapOrSlap MVP, dựa trên workspace hiện tại.

---

## 1) Repository overview

| Folder | Vai trò |
|---|---|
| `snap-or-slap-mobile/` | Mobile app React Native / Expo, design system, features, service layer, tests, EAS config và landing page source trong `docs/`. |
| `Backend/` | Next.js backend API, PostgreSQL migrations, route handlers, services, schemas, tests, Railway config và OpenAPI JSON. |
| `snap-or-slap-mobile.wiki/` | GitHub Wiki documentation. |

---

## 2) Tech stack

| Layer | Technology | Mục đích | Evidence |
|---|---|---|---|
| Mobile | React Native + Expo SDK 55 | Xây app mobile và dùng device APIs. | `snap-or-slap-mobile/package.json` |
| Language | TypeScript | Type safety cho FE/BE. | `tsconfig.json` |
| State | Redux Toolkit + RTK Query | Auth state, API cache, mutations. | `src/store/index.ts`, `src/store/api/*` |
| Local session | AsyncStorage | Lưu user/session trên device. | `src/services/api/session.ts` |
| Camera | `expo-camera` | Chụp ảnh proof. | `CheckInCameraScreen.tsx` |
| Backend | Next.js 15 App Router | API route handlers. | `Backend/src/app/api/**/route.ts` |
| Database | PostgreSQL + `pg` | Lưu users, challenges, checkins, notifications. | `Backend/src/lib/db.ts` |
| Validation | Zod | Validate request body/query. | `Backend/src/lib/schemas/*` |
| Auth | bcrypt + jsonwebtoken | Hash password, issue JWT. | `Backend/src/app/api/auth/*` |
| Media | Cloudinary | Upload ảnh check-in. | `Backend/src/lib/services/proofUploadService.ts` |
| Testing | Jest, Testing Library, ts-jest | Unit/component/API tests. | `jest.config.js`, `Backend/jest.config.ts` |
| Deploy | EAS, Railway, Vercel | APK, backend API, landing page. | `eas.json`, `railway.toml`, `docs/README.md` |

---

## 3) Frontend structure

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
│   │   └── profile/
│   ├── services/
│   ├── shared/
│   ├── store/
│   ├── test-utils/
│   └── types/
└── docs/
```

| Khu vực | Source |
|---|---|
| App entry | `App.tsx`, `index.ts`, `src/app/RootLayout.tsx` |
| Provider setup | `src/app/AppProvider.tsx` |
| App flow | `src/app/AppNavigator.tsx` |
| Home shell | `src/features/home/screens/HomeScreen.tsx` |
| Design system | `src/design-system/components`, `tokens`, `theme`, `icons` |
| API client | `src/services/api/apiClient.ts`, `apiRoutes.ts`, `session.ts`, `mappers.ts` |
| State | `src/store/index.ts`, `src/store/slices/authSlice.ts`, `src/store/api/*` |
| Feature services | `src/features/*/services/*.ts` |

---

## 4) Backend structure

```text
Backend/
├── src/
│   ├── app/api/
│   └── lib/
│       ├── auth/
│       ├── db/migrations/
│       ├── middleware/
│       ├── schemas/
│       └── services/
├── scripts/
├── package.json
├── railway.toml
├── jest.config.ts
└── sonar-project.properties
```

| Khu vực | Source |
|---|---|
| API route handlers | `Backend/src/app/api/**/route.ts` |
| DB connection | `Backend/src/lib/db.ts` |
| DB schema | `Backend/src/lib/db/migrations/*.sql` |
| Validation | `Backend/src/lib/schemas/*.ts` |
| Auth helper | `Backend/src/lib/auth/tokens.ts` |
| Upload ảnh | `Backend/src/lib/services/proofUploadService.ts` |
| Config | `Backend/src/lib/config.ts`, `Backend/.env.example` |
| API docs | `Backend/src/app/api/docs/openapi.json` |

---

## 5) Key implemented features

| Feature | Giá trị người dùng | Main files | Trạng thái |
|---|---|---|---|
| Onboarding | Hiểu concept trước khi dùng. | `src/features/onboarding/*` | Implemented |
| Login/Register | Account-based access. | `src/features/auth/*`, `Backend/src/app/api/auth/*` | Implemented |
| Profile setup | Hoàn tất hồ sơ và quyền ban đầu. | `src/features/profile/*` | Implemented |
| Friends | Kết bạn để mời vào challenge. | `src/features/friends/*`, `Backend/src/app/api/friends/*` | Implemented |
| Challenge Hub | Xem Active / Formation / History. | `ChallengeHubScreen.tsx`, `/api/challenges` | Implemented |
| Create Challenge | Tạo challenge với rules, schedule, invites. | `CreateChallengeScreen.tsx`, `/api/challenges` | Implemented |
| Challenge Detail | Theo dõi member, Hearts, proof, actions. | `ChallengeDetailScreen.tsx`, `/api/challenges/{id}` | Implemented |
| Photo Check-in | Chụp ảnh proof và submit. | `CheckInCameraScreen.tsx`, `/checkins`, `proofUploadService.ts` | Implemented |
| Slap/Nudge | Nhắc member pending. | `/api/challenges/{id}/nudge/{memberId}` | Implemented as in-app notification |
| Notifications | Inbox và notification state. | `src/features/notifications/*`, `/api/notifications` | Implemented |
| History/Recreate | Xem challenge đã kết thúc, clone settings. | `/history`, `/recreate` | Implemented |

---

## 6) Implementation flows

### Authentication

```mermaid
sequenceDiagram
  participant U as User
  participant App as Mobile App
  participant API as Backend API
  participant DB as PostgreSQL
  U->>App: Login/Register
  App->>API: POST /api/auth/login hoặc /register
  API->>DB: Read/create user + refresh token hash
  API-->>App: user + access_token + refresh_token
  App->>App: Save session bằng AsyncStorage
```

### Create / Join Challenge

`CreateChallengeScreen.tsx` validate form, map payload bằng `createChallengeMapper.ts`, rồi gọi `challengesService.createChallenge`. Backend insert challenge, host member, invited members và notification. Join/decline/ready dùng các route `/join`, `/decline`, `/ready`.

### Photo Check-in

`CheckInCameraScreen.tsx` xin camera permission, chụp ảnh, cho phép caption, rồi gọi `submitCheckinWithPhoto`. Backend kiểm tra membership, active state, duplicate cycle, upload Cloudinary và insert `checkins`.

### Slap / Nudge

UI dùng ngôn ngữ Slap; backend route là `/nudge/{memberId}`. Endpoint tạo notification, chặn tự nudge, chặn target đã check-in và chặn gửi lặp trong cùng cycle.

### History

History segment đọc finished challenges qua `/users/me/challenges/history`; detail history đọc `/challenges/{id}/history`.

---

## 7) Code Quality Notes

| Chủ đề | Ghi chú |
|---|---|
| Separation of concerns | Feature folders tách screens, components, services, types, tests, utils. |
| Reusable UI | Dùng `Screen`, `AppText`, `Button`, `Card`, `Badge`, icons và theme tokens. |
| API abstraction | `apiRoutes.ts`, `apiClient.ts`, service files, DTO mappers và RTK Query gom network logic. |
| Env config | Frontend có `.env.example`; backend có `.env.example`, Railway config và config validation. |
| Known limitations | Feature APIs còn dùng nhiều `user_id` query param; Cloudinary env vars cần bổ sung vào `.env.example`; không thấy `.github/workflows` trong workspace snapshot. |

---

### Điều hướng

- Trước: [A2 — API Docs](../assignment-02/A2-API-Docs)
- Sau: [A3 — Testing Report](A3-Testing-Report)
- Home: [Home](../Home)
