# A2 — API Docs

This page documents the design-stage API contracts and the backend integration expectations for Snap Or Slap. Endpoint paths are based on `snap-or-slap-mobile/src/services/api/apiRoutes.ts`, `Backend/src/app/api/**/route.ts`, and `Backend/src/app/api/docs/openapi.json`.

Base path: `/api`

---

## API Design Principles

| Principle | Current project evidence |
|---|---|
| RESTful resource naming | Routes use resource groups such as `/auth`, `/users`, `/friends`, `/challenges`, `/notifications`, and `/widget`. |
| JSON request/response | Most endpoints accept and return JSON. Multipart is used for photo check-in upload. |
| Validation | Backend uses Zod schemas in `Backend/src/lib/schemas/*` plus route-local validation. |
| Auth/session | Auth endpoints issue JWT access tokens and opaque refresh tokens. Most feature routes currently identify the user with `user_id` query params. |
| Error handling | Error responses usually follow `{ "error": "message" }`; validation can include `details`. |
| Secure file upload | `POST /api/challenges/{id}/checkins` supports multipart `proof`; Cloudinary validates file type and max size. |

---

## Endpoint Table

| Method | Path | Auth required | Purpose | Request body summary | Response summary | Source file |
|---|---|---|---|---|---|---|
| POST | `/auth/register` | No | Create account and tokens. | `email`, `password`, `username`, `terms_agreed`. | `user`, `access_token`, `refresh_token`. | `Backend/src/app/api/auth/register/route.ts` |
| POST | `/auth/login` | No | Login and issue tokens. | `email`, `password`. | `user`, `access_token`, `refresh_token`. | `Backend/src/app/api/auth/login/route.ts` |
| GET | `/auth/check-username` | No | Check username availability. | Query `username`. | `available`. | `Backend/src/app/api/auth/check-username/route.ts` |
| POST | `/auth/refresh` | Refresh token body | Rotate refresh token. | `refresh_token`. | New access/refresh token pair. | `Backend/src/app/api/auth/refresh/route.ts` |
| POST | `/auth/signout` | Refresh token body | Revoke refresh token. | `refresh_token`. | Success message. | `Backend/src/app/api/auth/signout/route.ts` |
| GET | `/users/me` | `user_id` query | Get current user. | None. | `user`. | `Backend/src/app/api/users/me/route.ts` |
| PATCH | `/users/me` | `user_id` query | Update profile. | `displayName`, `bio`, `isPrivate`. | Updated `user`. | `Backend/src/app/api/users/me/route.ts` |
| DELETE | `/users/me` | `user_id` query | Soft-delete account. | None. | Success message. | `Backend/src/app/api/users/me/route.ts` |
| GET | `/users/me/profile` | `user_id` query | Full profile. | None. | `user`, `stats`, `badges`, activities. | `Backend/src/app/api/users/me/profile/route.ts` |
| GET | `/users/search` | Optional `user_id` query | Search active users. | Query `q`. | `users`. | `Backend/src/app/api/users/search/route.ts` |
| GET | `/users/{userId}/profile` | Optional viewer `user_id` query | Relationship-aware profile preview. | None. | `user`, `relationship`, stats. | `Backend/src/app/api/users/[userId]/profile/route.ts` |
| GET | `/friends` | `user_id` query | List accepted friends. | Pagination query. | `friends`, `total`, `page`, `limit`. | `Backend/src/app/api/friends/route.ts` |
| POST | `/friends/request` | `user_id` query | Send friend request. | `receiver_id`. | `request`. | `Backend/src/app/api/friends/request/route.ts` |
| PUT | `/friends/request/{requestId}/respond` | `user_id` query | Accept/decline request. | `action`. | Updated request. | `Backend/src/app/api/friends/request/[requestId]/respond/route.ts` |
| GET | `/friends/requests/pending` | `user_id` query | List incoming requests. | None. | `requests`. | `Backend/src/app/api/friends/requests/pending/route.ts` |
| DELETE | `/friends/{friendUserId}` | `user_id` query | Remove friend. | None. | Success message. | `Backend/src/app/api/friends/[friendUserId]/route.ts` |
| GET | `/challenges` | `user_id` query | List user's challenges. | Query `status`, `page`, `limit`. | `challenges`, pagination. | `Backend/src/app/api/challenges/route.ts` |
| POST | `/challenges` | `user_id` query | Create formation challenge. | Challenge settings, optional `invitedUserIds`. | `challenge`. | `Backend/src/app/api/challenges/route.ts` |
| GET | `/challenges/public` | Optional `user_id` query | Browse public formation challenges. | Query `q`, pagination. | `challenges`, pagination. | `Backend/src/app/api/challenges/public/route.ts` |
| GET | `/challenges/{id}` | Optional `user_id` query | Challenge detail. | None. | `challenge`, `members`, `my_membership`. | `Backend/src/app/api/challenges/[id]/route.ts` |
| PATCH | `/challenges/{id}` | Host `user_id` query | Edit formation challenge. | Partial challenge settings. | `challenge`. | `Backend/src/app/api/challenges/[id]/route.ts` |
| DELETE | `/challenges/{id}` | Host `user_id` query | Delete formation or cancel active challenge. | None. | Message and id. | `Backend/src/app/api/challenges/[id]/route.ts` |
| POST | `/challenges/{id}/invite` | Accepted member `user_id` query | Invite friends. | `userIds`. | `invited`, `skipped`. | `Backend/src/app/api/challenges/[id]/invite/route.ts` |
| POST | `/challenges/{id}/join` | Invited `user_id` query | Accept challenge invite. | None. | `member`. | `Backend/src/app/api/challenges/[id]/join/route.ts` |
| POST | `/challenges/{id}/decline` | Invited `user_id` query | Decline challenge invite. | None. | `member`. | `Backend/src/app/api/challenges/[id]/decline/route.ts` |
| PUT | `/challenges/{id}/ready` | `user_id` query | Set ready status. | `isReady`. | Readiness summary. | `Backend/src/app/api/challenges/[id]/ready/route.ts` |
| POST | `/challenges/{id}/leave` | Member `user_id` query | Leave formation challenge. | None. | Success message. | `Backend/src/app/api/challenges/[id]/leave/route.ts` |
| GET | `/challenges/{id}/stats` | No user query in route | Challenge stats. | None. | Completion stats, member stats. | `Backend/src/app/api/challenges/[id]/stats/route.ts` |
| POST | `/challenges/{id}/checkins` | Member `user_id` query | Submit current-cycle proof. | Multipart `proof`, optional `caption`; or JSON `evidenceUrl`, `caption`. | `checkin`, totals, squad status. | `Backend/src/app/api/challenges/[id]/checkins/route.ts` |
| GET | `/challenges/{id}/checkins` | No user query in route | Check-in gallery. | Query `member_id`, pagination. | `checkins`, pagination. | `Backend/src/app/api/challenges/[id]/checkins/route.ts` |
| GET | `/challenges/{id}/checkins/today` | No user query in route | Current cycle member status. | None. | `members`, `cycle_number`, reset data. | `Backend/src/app/api/challenges/[id]/checkins/today/route.ts` |
| POST | `/challenges/{id}/nudge/{memberId}` | Nudger `user_id` query | Send slap/nudge reminder. | None. | Success message and target id. | `Backend/src/app/api/challenges/[id]/nudge/[memberId]/route.ts` |
| GET | `/users/me/challenges/history` | `user_id` query | Finished challenge list. | Query `result`, pagination. | Lifetime stats, challenges. | `Backend/src/app/api/users/me/challenges/history/route.ts` |
| GET | `/challenges/{id}/history` | `user_id` query | Finished challenge detail. | None. | Final stats, squadmates, gallery preview. | `Backend/src/app/api/challenges/[id]/history/route.ts` |
| POST | `/challenges/{id}/recreate` | `user_id` query | Clone finished challenge. | Optional snake_case overrides. | New challenge. | `Backend/src/app/api/challenges/[id]/recreate/route.ts` |
| GET | `/notifications` | `user_id` query | Notification inbox. | Query filters/pagination. | `notifications`, unread count. | `Backend/src/app/api/notifications/route.ts` |
| PUT | `/notifications/read` | `user_id` query | Mark selected/all read. | `notification_ids` or `mark_all`. | `updated_count`. | `Backend/src/app/api/notifications/read/route.ts` |
| DELETE | `/notifications/{id}` | `user_id` query | Delete notification. | None. | Success message. | `Backend/src/app/api/notifications/[id]/route.ts` |
| GET | `/sync` | `user_id` query | Fetch pending overlay notifications. | None. | `pending_overlays`. | `Backend/src/app/api/sync/route.ts` |
| GET | `/widget/summary` | `user_id` query | Compact home/widget summary. | None. | Current streak, active challenges, unread count. | `Backend/src/app/api/widget/summary/route.ts` |
| POST | `/crons/{jobName}` | `Authorization: Bearer <CRON_SECRET>` | Execute admin cron job. | None. | Job result. | `Backend/src/app/api/crons/[jobName]/route.ts` |

