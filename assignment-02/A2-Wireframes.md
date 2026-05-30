# A2 — Wireframes

This page documents the Assignment 2 UI/UX design reference for Snap Or Slap and connects it to the implemented mobile screens where source files are available.

The design objective is to make habit commitment visible, reduce check-in friction, make accountability playful, and keep mobile interaction short and focused.

---

## Target Users and Problem Recap

Snap Or Slap targets students, friend groups, and small squads who want social pressure around habit commitments. The product differentiates itself from a normal habit tracker by combining:

- visible group commitment,
- photo-proof check-ins,
- shared challenge hearts,
- playful slap/nudge reminders,
- challenge history and evidence.

---

## MVP User Journeys

```mermaid
flowchart TD
  Start["Open app"] --> Onboarding["Onboarding"]
  Onboarding --> Auth["Login or Register"]
  Auth --> Setup["Complete profile and permissions"]
  Setup --> Hub["Challenges hub"]
  Hub --> Create["Create challenge"]
  Create --> Invite["Invite friends"]
  Hub --> Join["Accept challenge invite"]
  Join --> Active["Active challenge"]
  Active --> Camera["Take photo proof"]
  Camera --> Submit["Submit check-in"]
  Active --> Slap["Nudge / Slap pending member"]
  Active --> History["View history / evidence feed"]
```

---

## Screen Inventory

| Screen | Purpose | User action | Related MVP feature | Implementation route/screen file |
|---|---|---|---|---|
| Onboarding | Explain proof, squad accountability, slap pressure. | Continue, skip, go to auth. | Onboarding | `src/features/onboarding/screens/OnboardingScreen.tsx` |
| Login | Authenticate existing account. | Enter email/password, submit. | Login | `src/features/auth/screens/LoginScreen.tsx` |
| Register | Create account. | Enter email/password/username. | Register | `src/features/auth/screens/RegisterScreen.tsx` |
| Complete Profile | Finish profile setup. | Enter profile information. | Account setup | `src/features/profile/screens/CompleteProfileScreen.tsx` |
| Setup Permissions | Prepare permissions. | Grant/continue permissions flow. | Camera/notification readiness | `src/features/profile/screens/SetupPermissionsScreen.tsx` |
| Home shell | Host bottom-tab experience. | Switch tabs. | Main app navigation | `src/features/home/screens/HomeScreen.tsx` |
| Challenges Hub | Show Active, Formation, History segments. | Create, refresh, open challenge, accept/decline invite. | Challenge discovery/status | `src/features/challenges/screens/ChallengeHubScreen.tsx` |
| Create Challenge | Multi-step challenge setup. | Enter info, schedule, rules, invite friends. | Create challenge | `src/features/challenges/screens/CreateChallengeScreen.tsx` |
| Challenge Detail | Challenge status, members, hearts, check-ins, actions. | Check in, invite, ready, slap, cancel/leave. | Challenge lifecycle | `src/features/challenges/screens/ChallengeDetailScreen.tsx` |
| Check-in Camera | Capture photo proof. | Grant camera permission, take photo, add caption, submit. | Photo check-in | `src/features/challenges/screens/CheckInCameraScreen.tsx` |
| Friends Hub | List and search friends. | Open requests, add friend, open profile. | Friends | `src/features/friends/screens/FriendsHubScreen.tsx` |
| Friend Requests | Manage incoming/outgoing requests. | Accept, decline, view user. | Friend request | `src/features/friends/screens/FriendRequestsScreen.tsx` |
| Add Friend | Search users and send request. | Search username, send request. | Invite friends | `src/features/friends/screens/AddFriendScreen.tsx` |
| Friend Profile / Preview | Relationship-aware profile view. | Remove friend, open request state. | Social graph | `src/features/friends/screens/FriendProfileScreen.tsx`, `UserProfilePreviewScreen.tsx` |
| Notifications | In-app notification inbox. | Mark read, open challenge, delete. | Notifications | `src/features/notifications/screens/NotificationsScreen.tsx` |
| Profile | Current user profile and settings. | View stats, theme/privacy, sign out/delete. | Profile | `src/features/profile/screens/ProfileScreen.tsx` |

---

## Visual References

The repository contains Figma-exported screen references and landing page mockups:

