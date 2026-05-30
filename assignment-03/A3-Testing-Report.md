# A3 — Testing Report

This page documents the testing strategy, quality evidence, and current test coverage status for the Snap Or Slap MVP. It is based on the Jest configuration, test files, SonarCloud configuration, README files, and source structure found in the workspace.

---

## Testing Goals

| Goal | Meaning |
|---|---|
| Core business logic correctness | Validate auth, challenge lifecycle, check-in rules, friend relationships, notifications, schemas, and services. |
| API integration stability | Verify route handlers and service-layer behavior around request validation and response shape. |
| UI state reliability | Test key mobile screens, loading/empty/error states, tab changes, and form behavior. |
| No major crash in demo flow | Keep onboarding, auth, home, friends, challenge, check-in, notifications, and profile paths testable. |

---

## Tools and Evidence

| Tool | Scope | Evidence |
|---|---|---|
| Jest + jest-expo | Mobile unit/component tests. | `snap-or-slap-mobile/jest.config.js` |
| React Native Testing Library | Mobile screen/component rendering and interaction tests. | `@testing-library/react-native` in `package.json` |
| Jest + ts-jest | Backend API/lib tests. | `Backend/jest.config.ts` |
| SonarCloud | Coverage and code quality import from LCOV. | `sonar-project.properties` in both projects |
| Manual APK testing | Expected demo validation for installed Android build. | EAS preview APK profile exists in `snap-or-slap-mobile/eas.json`; APK link is TODO. |

---

## Commands

### Mobile frontend

```bash
cd snap-or-slap-mobile
npm install
npm test
npm run test:coverage
npm run test:ci
npm run typecheck
```

Actual scripts from `snap-or-slap-mobile/package.json`:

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

Actual scripts from `Backend/package.json`:

| Script | Command |
|---|---|
| `test` | `jest` |
| `test:watch` | `jest --watch` |
| `test:ci` | `jest --runInBand --ci` |
| `test:coverage` | `jest --coverage --runInBand` |
| `test:coverage:ci` | `jest --coverage --runInBand --ci` |
| `typecheck` | `tsc --noEmit` |

---

## Coverage Configuration

| Project | Coverage reporters | Thresholds | Evidence path |
|---|---|---|---|
| Mobile | `text`, `lcov`, `html`, `json-summary` | Statements 35%, branches 25%, functions 35%, lines 35% | `snap-or-slap-mobile/jest.config.js` |
| Backend | `text`, `text-summary`, `html`, `lcov`, `json-summary` | Statements 75%, branches 65%, functions 75%, lines 75% | `Backend/jest.config.ts` |

Coverage output is expected at:

- `snap-or-slap-mobile/coverage/lcov.info`
- `snap-or-slap-mobile/coverage/lcov-report/index.html`
- `Backend/coverage/lcov.info`
- `Backend/coverage/lcov-report/index.html`

No generated `coverage/lcov.info` file was found in this workspace snapshot, so exact measured percentages are not claimed here.

---

## Coverage Summary

| Area | Statements | Branches | Functions | Lines | Evidence path |
|---|---:|---:|---:|---:|---|
| Mobile frontend | TODO: run `npm run test:coverage` | TODO | TODO | TODO | `snap-or-slap-mobile/coverage/lcov.info` |
| Backend | TODO: run `npm run test:coverage:ci` | TODO | TODO | TODO | `Backend/coverage/lcov.info` |

Target for core modules: at least 70% coverage is recommended for auth, challenge, check-in, friends, notifications, and backend API validation. The backend config already sets a stricter global threshold than this target; the mobile config is currently lower.

---

## Tested Modules Found

### Mobile test files

