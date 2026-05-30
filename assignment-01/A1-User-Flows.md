<a id="top"></a>

# A1 — User Flows (Luồng người dùng)

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Tài liệu này mô tả các user flow quan trọng của MVP dựa trên SRS v1.0.0: Friends, Formation Flow, Core Loop (Photo Check-in/Hearts), Slap/Nudge, Notification và History.

---

## Mục lục

1. [Flow 1 — Kết bạn (Friends: Accept/Decline)](#flow-1--kết-bạn-friends-acceptdecline)  
2. [Flow 2 — Tạo Challenge + Formation (Strict Invitation)](#flow-2--tạo-challenge--formation-strict-invitation)  
3. [Flow 3 — Core Loop: Photo Check-in → Reset Step → Hearts](#flow-3--core-loop-photo-check-in--reset-step--hearts)  
4. [Flow 4 — Slap / Nudge Reminder](#flow-4--slap--nudge-reminder)  
5. [Flow 5 — Notifications & History](#flow-5--notifications--history)

---

## Flow 1 — Kết bạn (Friends: Accept/Decline)

### Mục tiêu

Thiết lập mối quan hệ **Friends (2 chiều)** để:

- xem profile, lịch sử hoạt động
- mời trực tiếp vào Challenge (không có invite link công khai)

### Mermaid diagram

```mermaid
flowchart TD
  A[User mở tab Friends] --> B[Gửi lời mời kết bạn]
  B --> C[Người nhận nhận request]
  C --> D{Chọn hành động}
  D -->|Accept| E[Trở thành Friends - quan hệ 2 chiều]
  D -->|Decline| F[Không tạo quan hệ]
  E --> G[Cho phép: xem profile đầy đủ và mời vào Challenge]
```

## Flow 2 — Tạo Challenge + Formation (Strict Invitation)

### Mục tiêu

Host tạo Challenge, mời tối thiểu 1 người từ Friends List. Challenge ở trạng thái FORMATION cho tới khi đủ accept.

### Mermaid diagram

```mermaid
flowchart TD
  A[Tab Challenges] --> B[Nhấn + Create Challenge]
  B --> C[Nhập cấu hình: Name, Step length N ngày, Reset time, Start/End, Hearts]
  C --> D[Chọn thành viên >= 1 từ Friends List]
  D --> E[Nhấn Create]
  E --> F[Challenge state = FORMATION]
  F --> G[Gửi lời mời trong app tới các thành viên]
  G --> H{Thành viên phản hồi?}
  H -->|Accept| I[Member state = JOINED]
  H -->|Decline| J[Member state = DECLINED]
  I --> K{Tới Start Date?}
  K -->|Chưa| L[Chờ thêm accept/decline]
  K -->|Đúng| M{Số JOINED >= 2? - tính cả Host}
  M -->|Có| N[Challenge state = ACTIVE]
  M -->|Không| O[Challenge bị hủy tự động]
```

## Flow 3 — Core Loop: Photo Check-in → Reset Step → Hearts

### Mục tiêu

Trong mỗi Step:

- mỗi người upload 01 ảnh (Rule of Proof)

- đến giờ Reset: nếu còn người PENDING → trừ Heart

### Mermaid diagram

```mermaid
flowchart TD
  A[Challenge ACTIVE] --> B[Mở Challenge View]
  B --> C[Auto focus Step hiện tại]
  C --> D{User trạng thái Step}
  D -->|PENDING| E[Open in-app Camera]
  E --> F[Chụp ảnh -> Upload]
  F --> G[Upload OK -> trạng thái user = DONE]
  D -->|DONE| H[Hiển thị ảnh đã upload]

  %% Reset evaluation
  C --> I[Đến thời điểm Reset Step]
  I --> J{100% members DONE?}
  J -->|Có| K[Step success -> giữ Hearts]
  J -->|Không| L[Step fail -> Hearts - 1]
  K --> M[Step mới bắt đầu]
  L --> M
  M --> C
```

### Notes (SRS rules):

Rule of Proof: mỗi Task/Step dùng 01 ảnh để chứng minh kết quả cuối.

- Hearts: fail step → trừ 1 Heart. Heart = 0 → Game Over.


## Flow 4 — Slap / Nudge Reminder

### Mục tiêu

Tăng áp lực xã hội đúng lúc bằng hành động Slap/Nudge đối với thành viên PENDING.

### Mermaid diagram

```mermaid
flowchart TD
  A[Challenge View - Step hiện tại] --> B[Danh sách thành viên + trạng thái]
  B --> C{Có member PENDING?}
  C -->|Không| D[Không hiển thị nút Slap]
  C -->|Có| E[Hiển thị nút Slap cạnh member PENDING]
  E --> F[User nhấn Slap]
  F --> G[Tạo in-app notification cho target]
  G --> H[Target mở tab Notifications hoặc Challenge]
  H --> I[Target mở app -> vào Challenge View]
  I --> J[Thực hiện check-in để DONE]
```



## Flow 5 — Notifications & History

### Mục tiêu

Notifications giúp người dùng theo dõi lời mời, Slap/Nudge và các sự kiện quan trọng. History giúp người dùng xem lại challenge đã hoàn thành, thất bại hoặc bị hủy.

### Mermaid diagram

```mermaid
flowchart TD
  A[Người dùng mở app] --> B[Tab Notifications]
  B --> C[Xem lời mời challenge, friend request, slap/nudge]
  C --> D{Notification liên quan Challenge?}
  D -->|Có| E[Mở Challenge Detail]
  D -->|Không| F[Đánh dấu đã đọc / xoá]
  E --> G{Challenge đã kết thúc?}
  G -->|Có| H[Hiển thị trong History]
  G -->|Không| I[Tiếp tục check-in hoặc nudge]
```

### Điều hướng

- ⬅️ Trước: [A1 - MVP-Features](A1-MVP-Features)
- ⬆️ [Về đầu trang](#top)
