# A2 — Wireframes (UI/UX Design)

> Trang này mô tả thiết kế UI/UX của SnapOrSlap MVP và mapping sang các màn hình đã triển khai trong source code.

---

## 1) Design objective

| Mục tiêu thiết kế | Ý nghĩa |
|---|---|
| Làm cam kết trở nên hữu hình | Người dùng thấy challenge, Hearts, member status và check-in proof rõ ràng. |
| Giảm ma sát check-in | Camera flow ngắn: mở camera, chụp, thêm caption nếu cần, submit. |
| Làm accountability vui hơn | Slap/Nudge tạo cảm giác “cà khịa” thân mật thay vì nhắc nhở khô khan. |
| Giữ tương tác ngắn và tập trung | Màn hình ưu tiên hành động chính, tránh dashboard quá phức tạp. |

---

## 2) Người dùng mục tiêu

SnapOrSlap hướng tới Gen Z, sinh viên, nhóm bạn thân, nhóm học tập/CLB hoặc nhóm rèn luyện. Vấn đề chính là duy trì thói quen một mình dễ chán, dễ tự thoả hiệp và thiếu hậu quả xã hội.

---

## 3) MVP user journeys

```mermaid
flowchart TD
  A[Mở app] --> B[Onboarding]
  B --> C[Login / Register]
  C --> D[Complete Profile / Permissions]
  D --> E[Challenges Hub]
  E --> F[Create Challenge]
  F --> G[Invite Friends]
  E --> H[Accept Invite / Join]
  H --> I[Active Challenge]
  I --> J[Photo Check-in]
  I --> K[Slap / Nudge Pending Member]
  I --> L[View Progress / Evidence]
  L --> M[History]
```

---

## 4) Screen inventory

| Screen | Mục đích | User action | MVP feature | Source |
|---|---|---|---|---|
| Onboarding | Giới thiệu proof, squad accountability, slap pressure. | Continue / skip / vào auth. | Onboarding | `src/features/onboarding/screens/OnboardingScreen.tsx` |
| Login | Đăng nhập. | Nhập email/password. | Auth | `src/features/auth/screens/LoginScreen.tsx` |
| Register | Tạo tài khoản. | Nhập email/password/username. | Auth | `src/features/auth/screens/RegisterScreen.tsx` |
| Complete Profile | Hoàn tất profile ban đầu. | Cập nhật thông tin cá nhân. | Profile setup | `src/features/profile/screens/CompleteProfileScreen.tsx` |
| Setup Permissions | Chuẩn bị quyền camera/notification. | Cấp quyền hoặc tiếp tục. | Setup | `src/features/profile/screens/SetupPermissionsScreen.tsx` |
| Home | Shell chính với bottom navigation. | Chuyển tabs. | Navigation | `src/features/home/screens/HomeScreen.tsx` |
| Challenges Hub | Xem Active / Formation / History. | Create, refresh, open, accept/decline invite. | Challenges | `src/features/challenges/screens/ChallengeHubScreen.tsx` |
| Create Challenge | Wizard tạo challenge. | Nhập info, schedule, rules, invite friends. | Create challenge | `src/features/challenges/screens/CreateChallengeScreen.tsx` |
| Challenge Detail | Xem trạng thái, member, Hearts, evidence, actions. | Check-in, invite, ready, slap, cancel/leave. | Challenge lifecycle | `src/features/challenges/screens/ChallengeDetailScreen.tsx` |
| Check-in Camera | Chụp ảnh proof. | Grant permission, take photo, caption, submit. | Photo proof | `src/features/challenges/screens/CheckInCameraScreen.tsx` |
| Friends Hub | Xem/search friends. | Add friend, requests, open profile. | Friends | `src/features/friends/screens/FriendsHubScreen.tsx` |
| Friend Requests | Quản lý request. | Accept/decline. | Friends | `src/features/friends/screens/FriendRequestsScreen.tsx` |
| Add Friend | Tìm user. | Search username, send request. | Friends | `src/features/friends/screens/AddFriendScreen.tsx` |
| Notifications | Inbox in-app notification. | Mark read, delete, open challenge. | Notifications | `src/features/notifications/screens/NotificationsScreen.tsx` |
| Profile | Hồ sơ, stats, settings. | Xem stats, đổi settings, sign out/delete. | Profile | `src/features/profile/screens/ProfileScreen.tsx` |