| Area | Test files |
|---|---|
| Onboarding | `src/features/onboarding/__tests__/OnboardingScreen.test.tsx` |
| Home | `src/features/home/__tests__/HomeScreen.test.tsx` |
| Auth | `src/features/auth/__tests__/AuthScreens.test.tsx`, `AuthComponents.test.tsx`, `services/__tests__/auth.service.test.ts` |
| Challenges | `src/features/challenges/__tests__/*`, `screens/__tests__/*`, `components/__tests__/*`, `services/__tests__/*`, `utils/__tests__/*` |
| Friends | `src/features/friends/screens/__tests__/*`, `components/__tests__/*`, `services/__tests__/friends.service.test.ts`, `utils/__tests__/*` |
| Profile | `src/features/profile/screens/__tests__/*`, `components/__tests__/*`, `services/__tests__/*` |
| Notifications | `src/features/notifications/screens/__tests__/NotificationsScreen.test.tsx`, `services/__tests__/notifications.service.test.ts` |
| Widget | `src/features/widget/services/__tests__/widget.service.test.ts` |

### Backend test files

| Area | Test files |
|---|---|
| Auth APIs | `Backend/src/__tests__/api/auth.test.ts` |
| Challenge APIs | `challenges.test.ts`, `challenges-formation.test.ts`, `challenges-checkin.test.ts` |
| Friends APIs | `friends.test.ts` |
| Notifications APIs | `notifications.test.ts` |
| History APIs | `history.test.ts` |
| Health/Cron APIs | `health.test.ts`, `crons.test.ts` |
| Profile APIs | `profile.test.ts` |
| Config, DB, schemas, middleware | `lib/config.test.ts`, `db.test.ts`, `schemas.test.ts`, `middleware.test.ts` |

---

## Manual Test Cases

| Test case ID | Scenario | Steps | Expected result | Status |
|---|---|---|---|---|
| MT-01 | Install Android APK | Download APK, allow install from unknown sources, open app. | App launches without crash. | TODO: needs final APK link/test run |
| MT-02 | Register account | Open app, register with valid email/password/username. | Account is created and setup flow appears. | TODO: manual verification |
| MT-03 | Login | Login with existing credentials. | User reaches main app after setup checks. | TODO: manual verification |
| MT-04 | Add friend | Search username, send request, accept from second user. | Accepted friendship appears in friends list. | TODO: manual verification |
| MT-05 | Create challenge | Create challenge with title, duration, hearts, friends. | Formation challenge appears and invite notification is created. | TODO: manual verification |
| MT-06 | Join challenge | Open invite notification or formation item and accept. | User becomes accepted member. | TODO: manual verification |
| MT-07 | Ready/start challenge | Accepted members mark ready and start time is reached. | Challenge transitions to active. | TODO: manual verification |
| MT-08 | Photo check-in | Open active challenge, take photo, add caption, submit. | Check-in appears in member status/evidence feed. | TODO: manual verification |
| MT-09 | Nudge/slap | From active challenge, slap a pending member. | Target receives an in-app nudge notification; repeated nudge is blocked. | TODO: manual verification |
| MT-10 | History | Complete/fail/cancel challenge and open History. | Finished challenge appears with stats/evidence preview. | TODO: manual verification |
| MT-11 | Offline/backend unavailable | Disable network or use invalid API URL. | App shows recoverable error states, not a crash. | TODO: manual verification |

---

## Gaps and Improvements

- Add committed or attached coverage evidence for the final submission.
- Add E2E testing for auth, create challenge, check-in, and slap/nudge flows.
- Add camera permission edge-case tests and image upload failure tests.
- Add offline/network retry tests for API errors.
- Add push notification tests if push token registration is implemented later.
- Add CI workflow files to the repository snapshot if GitHub Actions evidence is required for grading; this workspace did not include `.github/workflows`.
- Align mobile coverage thresholds with the assignment target for core modules after coverage gaps are reduced.

---

### Navigation

- Previous: [A3 — Source Code](A3-Source-Code)
- Next: [A3 — User Guide](A3-User-Guide)
- Home: [Home](../Home)