---

## Important Request / Response Examples

### Register

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "email": "alice@example.com",
  "password": "Password123!",
  "username": "alice_123",
  "terms_agreed": true
}
```

```json
{
  "user": {
    "id": "uuid",
    "email": "alice@example.com",
    "username": "alice_123",
    "display_name": null,
    "avatar_url": null
  },
  "access_token": "jwt",
  "refresh_token": "opaque-token"
}
```

### Login

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "alice@example.com",
  "password": "Password123!"
}
```

```json
{
  "user": {
    "id": "uuid",
    "email": "alice@example.com",
    "username": "alice_123",
    "display_name": "Alice",
    "avatar_url": null
  },
  "access_token": "jwt",
  "refresh_token": "opaque-token"
}
```

### Create Challenge

```http
POST /api/challenges?user_id=<creator-user-id>
Content-Type: application/json
```

```json
{
  "title": "Wake Up at 6AM",
  "description": "30 day wake-up challenge",
  "durationDays": 30,
  "frequency": "daily",
  "resetTime": "06:00",
  "totalHearts": 3,
  "maxMembers": 10,
  "isPrivate": false,
  "invitedUserIds": ["friend-user-id"]
}
```

```json
{
  "challenge": {
    "id": "uuid",
    "title": "Wake Up at 6AM",
    "status": "formation"
  }
}
```

