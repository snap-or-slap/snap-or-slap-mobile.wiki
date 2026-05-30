# A2 — Architecture (Kiến trúc hệ thống)

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Tài liệu này mô tả kiến trúc thiết kế của MVP dựa trên source code hiện tại: mobile app React Native/Expo, backend Next.js API, PostgreSQL, Cloudinary và các module chính.

---

## 1) Mục tiêu kiến trúc

| Mục tiêu | Ý nghĩa trong sản phẩm |
|---|---|
| **Social accountability** | Thói quen cá nhân được đặt vào bối cảnh nhóm, nơi mỗi thành viên ảnh hưởng tới kết quả chung. |
| **Photo-proof check-in** | Check-in yêu cầu ảnh minh chứng thay vì chỉ tick checkbox. |
| **Fast mobile interaction** | Người dùng có thể mở app, xem trạng thái, chụp ảnh, submit hoặc slap/nudge nhanh. |
| **Challenge lifecycle rõ ràng** | Challenge có các trạng thái Formation, Active, Completed, Failed, Cancelled. |
| **Tách lớp dễ mở rộng** | Mobile UI, state/API layer, backend API, database và media storage tách biệt. |
| **Bám sát MVP đã triển khai** | Mô tả dựa trên source, không thêm tính năng ngoài repo. |

---

## 2) Sơ đồ tổng quan hệ thống

```mermaid
flowchart LR
  User[Mobile User] --> App[React Native / Expo App]
  App --> Store[Redux Toolkit + RTK Query]
  Store --> Services[Feature Services + API Client]
  Services --> API[Next.js Backend API]
  API --> DB[(PostgreSQL)]
  API --> Media[Cloudinary - Check-in Proof Images]
  API --> Noti[(In-app Notifications)]
  App --> Camera[Expo Camera]
  App --> Local[AsyncStorage Session]
```

---

## 3) Kiến trúc mobile app

```mermaid
flowchart TB
  Entry[App.tsx / index.ts] --> Provider[AppProvider]
  Provider --> Theme[ThemeProvider + Design Tokens]
  Provider --> Redux[Redux Store]
  Redux --> RTK[RTK Query APIs]
  Provider --> Navigator[AppNavigator]

  Navigator --> Onboarding[Onboarding]
  Navigator --> Auth[Login / Register]
  Navigator --> Setup[Complete Profile / Setup Permissions]
  Navigator --> Home[HomeScreen]

  Home --> Challenges[Challenges Hub / Detail / Create / Camera]
  Home --> Friends[Friends / Requests / Add Friend]
  Home --> Notifications[Notifications]
  Home --> Profile[Profile]
```

---

## 4) Mapping tính năng với module

| Tính năng | Frontend source | Backend/API source | Ghi chú |
|---|---|---|---|
| Auth | `src/features/auth`, `src/store/api/authApi.ts` | `Backend/src/app/api/auth/*` | Login, register, refresh, signout, username check. |
| Profile | `src/features/profile` | `Backend/src/app/api/users/me*` | Setup profile, settings, stats, delete account. |
| Friends | `src/features/friends`, `src/store/api/friendApi.ts` | `Backend/src/app/api/friends/*`, `users/search` | Friend list, request, accept/decline, unfriend. |
| Challenges | `src/features/challenges`, `src/store/api/challengeApi.ts` | `Backend/src/app/api/challenges/*` | Create, list, detail, invite, join, ready, leave, cancel, history. |
| Photo Check-in | `CheckInCameraScreen.tsx`, `checkin.service.ts` | `Backend/src/app/api/challenges/[id]/checkins/route.ts` | Capture ảnh, upload multipart, lưu `evidence_url`. |
| Slap / Nudge | `ChallengeDetailScreen.tsx`, `checkinApi.ts` | `Backend/src/app/api/challenges/[id]/nudge/[memberId]/route.ts` | Tạo in-app notification cho member pending. |
| Notifications | `src/features/notifications`, `notificationApi.ts` | `Backend/src/app/api/notifications/*`, `sync/route.ts` | Inbox notification, mark read, delete, overlay sync. |
| History | `ChallengeHubScreen.tsx`, `ChallengeDetailScreen.tsx` | `users/me/challenges/history`, `challenges/[id]/history` | Xem challenge đã kết thúc và evidence feed. |

---

## 5) Vì sao React Native / Expo phù hợp?

Source xác nhận mobile app dùng React Native / Expo:

- `snap-or-slap-mobile/package.json` có `expo`, `react-native`, `expo-camera`, `expo-image-picker`, `expo-notifications`, `expo-updates`.
- `snap-or-slap-mobile/eas.json` có profile `development`, `preview` APK và `production`.
- `src/app/AppProvider.tsx` setup `SafeAreaProvider`, theme và Redux store.
- `src/store/index.ts` dùng Redux Toolkit + RTK Query.

Expo phù hợp với MVP vì cần camera flow, build APK nhanh, thử nghiệm trên Android, và dễ cấu hình môi trường qua EAS.

---

## 6) Kiến trúc hỗ trợ MVP flow như thế nào?

| MVP flow | Hỗ trợ kỹ thuật |
|---|---|
| Login / Register | Auth screens gọi `auth.service.ts`, backend trả user + token, session lưu bằng AsyncStorage. |
| Create Challenge | Wizard tạo challenge validate form, map payload rồi gọi `POST /api/challenges`. |
| Invite / Join | Challenge API tạo member invite, notification; member accept qua `/join`. |
| Photo Check-in | Camera screen chụp ảnh, gửi multipart `proof`, backend upload Cloudinary và insert `checkins`. |
| Slap / Nudge | UI chỉ hiển thị khi member pending; backend tạo notification và chặn spam theo cycle. |
| History | Finished challenge được đọc qua history endpoints và hiển thị trong History segment. |
| Notifications | Backend lưu notification trong DB; app hiển thị trong tab Notifications. |

---

## 7) Ghi chú Design vs Implementation

| Chủ đề | Design intent | Implemented behavior |
|---|---|---|
| Photo proof | Check-in cần bằng chứng ảnh. | Đã có camera screen và multipart upload trong `/checkins`. |
| Shared Hearts | Fail cycle ảnh hưởng tới cả squad. | Schema và cron/service có `hearts_left`, `total_hearts`, heart deduction. |
| Slap/Nudge | Bạn bè nhắc người pending. | Backend tạo in-app notification type `nudge`; không thay đổi check-in state. |
| Auth | App có token/session. | Auth issue JWT + refresh token; nhiều feature route vẫn yêu cầu `user_id` query. |
| Media storage | Ảnh proof lưu cloud. | Cloudinary service tồn tại; cần cấu hình env vars trên deployment. |
| Navigation | Mobile flow đơn giản, tập trung. | `HomeScreen` dùng local route state thay vì navigation library đầy đủ. |

---

### Điều hướng

- Sau: [A2 — Database](A2-Database)
- Home: [Home](../Home)