| Reference group | Source path |
|---|---|
| Onboarding | `snap-or-slap-mobile/src/figma-screen-references/B-Onboarding/*` |
| Authentication | `snap-or-slap-mobile/src/figma-screen-references/Authentication.png` |
| Friends | `snap-or-slap-mobile/src/figma-screen-references/C-01 Friends Hub/*`, `C-03 Friend Requests/*`, `C-05 Add-friend/*`, `C-06 User Profile Preview/*` |
| Challenges | `snap-or-slap-mobile/src/figma-screen-references/D_Challenges Hub/*` |
| Landing page mockups | `snap-or-slap-mobile/docs/assets/mockups/*` |

> Screenshot placeholder: add final APK screenshots for implemented Auth, Challenges, Friends, Check-in, Notifications, and Profile screens here.

---

## Design System

The implemented app has a local design system under `snap-or-slap-mobile/src/design-system`.

| Area | Verified implementation |
|---|---|
| Typography | `src/design-system/tokens/typography.tokens.ts`, `src/design-system/components/Text/AppText.tsx` |
| Color palette | `src/design-system/tokens/primitive.tokens.ts`, `semantic.tokens.ts`, generated light/dark semantic tokens |
| Icons | `src/design-system/icons/*`, including camera, heart, notification, user add, clock, medal, lock, eye, and arrows |
| Buttons | `src/design-system/components/Button/Button.tsx` |
| Cards | `src/design-system/components/Card/Card.tsx` |
| Badges/status | `src/design-system/components/Badge/Badge.tsx` |
| Screen wrapper | `src/design-system/components/Screen/Screen.tsx` |
| Bottom navigation | `src/features/home/components/HomeBottomTabBar.tsx` |
| Form inputs | Feature screens use `TextInput` styled with theme tokens; create challenge has field validation utilities. |
| Status indicators | Challenge status badges, member status pills, hearts, loading/error/empty states. |

Conceptually, the design system uses a brand-led mobile visual style with rounded cards, high-contrast status badges, strong action buttons, and proof-oriented camera/evidence surfaces. Exact color values should be read from the token files rather than duplicated in wiki text.

---

## Prototype Behavior

| Interaction | Designed / implemented behavior |
|---|---|
| Onboarding flow | Multi-slide education flow, then auth gateway. |
| Auth flow | Login and register screens switch through `AuthNavigator`. |
| Setup flow | Authenticated users pass through profile and permission setup before Home. |
| Challenge hub tabs | Active, Formation, and History segments are implemented with loading, empty, error, refresh, and polling states. |
| Create challenge | Step-based wizard: info, schedule, rules, invite; includes validation and review. |
| Challenge detail | Shows hero/status, hearts, members, check-in state, gallery/evidence, invite/manage actions. |
| Check-in | Camera permission state, capture, preview, optional caption, submit, retake, and error handling. |
| Nudge/Slap | Slap button appears only when a member is eligible; backend prevents self-slap and repeated nudges. |
| Notifications | Notification list supports unread counts and mark-read/delete services. |

---

## Public Links

| Resource | Link | Evidence |
|---|---|---|
| Behance case study | [Snap Or Slap — A Mobile App for Social Habit Tracker](https://www.behance.net/gallery/247641667/Snap-Or-Slap-A-Mobile-App-for-Social-Habit-Tracker) | Found in `snap-or-slap-mobile/docs/index.html`. |
| Figma design | [SOS App Figma file](https://www.figma.com/design/m0U0raXlIDOen0NE9AZZvS/SOS-App?t=gn6b0CzlxZMW7yDE-0) | Found in `snap-or-slap-mobile/docs/index.html`. |
| Landing page | [https://snap-or-slap-mobile.vercel.app/](https://snap-or-slap-mobile.vercel.app/) | Provided in assignment material; landing source exists in `snap-or-slap-mobile/docs`. |
| APK | TODO: add final APK download link. | No APK or Google Drive link was found in the workspace. |
| Survey | TODO: add survey link. | No survey link was found in the workspace. |
| Poster | TODO: add poster link. | No poster link was found in the workspace. |

---

## Assignment 2 to Assignment 3 Alignment

Assignment 2 design is the reference for Assignment 3 implementation. The current implementation follows the main design scope for onboarding, auth, challenge hub, friend flows, check-in camera, notifications, and profile. Some planned product ideas remain future improvements, especially real push notification token registration, richer proof review/rejection, and externally published APK/survey/poster assets.

---

### Navigation

- Previous: [A2 — Database](A2-Database)
- Next: [A2 — API Docs](A2-API-Docs)
- Home: [Home](../Home)
