# A3 — User Guide

This user guide explains how to install and use the Snap Or Slap MVP on Android. It is written for course demo users and testers.

Snap Or Slap is a social habit challenge app where users create squad challenges, submit photo-proof check-ins, and nudge/slap members who have not checked in.

---

## Supported Platform

| Platform | Status |
|---|---|
| Android APK | Supported by the EAS preview build profile in `snap-or-slap-mobile/eas.json`. |
| Android target version | TODO: confirm final generated native target SDK from the APK/build output. The source `app.json` does not expose a target SDK value. |
| iOS | Expo iOS script exists, but this assignment guide focuses on Android APK distribution. |

---

## Installation Guide

1. Download the APK.
   - TODO: add final APK download link.

2. On Android, allow installation from unknown sources if the device asks for permission.

3. Open the APK file and install it.

4. Open **Snap Or Slap**.

5. Make sure the device has internet access because the app calls the deployed backend API configured in `eas.json`.

---

## Account Guide

### Register

1. Open the app.
2. Continue through onboarding.
3. Choose create account/register.
4. Enter email, password, and username.
5. Submit the form.
6. Complete the profile and permission setup screens if they appear.

Username rules from the backend:

- 4-20 characters,
- letters, numbers, and underscores only,
- unique username required.

Password rule from the backend:

- minimum 8 characters.

### Login

1. Open the app.
2. Choose login.
3. Enter email and password.
4. Submit.
5. The app restores the session on future launches using local device storage.

---

## Main User Flows

### Create Account

1. Open the app and finish onboarding.
2. Tap the account creation option.
3. Enter email, password, and username.
4. Submit.
5. Complete profile setup and permissions.

Expected result: the main app opens with bottom navigation.

### Find and Add Friend

1. Open the **Friends** tab.
2. Tap the add/find friend action.
3. Search by username.
4. Open the user preview.
5. Send a friend request.

Expected result: the request is sent and appears as pending until accepted.

### Accept Friend Request

1. Open the **Friends** tab.
2. Open friend requests.
3. Review incoming requests.
4. Accept or decline.

Expected result: accepted users appear in the friends list.

### Create Challenge

1. Open the **Challenges** tab.
2. Tap **Create Challenge**.
3. Enter challenge name, description, task instruction, and optional cover URL.
4. Choose schedule, duration, reset time, and frequency.
5. Set total hearts, max members, and privacy.
6. Invite friends if needed.
7. Review and submit.

Expected result: the challenge appears in the Formation segment.

### Invite Friend to Challenge

1. Open a formation challenge.
2. Use the invite friends action.
3. Select friends.
4. Submit invites.

Expected result: invited users receive an in-app challenge invite notification.

### Join Challenge

1. Open the invite from the challenge list or notification.
2. Accept the challenge invite.
3. Mark yourself ready if required.

Expected result: the challenge is visible as a joined challenge. When rules are satisfied, it can become active.

### Perform Photo Check-in

1. Open an active challenge.
2. Tap the check-in action.
3. Grant camera permission if prompted.
4. Take a photo.
5. Add an optional caption.
6. Submit.

Expected result: the app uploads the proof image, records the check-in, and returns to challenge detail with updated status.

### View Today Status and Progress

1. Open the **Challenges** tab.
2. Open an active challenge.
3. Review hearts, cycle/progress, member statuses, and evidence feed/gallery.

Expected result: checked-in members show done status; pending members can be nudged if allowed.

### Nudge / Slap Member

1. Open an active challenge.
2. Find a member who has not checked in for the current cycle.
3. Tap the slap/nudge action.

Expected result: the target member receives an in-app nudge notification. The app prevents nudging yourself, nudging someone already checked in, or repeatedly nudging the same member in the same cycle.

### View History

1. Open the **Challenges** tab.
2. Switch to the **History** segment.
3. Open a finished, failed, or cancelled challenge.

Expected result: history detail shows result information, stats, and available evidence preview.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| Cannot login | Confirm email/password, backend availability, and that the account is active. |
| Username rejected | Use 4-20 characters with only letters, numbers, and underscores. |
| Cannot upload image | Check internet connection, backend availability, Cloudinary configuration, and image size/type. The backend allows JPG, PNG, and WEBP up to 5 MB. |
| Camera permission issue | Open Android app settings and allow camera permission for Snap Or Slap. |
| Backend unavailable | The app may show loading/error states. Confirm `EXPO_PUBLIC_API_BASE_URL` points to the deployed backend. |
| Challenge not active | Formation challenges require accepted members, readiness, and start time conditions before active behavior applies. |
| Slap button disabled | The member may already be checked in, the challenge may not be active, or the current user may be trying to slap themselves. |
| App not updating | Install the latest APK or confirm Expo Updates configuration if OTA updates are being used. |

---

## Privacy Note

Photo evidence is used as check-in proof inside the challenge context. Users should avoid uploading sensitive, private, or unsafe images. The MVP stores proof image URLs and in-app social data on the backend, so demo data should be treated as shared project data.

---

### Navigation

- Previous: [A3 — Testing Report](A3-Testing-Report)
- Next: [A3 — Deployment](A3-Deployment)
- Home: [Home](../Home)