---

## 5) Design system

Source design system nằm tại `snap-or-slap-mobile/src/design-system`.

| Thành phần | Source |
|---|---|
| Typography | `tokens/typography.tokens.ts`, `components/Text/AppText.tsx` |
| Color palette | `tokens/primitive.tokens.ts`, `semantic.tokens.ts`, generated semantic tokens |
| Button | `components/Button/Button.tsx` |
| Card | `components/Card/Card.tsx` |
| Badge / status | `components/Badge/Badge.tsx` |
| Screen wrapper | `components/Screen/Screen.tsx` |
| Icons | `src/design-system/icons/*` |
| Bottom navigation | `src/features/home/components/HomeBottomTabBar.tsx` |

Thiết kế ưu tiên mobile-first, card rõ ràng, action button nổi bật, status badge dễ scan, và proof image đủ lớn để người dùng kiểm tra nhanh.

---

## 6) Prototype behavior

| Interaction | Thiết kế / triển khai |
|---|---|
| Onboarding | Nhiều slide giải thích concept, sau đó chuyển sang auth. |
| Auth | Login/Register chuyển qua `AuthNavigator`. |
| Challenge tabs | Active / Formation / History, có loading, empty, error và refresh state. |
| Create Challenge | Multi-step wizard: info, schedule, rules, invite, review. |
| Challenge Detail | Member status, Hearts, check-in action, invite/manage, gallery/evidence. |
| Photo Check-in | Camera permission, capture, preview, retake, caption, submit. |
| Slap/Nudge | Chỉ hiển thị khi member pending và đủ điều kiện. |
| Notifications | Inbox notification, unread count, mark read, delete. |

---

## 7) Link thiết kế & tài nguyên

| Resource | Link | Ghi chú |
|---|---|---|
| Behance | [Snap Or Slap case study](https://www.behance.net/gallery/247641667/Snap-Or-Slap-A-Mobile-App-for-Social-Habit-Tracker) | Có trong landing page source. |
| Figma | [SOS App](https://www.figma.com/design/m0U0raXlIDOen0NE9AZZvS/SOS-App?t=gn6b0CzlxZMW7yDE-0) | Có trong `docs/index.html`. |
| Landing page | [snap-or-slap-mobile.vercel.app](https://snap-or-slap-mobile.vercel.app/) | Static landing page. |
| Màn hình đã code | [Google Drive folder](https://drive.google.com/drive/folders/1ff2FPjfcCX-9XLZdIdtJLOIIDR-B_SXx?usp=sharing) | Evidence cho các màn hình đã triển khai. |
| Poster | [Google Drive folder](https://drive.google.com/drive/folders/1Ix5UyfjznxxsPvKkDBvxZtRiphQmpPta?usp=sharing) | Submission asset. |
| Survey | [Google Drive folder](https://drive.google.com/drive/folders/1kHJX-jNnLlRA00rm7P4avKug2FL-CYL6?usp=sharing) | Submission asset. |

APK release link được gom ở [Home](../Home) và [A3 Deployment](../assignment-03/A3-Deployment) để tránh lặp thông tin release ở nhiều trang.

---

## 8) Assignment 2 → Assignment 3

Assignment 2 là thiết kế tham chiếu cho Assignment 3. Source hiện tại đã triển khai các luồng chính: onboarding, auth, challenge hub, create challenge, friend flow, photo check-in, slap/nudge, notifications, profile và history. Evidence triển khai nằm ở folder màn hình đã code, APK build và coverage report trong Assignment 3.

---

### Điều hướng

- Trước: [A2 — Database](A2-Database)
- Sau: [A2 — API Docs](A2-API-Docs)
- Home: [Home](../Home)