### Submit Photo Check-in

```http
POST /api/challenges/<challenge-id>/checkins?user_id=<member-user-id>
Content-Type: multipart/form-data
```

Multipart fields:

| Field | Required | Notes |
|---|---:|---|
| `proof` | Yes | JPG, PNG, or WEBP; max 5 MB in Cloudinary upload service. |
| `caption` | No | Max 280 characters. |

```json
{
  "checkin": {
    "id": "uuid",
    "challenge_id": "uuid",
    "user_id": "uuid",
    "cycle_number": 1,
    "evidence_url": "https://res.cloudinary.com/...jpg",
    "caption": "Done"
  },
  "total_checkins": 1,
  "squad_status": {
    "hearts_left": 3,
    "members_checked_in": 1,
    "members_total": 2
  }
}
```

### Send Nudge / Slap

```http
POST /api/challenges/<challenge-id>/nudge/<member-id>?user_id=<sender-user-id>
```

```json
{
  "message": "Nudge sent successfully",
  "target_user_id": "uuid"
}
```

---

## Error Response Conventions

Common shape:

```json
{
  "error": "Validation failed",
  "details": [
    { "field": "email", "message": "Invalid email address" }
  ]
}
```

Common status codes found in route handlers:

| Status | Meaning |
|---:|---|
| 400 | Missing `user_id`, invalid JSON, validation failure, invalid action. |
| 401 | Invalid login credentials or refresh token. |
| 403 | Not accepted member, not receiver, disabled account, or forbidden access. |
| 404 | User, request, challenge, member, or notification not found. |
| 409 | Conflict such as already checked in, not active, no longer formation, already friends. |
| 429 | Nudge/slap already sent for this member in the current cycle. |
| 500 | Internal server error or media upload failure. |

---

## Open Questions / TODO

- Wire JWT/Bearer authentication into feature APIs or document `user_id` query params as the accepted MVP convention.
- Add Cloudinary variables to `Backend/.env.example`.
- Add Expo/APNs/FCM push token registration if push notifications become part of production scope.
- Add proof review/reject endpoints if peer review is required beyond proof submission.
- Remove or clearly deprecate legacy 501 endpoints such as `/api/teams` and `/api/teams/{id}/slap`.

---

### Navigation

- Previous: [A2 — Wireframes](A2-Wireframes)
- Next: [A3 — Source Code](../assignment-03/A3-Source-Code)
- Home: [Home](../Home)
