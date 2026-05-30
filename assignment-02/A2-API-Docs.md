# A2 — API Docs

> Trang này mô tả API contract ở mức thiết kế và hiện trạng triển khai backend. Source chính: `snap-or-slap-mobile/src/services/api/apiRoutes.ts`, `Backend/src/app/api/**/route.ts`, `Backend/src/lib/schemas/*`, `Backend/src/app/api/docs/openapi.json`.

Base path: `/api`

---

## 1) API design principles

| Nguyên tắc | Hiện trạng |
|---|---|
| RESTful resource naming | Route được nhóm theo `/auth`, `/users`, `/friends`, `/challenges`, `/notifications`. |
| JSON request/response | Phần lớn API dùng JSON; photo check-in dùng multipart khi upload ảnh. |
| Validation | Backend dùng Zod schemas và route-local validation. |
| Auth/session | Auth trả JWT access token + opaque refresh token; nhiều feature API vẫn dùng `user_id` query param. |
| Error convention | Thường trả `{ "error": "message" }`; validation có thể thêm `details`. |
| File upload | Check-in endpoint nhận multipart `proof`, upload lên Cloudinary. |

---

## 2) API groups

| Group | Mục đích | Frontend service |
|---|---|---|
| Auth | Register, login, refresh, signout, username check, change password. | `features/auth/services/auth.service.ts` |
| Users/Profile | Current user, profile, stats, activities, settings. | `features/profile/services/*`, `store/api/userApi.ts` |
| Friends | List friends, send/respond request, unfriend, search users. | `features/friends/services/friends.service.ts` |
| Challenges | Create/list/detail/invite/join/ready/leave/cancel/history/recreate. | `features/challenges/services/challenges.service.ts` |
| Check-ins | Submit photo proof, list gallery, today status. | `features/challenges/services/checkin.service.ts` |
| Slap/Nudge | Send nudge reminder and view recent nudges. | `checkin.service.ts`, `store/api/checkinApi.ts` |
| Notifications | Inbox, mark read, delete, sync overlays. | `features/notifications/services/notifications.service.ts` |

---

## 3) Endpoint table

