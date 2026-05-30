# A3 — Testing Report (Báo cáo kiểm thử)

> Trang này mô tả testing strategy, test evidence và coverage status của SnapOrSlap MVP dựa trên Jest config, test files, SonarCloud config và README.

---

## 1) Testing goals

| Mục tiêu | Ý nghĩa |
|---|---|
| Core logic correctness | Auth, challenge lifecycle, check-in, friends, notifications và validation chạy đúng. |
| API stability | Route handlers trả đúng status/shape và xử lý lỗi ổn định. |
| UI state reliability | Màn hình chính render được loading/empty/error/action states. |
| Demo flow không crash | Onboarding → Auth → Home → Challenge → Check-in → Notification chạy ổn trong demo. |

---

## 2) Tools

| Tool | Scope | Evidence |
|---|---|---|
| Jest + jest-expo | Mobile tests. | `snap-or-slap-mobile/jest.config.js` |
| React Native Testing Library | Render/interact với mobile components. | `@testing-library/react-native` trong `package.json` |
| Jest + ts-jest | Backend tests. | `Backend/jest.config.ts` |
| SonarCloud | Import LCOV và quality metrics. | `sonar-project.properties` ở FE/BE |
| Manual APK testing | Kiểm thử trên Android build thật. | [Expo EAS APK build](https://expo.dev/accounts/bkmobilesos/projects/MyApp/builds/7e78fbca-7780-4dec-90b7-6934cae6aa95) |

---

## 3) Commands

### Mobile frontend

```bash
cd snap-or-slap-mobile
npm install
npm test
npm run test:coverage
npm run test:ci
npm run typecheck
```

| Script | Command |
|---|---|
| `test` | `jest` |
| `test:watch` | `jest --watch` |
| `test:coverage` | `jest --coverage --watchAll=false` |
| `test:ci` | `jest --coverage --watchAll=false --runInBand` |
| `typecheck` | `tsc --noEmit` |

### Backend

```bash
cd Backend
npm install
npm test
npm run test:coverage
npm run test:coverage:ci
npm run typecheck
```

| Script | Command |
|---|---|
| `test` | `jest` |
| `test:watch` | `jest --watch` |
| `test:ci` | `jest --runInBand --ci` |
| `test:coverage` | `jest --coverage --runInBand` |
| `test:coverage:ci` | `jest --coverage --runInBand --ci` |
| `typecheck` | `tsc --noEmit` |

---

## 4) Coverage configuration

| Project | Reporters | Thresholds | Evidence |
|---|---|---|---|
| Mobile | `text`, `lcov`, `html`, `json-summary` | Statements 35%, branches 25%, functions 35%, lines 35% | `snap-or-slap-mobile/jest.config.js` |
| Backend | `text`, `text-summary`, `html`, `lcov`, `json-summary` | Statements 75%, branches 65%, functions 75%, lines 75% | `Backend/jest.config.ts` |

Generated output hiện có:

- `snap-or-slap-mobile/coverage/lcov.info`
- `snap-or-slap-mobile/coverage/lcov-report/index.html`
- `snap-or-slap-mobile/coverage/coverage-summary.json`
- `Backend/coverage/lcov.info`
- `Backend/coverage/lcov-report/index.html`
- `Backend/coverage/coverage-summary.json`

Có thể dùng `coverage/lcov-report/index.html` hoặc `coverage/index.html` trong từng repo làm bằng chứng trực quan khi nộp. Để điền số liệu vào docs hoặc import CI/SonarCloud, nên lấy từ `coverage-summary.json` và `lcov.info` vì đây là output có cấu trúc.

---

## 5) Coverage summary

| Area | Statements | Branches | Functions | Lines | Evidence path |
|---|---:|---:|---:|---:|---|
| Mobile frontend | 92.31% | 77.80% | 83.12% | 92.31% | `snap-or-slap-mobile/coverage/coverage-summary.json`, `snap-or-slap-mobile/coverage/lcov-report/index.html` |
| Backend | 89.54% | 78.17% | 87.58% | 90.42% | `Backend/coverage/coverage-summary.json`, `Backend/coverage/lcov-report/index.html` |

Target khuyến nghị: core modules nên đạt ít nhất 70% coverage. Backend config đã đặt threshold cao hơn; mobile config hiện thấp hơn và nên tăng dần sau khi bổ sung tests.

---

## 6) Tested modules found

### Mobile tests

| Area | Test files |
|---|---|
| Onboarding | `src/features/onboarding/__tests__/OnboardingScreen.test.tsx` |
| Home | `src/features/home/__tests__/HomeScreen.test.tsx` |
| Auth | `src/features/auth/__tests__/*`, `services/__tests__/auth.service.test.ts` |
| Challenges | `src/features/challenges/**/__tests__/*` |
| Friends | `src/features/friends/**/__tests__/*` |
| Profile | `src/features/profile/**/__tests__/*` |
| Notifications | `src/features/notifications/**/__tests__/*` |

### Backend tests

| Area | Test files |
|---|---|
| Auth APIs | `Backend/src/__tests__/api/auth.test.ts` |
| Challenge APIs | `challenges.test.ts`, `challenges-formation.test.ts`, `challenges-checkin.test.ts` |
| Friends APIs | `friends.test.ts` |
| Notifications APIs | `notifications.test.ts` |
| History APIs | `history.test.ts` |
| Health/Cron APIs | `health.test.ts`, `crons.test.ts` |
| Profile APIs | `profile.test.ts` |
| Lib/config/schema/middleware | `lib/config.test.ts`, `db.test.ts`, `schemas.test.ts`, `middleware.test.ts` |

---

## 7) Manual test cases

Status dưới đây phản ánh evidence đang có trong workspace/docs. Kết quả pass/fail cuối cùng nên chốt bằng một lần chạy APK final trên thiết bị Android. Evidence màn hình: [Google Drive folder](https://drive.google.com/drive/folders/1ff2FPjfcCX-9XLZdIdtJLOIIDR-B_SXx?usp=sharing).

| ID | Scenario | Steps | Expected result | Status |
|---|---|---|---|---|
| MT-01 | Install APK | Download APK, allow install, open app. | App launch không crash. | Evidence: [APK build](https://expo.dev/accounts/bkmobilesos/projects/MyApp/builds/7e78fbca-7780-4dec-90b7-6934cae6aa95) |
| MT-02 | Register | Register với email/password/username hợp lệ. | Account tạo thành công, vào setup flow. | Evidence folder |
| MT-03 | Login | Login với account có sẵn. | Vào main app. | Evidence folder |
| MT-04 | Add friend | Search username, send request, accept. | Friends list cập nhật. | Evidence folder |
| MT-05 | Create challenge | Tạo challenge với duration/hearts/friends. | Challenge xuất hiện ở Formation. | Evidence folder |
| MT-06 | Join challenge | Accept invite. | User trở thành accepted member. | Evidence folder |
| MT-07 | Photo check-in | Mở active challenge, chụp ảnh, submit. | Check-in hiện trong status/evidence. | Evidence folder |
| MT-08 | Slap/Nudge | Slap member pending. | Target nhận in-app notification; nudge lặp bị chặn. | Evidence folder |
| MT-09 | History | Mở challenge đã kết thúc. | History hiển thị stats/evidence. | Evidence folder |
| MT-10 | Backend unavailable | Đổi API URL sai hoặc tắt mạng. | App hiển thị error state, không crash. | Cần evidence manual riêng nếu giảng viên yêu cầu negative test |

---

## 8) Gaps & improvements

- Coverage report hiện có trong hai repo; khi nộp nên attach folder/report đúng với commit cuối.
- Có folder evidence cho màn hình đã code: [Google Drive folder](https://drive.google.com/drive/folders/1ff2FPjfcCX-9XLZdIdtJLOIIDR-B_SXx?usp=sharing).
- Cần E2E tests cho auth, create challenge, photo check-in, slap/nudge.
- Cần manual test evidence trên APK thật.
- Cần test edge cases cho camera permission, image upload failure, network timeout.
- Nếu yêu cầu CI evidence, cần bổ sung `.github/workflows` vì workspace snapshot hiện không có folder này.

---

### Điều hướng

- Trước: [A3 — Source Code](A3-Source-Code)
- Sau: [A3 — User Guide](A3-User-Guide)
- Home: [Home](../Home)
