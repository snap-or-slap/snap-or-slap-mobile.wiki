# A2 — Database

This page documents the data model behind the Snap Or Slap MVP. The current repository exposes a real PostgreSQL schema through SQL migrations in `Backend/src/lib/db/migrations`, so this page is based primarily on those files and cross-checked with backend route handlers.

---

## Database Overview

| Area | Evidence |
|---|---|
| Database | PostgreSQL, accessed through `pg` in `Backend/src/lib/db.ts` |
| Schema source | `Backend/src/lib/db/migrations/001_initial_schema.sql` |
| Later schema changes | `002_1_user_stats_badges.sql`, `003_notification_indexes.sql`, `004_sprint9_history_recreate.sql`, `005_checkins_photo_columns.sql` |
| Migration runner | `Backend/scripts/migrate.js`, `Backend/src/lib/db/migrate.ts` |

---

## Main Domain Entities

| Entity | Purpose | Key fields | Relationships | Source file path |
|---|---|---|---|---|
| `users` | App account and profile identity. | `id`, `email`, `password_hash`, `username`, `display_name`, `avatar_url`, `bio`, `is_active`, `is_private`, `terms_agreed_at` | Owns challenges, memberships, requests, check-ins, notifications, refresh tokens. | `Backend/src/lib/db/migrations/001_initial_schema.sql` |
| `friend_requests` | Models friend requests and accepted friendships. | `sender_id`, `receiver_id`, `status`, `created_at` | Sender and receiver both reference `users`. | `001_initial_schema.sql` |
| `challenges` | Habit challenge configuration and lifecycle state. | `title`, `description`, `creator_id`, `duration_days`, `frequency`, `start_at`, `reset_time`, `total_hearts`, `hearts_left`, `status`, `end_reason`, `final_stats` | Created by a user; has many members and check-ins; may clone from `parent_challenge_id`. | `001_initial_schema.sql`, `004_sprint9_history_recreate.sql` |
| `challenge_members` | User participation in a challenge. | `challenge_id`, `user_id`, `role`, `status`, `is_ready`, `current_step`, `joined_at` | Links users to challenges; unique per challenge/user. | `001_initial_schema.sql` |
| `checkins` | Photo-proof submission for a challenge cycle. | `challenge_id`, `user_id`, `cycle_number`, `evidence_url`, `caption`, `checked_in_at` | Belongs to one user and one challenge. | `001_initial_schema.sql`, `005_checkins_photo_columns.sql` |
| `notifications` | In-app notification events. | `user_id`, `type`, `metadata`, `is_read`, `shown_at`, `created_at` | Belongs to one user; stores challenge/friend/nudge metadata. | `001_initial_schema.sql`, `003_notification_indexes.sql` |
| `activities` | User activity feed records. | `user_id`, `type`, `metadata`, `created_at` | Belongs to one user. | `001_initial_schema.sql` |
| `badges` | Badge catalog. | `name`, `slug`, `description`, `icon_url`, `condition_type`, `condition_value` | Referenced by `user_badges`. | `001_initial_schema.sql`, `002_1_user_stats_badges.sql` |
| `user_badges` | Badges earned by users. | `user_id`, `badge_id`, `earned_at` | Many-to-many join between users and badges. | `001_initial_schema.sql` |
| `user_stats` | Aggregated profile stats. | `challenges_joined`, `challenges_completed`, `total_checkins`, `current_streak`, `best_streak` | One row per user. | `002_1_user_stats_badges.sql` |
| `refresh_tokens` | Persistent refresh token store. | `user_id`, `token_hash`, `expires_at`, `revoked_at` | Belongs to one user. | `001_initial_schema.sql` |

---

## Entity Relationship Diagram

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
  USERS ||--|| USER_STATS : aggregates
  USERS ||--o{ USER_BADGES : earns
  BADGES ||--o{ USER_BADGES : awarded_as
  USERS ||--o{ REFRESH_TOKENS : owns
  CHALLENGES ||--o{ CHALLENGES : recreates
```

---

## Challenge Lifecycle Data Flow

```mermaid
stateDiagram-v2
  [*] --> formation: challenge created
  formation --> active: start time reached + enough accepted members + all ready
  formation --> cancelled: host delete/cancel or formation rule fails
  active --> completed: duration completed with hearts remaining
  active --> failed: hearts reach zero
  active --> cancelled: host cancels
  completed --> [*]
  failed --> [*]
  cancelled --> [*]
```

---

## Data Lifecycle

1. User registers through `/api/auth/register`.
   - A row is inserted into `users`.
   - Password is stored as `password_hash`.
   - A refresh token hash is inserted into `refresh_tokens`.

2. User creates or joins a challenge.
   - A row is inserted into `challenges`.
   - The creator is inserted into `challenge_members` as `role = host`, `status = accepted`.
   - Invited friends are inserted into `challenge_members` with `status = invited`.
   - Invite notifications are inserted into `notifications`.

3. Challenge enters active state.
   - Backend transition logic evaluates formation challenges.
   - The route handlers call shared transition services before listing/detail reads.
   - Active challenges track `hearts_left`, `current_step`, and cycle processing.

4. User performs photo check-in.
   - The current cycle is calculated.
   - The backend rejects duplicate check-ins for the same `challenge_id`, `user_id`, and `cycle_number`.
   - A photo proof is uploaded through Cloudinary when multipart form data is submitted.
   - A `checkins` row stores `evidence_url`, `caption`, and `checked_in_at`.

5. User sends nudge/slap.
   - The nudge route verifies active challenge membership.
   - It rejects self-nudges, already-checked-in targets, and repeated nudges in the same cycle.
   - A `notifications` row with `type = nudge` is created.

6. Challenge ends and history appears.
   - Finished challenges use `status` values `completed`, `failed`, or `cancelled`.
   - `final_stats`, `ended_at`, `end_reason`, and history endpoints support the history experience.
   - Recreate flow uses `parent_challenge_id`.

---

## Privacy and Security Considerations

| Concern | Current design / implementation note |
|---|---|
| User credentials | Passwords are hashed with bcrypt before storage. |
| Tokens | Auth returns JWT access tokens and opaque refresh tokens; refresh token hashes are stored in the database. |
| User-scoped APIs | Most feature route handlers currently require `user_id` query params even when the client also sends an Authorization header. |
| Photo evidence | Check-in proof images are uploaded to Cloudinary and stored as URLs in `checkins.evidence_url`. |
| Environment secrets | `.env.example` lists database, JWT, cron, and app URL variables. Actual secrets must not be committed. |
| Cloudinary secrets | `proofUploadService.ts` expects `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`; these are not currently listed in `Backend/.env.example`. |
| Privacy scope | Profile preview route returns relationship-aware data. Challenge evidence should be treated as squad-context proof, not public media. |

---

## Design vs Implementation Notes

| Topic | Note |
|---|---|
| Friend model | There is no separate `friendships` table. Accepted rows in `friend_requests` represent friendships. |
| Task/step model | There is no separate task table in the schema. Challenge cycles are represented through challenge duration, frequency, and `checkins.cycle_number`. |
| Media object model | There is no separate media table. Check-in media is stored as `evidence_url` on `checkins`; Cloudinary `publicId` is returned by the upload service but not stored in the current table. |
| Notification model | Nudges/slaps are stored as `notifications` with JSON metadata. |
| Push notification tokens | No push token registration table or API was found in the current backend. |

---

### Navigation

- Previous: [A2 — Architecture](A2-Architecture)
- Next: [A2 — Wireframes](A2-Wireframes)
- Home: [Home](../Home)