| Method | Path | Auth required | Purpose | Body/query summary | Source |
|---|---|---|---|---|---|
| POST | `/auth/register` | No | Tạo account. | `email`, `password`, `username`, `terms_agreed`. | `Backend/src/app/api/auth/register/route.ts` |
| POST | `/auth/login` | No | Login. | `email`, `password`. | `Backend/src/app/api/auth/login/route.ts` |
| GET | `/auth/check-username` | No | Kiểm tra username. | Query `username`. | `auth/check-username/route.ts` |
| POST | `/auth/refresh` | Refresh token body | Rotate token. | `refresh_token`. | `auth/refresh/route.ts` |
| POST | `/auth/signout` | Refresh token body | Revoke refresh token. | `refresh_token`. | `auth/signout/route.ts` |
| GET | `/users/me` | `user_id` query | Lấy current user. | Query `user_id`. | `users/me/route.ts` |
| PATCH | `/users/me` | `user_id` query | Update profile. | `displayName`, `bio`, `isPrivate`. | `users/me/route.ts` |
| GET | `/users/me/profile` | `user_id` query | Full profile. | Query `user_id`. | `users/me/profile/route.ts` |
| GET | `/users/search` | Optional `user_id` | Search users. | Query `q`. | `users/search/route.ts` |
| GET | `/friends` | `user_id` query | List friends. | Pagination. | `friends/route.ts` |
| POST | `/friends/request` | `user_id` query | Send friend request. | `receiver_id`. | `friends/request/route.ts` |
| PUT | `/friends/request/{requestId}/respond` | `user_id` query | Accept/decline. | `action`. | `friends/request/[requestId]/respond/route.ts` |
| GET | `/friends/requests/pending` | `user_id` query | Incoming requests. | None. | `friends/requests/pending/route.ts` |
| DELETE | `/friends/{friendUserId}` | `user_id` query | Unfriend. | None. | `friends/[friendUserId]/route.ts` |
| GET | `/challenges` | `user_id` query | List joined challenges. | `status`, `page`, `limit`. | `challenges/route.ts` |
| POST | `/challenges` | `user_id` query | Create challenge. | Challenge settings + optional `invitedUserIds`. | `challenges/route.ts` |
| GET | `/challenges/public` | Optional `user_id` | Browse public formation challenges. | `q`, pagination. | `challenges/public/route.ts` |
| GET | `/challenges/{id}` | Optional `user_id` | Challenge detail. | Path `id`. | `challenges/[id]/route.ts` |
| PATCH | `/challenges/{id}` | Host `user_id` query | Edit formation challenge. | Partial challenge settings. | `challenges/[id]/route.ts` |
| DELETE | `/challenges/{id}` | Host `user_id` query | Delete/cancel challenge. | None. | `challenges/[id]/route.ts` |
| POST | `/challenges/{id}/invite` | Accepted member `user_id` | Invite friends. | `userIds`. | `challenges/[id]/invite/route.ts` |
| POST | `/challenges/{id}/join` | Invited `user_id` | Accept invite. | None. | `challenges/[id]/join/route.ts` |
| POST | `/challenges/{id}/decline` | Invited `user_id` | Decline invite. | None. | `challenges/[id]/decline/route.ts` |
| PUT | `/challenges/{id}/ready` | `user_id` query | Set ready state. | `isReady`. | `challenges/[id]/ready/route.ts` |
| POST | `/challenges/{id}/leave` | Member `user_id` | Leave formation challenge. | None. | `challenges/[id]/leave/route.ts` |
| GET | `/challenges/{id}/stats` | No user query in route | Challenge stats. | Path `id`. | `challenges/[id]/stats/route.ts` |
| POST | `/challenges/{id}/checkins` | Member `user_id` | Submit proof. | Multipart `proof`, optional `caption`; hoặc JSON `evidenceUrl`. | `challenges/[id]/checkins/route.ts` |
| GET | `/challenges/{id}/checkins` | No user query in route | Evidence gallery. | `member_id`, pagination. | `challenges/[id]/checkins/route.ts` |
| GET | `/challenges/{id}/checkins/today` | No user query in route | Current cycle status. | Path `id`. | `challenges/[id]/checkins/today/route.ts` |
| POST | `/challenges/{id}/nudge/{memberId}` | Nudger `user_id` | Send Slap/Nudge. | None. | `challenges/[id]/nudge/[memberId]/route.ts` |
| GET | `/users/me/challenges/history` | `user_id` query | Finished challenge list. | `result`, pagination. | `users/me/challenges/history/route.ts` |
| GET | `/challenges/{id}/history` | `user_id` query | Finished challenge detail. | Path `id`. | `challenges/[id]/history/route.ts` |
| POST | `/challenges/{id}/recreate` | `user_id` query | Clone finished challenge. | Optional snake_case overrides. | `challenges/[id]/recreate/route.ts` |
| GET | `/notifications` | `user_id` query | Notification inbox. | Filters + pagination. | `notifications/route.ts` |
| PUT | `/notifications/read` | `user_id` query | Mark read. | `notification_ids` hoặc `mark_all`. | `notifications/read/route.ts` |
| DELETE | `/notifications/{id}` | `user_id` query | Delete notification. | None. | `notifications/[id]/route.ts` |
| GET | `/sync` | `user_id` query | Pending overlay notifications. | None. | `sync/route.ts` |
| POST | `/crons/{jobName}` | `Authorization: Bearer <CRON_SECRET>` | Admin cron job. | None. | `crons/[jobName]/route.ts` |

---

## 4) Request / response examples

### 4.1 Register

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

### 4.2 Create Challenge

```http
POST /api/challenges?user_id=<creator-id>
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

### 4.3 Submit Photo Check-in

```http
POST /api/challenges/<challenge-id>/checkins?user_id=<member-id>
Content-Type: multipart/form-data
```

| Field | Required | Ghi chú |
|---|---:|---|
| `proof` | Yes | JPG, PNG hoặc WEBP; service giới hạn 5 MB. |
| `caption` | No | Tối đa 280 ký tự. |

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

### 4.4 Send Slap / Nudge

```http
POST /api/challenges/<challenge-id>/nudge/<member-id>?user_id=<sender-id>
```

```json
{
  "message": "Nudge sent successfully",
  "target_user_id": "uuid"
}
```

---

## 5) Error convention

```json
{
  "error": "Validation failed",
  "details": [
    { "field": "email", "message": "Invalid email address" }
  ]
}
```

| Status | Ý nghĩa |
|---:|---|
| 400 | Missing query, invalid JSON, validation error. |
| 401 | Invalid credentials/token. |
| 403 | Không có quyền hoặc không phải accepted member. |
| 404 | Không tìm thấy resource. |
| 409 | Conflict: đã check-in, challenge không active, invite không hợp lệ. |
| 429 | Đã nudge member này trong cycle hiện tại. |
| 500 | Internal error hoặc upload media lỗi. |

---

## 6) Open Questions / Follow-up

- Chuẩn hoá auth: hiện tại nhiều route vẫn dùng `user_id` query dù app có access token.
- Bổ sung Cloudinary env vars vào `Backend/.env.example`.
- Bổ sung evidence cuối: deployed API URL, Swagger/OpenAPI screenshot nếu cần nộp.
- Nếu production thật, cần harden access control cho các route user-scoped.

---

### Điều hướng

- Trước: [A2 — Wireframes](A2-Wireframes)
- Sau: [A3 — Source Code](../assignment-03/A3-Source-Code)
- Home: [Home](../Home)
