# A2 — Database (Cơ sở dữ liệu)

> Tài liệu này mô tả data model của SnapOrSlap MVP dựa trên PostgreSQL migrations trong `Backend/src/lib/db/migrations`.

---

## 1) Tổng quan

| Hạng mục | Bằng chứng |
|---|---|
| Database | PostgreSQL |
| DB client | `pg` trong `Backend/src/lib/db.ts` |
| Schema chính | `Backend/src/lib/db/migrations/001_initial_schema.sql` |
| Migrations bổ sung | `002_1_user_stats_badges.sql`, `003_notification_indexes.sql`, `004_sprint9_history_recreate.sql`, `005_checkins_photo_columns.sql` |
| Migration runner | `Backend/scripts/migrate.js` |

---

## 2) ERD

```mermaid
erDiagram
  USERS ||--o{ FRIEND_REQUESTS : sends
  USERS ||--o{ FRIEND_REQUESTS : receives
  USERS ||--o{ CHALLENGES : creates
  USERS ||--o{ CHALLENGE_MEMBERS : joins
  CHALLENGES ||--o{ CHALLENGE_MEMBERS : has
  USERS ||--o{ CHECKINS : submits
  CHALLENGES ||--o{ CHECKINS : collects
  USERS ||--o{ NOTIFICATIONS : receives
  USERS ||--o{ ACTIVITIES : owns
  USERS ||--|| USER_STATS : has
  USERS ||--o{ USER_BADGES : earns
  BADGES ||--o{ USER_BADGES : maps
  USERS ||--o{ REFRESH_TOKENS : owns
  CHALLENGES ||--o{ CHALLENGES : recreates
```

---

## 3) Entity table

| Entity | Mục đích | Key fields | Quan hệ | Source |
|---|---|---|---|---|
| `users` | Tài khoản và profile. | `id`, `email`, `password_hash`, `username`, `display_name`, `avatar_url`, `bio`, `is_private`, `is_active` | Tạo challenge, tham gia challenge, có friends, check-ins, notifications. | `001_initial_schema.sql` |
| `friend_requests` | Friend request và accepted friendship. | `sender_id`, `receiver_id`, `status` | Hai FK tới `users`. | `001_initial_schema.sql` |
| `challenges` | Cấu hình và trạng thái challenge. | `title`, `creator_id`, `duration_days`, `frequency`, `reset_time`, `total_hearts`, `hearts_left`, `status`, `end_reason`, `final_stats` | Có nhiều members và check-ins; có thể recreate từ `parent_challenge_id`. | `001_initial_schema.sql`, `004_sprint9_history_recreate.sql` |
| `challenge_members` | Thành viên trong challenge. | `challenge_id`, `user_id`, `role`, `status`, `is_ready`, `joined_at` | Join table giữa `users` và `challenges`. | `001_initial_schema.sql` |
| `checkins` | Ảnh minh chứng theo cycle. | `challenge_id`, `user_id`, `cycle_number`, `evidence_url`, `caption`, `checked_in_at` | Belongs to user + challenge. | `001_initial_schema.sql`, `005_checkins_photo_columns.sql` |
| `notifications` | In-app notification. | `user_id`, `type`, `metadata`, `is_read`, `shown_at` | Belongs to user; dùng metadata JSONB cho challenge/friend/nudge. | `001_initial_schema.sql` |
| `activities` | Activity feed. | `user_id`, `type`, `metadata`, `created_at` | Belongs to user. | `001_initial_schema.sql` |
| `badges` | Badge catalog. | `name`, `slug`, `condition_type`, `condition_value` | Map qua `user_badges`. | `001_initial_schema.sql`, `002_1_user_stats_badges.sql` |
| `user_badges` | Badge user đã nhận. | `user_id`, `badge_id`, `earned_at` | Many-to-many giữa users và badges. | `001_initial_schema.sql` |
| `user_stats` | Thống kê tổng hợp. | `challenges_joined`, `challenges_completed`, `total_checkins`, `current_streak`, `best_streak` | 1-1 với user. | `002_1_user_stats_badges.sql` |
| `refresh_tokens` | Lưu refresh token hash. | `user_id`, `token_hash`, `expires_at`, `revoked_at` | Belongs to user. | `001_initial_schema.sql` |

---

## 4) Challenge lifecycle

```mermaid
stateDiagram-v2
  [*] --> formation: create challenge
  formation --> active: đủ member + ready + tới start time
  formation --> cancelled: host huỷ hoặc không đủ điều kiện
  active --> completed: hoàn thành duration
  active --> failed: hearts về 0
  active --> cancelled: host huỷ
  completed --> [*]
  failed --> [*]
  cancelled --> [*]
```

---

## 5) Data lifecycle

1. **User register**
   - Insert vào `users`.
   - Password được hash bằng bcrypt.
   - Insert refresh token hash vào `refresh_tokens`.

2. **Tạo / tham gia challenge**
   - Insert `challenges`.
   - Host được insert vào `challenge_members` với `role = host`, `status = accepted`.
   - Friends được mời sẽ có member row `status = invited`.
   - Invite tạo record trong `notifications`.

3. **Check-in bằng ảnh**
   - Backend tính current cycle.
   - Chặn duplicate check-in theo `challenge_id`, `user_id`, `cycle_number`.
   - Upload ảnh lên Cloudinary.
   - Lưu `evidence_url`, `caption`, `checked_in_at` trong `checkins`.

4. **Slap / Nudge**
   - Route kiểm tra active challenge và accepted membership.
   - Chặn tự nudge, chặn nudge member đã check-in, chặn nudge lặp trong cùng cycle.
   - Insert `notifications` type `nudge`.

5. **Kết thúc và History**
   - Challenge chuyển sang `completed`, `failed` hoặc `cancelled`.
   - History endpoints đọc dữ liệu finished challenge, gallery preview và final stats.
   - Recreate dùng `parent_challenge_id`.

---

## 6) Privacy & Security considerations

| Chủ đề | Ghi chú |
|---|---|
| Credentials | Password lưu dạng hash, không lưu plain text. |
| Tokens | Access token là JWT; refresh token lưu dạng hash. |
| Photo evidence | Ảnh proof lưu ở Cloudinary, DB chỉ lưu URL. |
| User-scoped APIs | Nhiều API vẫn dùng `user_id` query param; cần harden trước production thật. |
| Environment secrets | Không commit secret thật; `.env.example` chỉ nên chứa placeholder. |
| Cloudinary env | Source cần `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`; nên bổ sung vào `.env.example`. |

---

## 7) Ghi chú phạm vi MVP

- Không có bảng task riêng; MVP dùng cycle/check-in theo challenge.
- Không có bảng media riêng; ảnh proof được lưu bằng `checkins.evidence_url`.
- Friend relationship được biểu diễn bằng `friend_requests.status = accepted`, không có bảng `friendships` riêng.
- Slap/Nudge là notification/reminder, không trực tiếp trừ Hearts hay thay đổi trạng thái check-in.

---

### Điều hướng

- Trước: [A2 — Architecture](A2-Architecture)
- Sau: [A2 — Wireframes](A2-Wireframes)
- Home: [Home](../Home)
