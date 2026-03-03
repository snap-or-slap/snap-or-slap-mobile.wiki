<a id="top"></a>

# A1 — User Flows (Luồng người dùng)

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Tài liệu này mô tả các user flow quan trọng của MVP dựa trên SRS v1.0.0: Formation Flow, Core Loop (Check-in/Reject/Hearts), Slap (P2P Push), và Widget states.

---

## Mục lục

1. [Flow 1 — Kết bạn (Friends: Accept/Decline)](#flow-1--kết-bạn-friends-acceptdecline)  
2. [Flow 2 — Tạo Challenge + Formation (Strict Invitation)](#flow-2--tạo-challenge--formation-strict-invitation)  
3. [Flow 3 — Core Loop: Check-in → Peer Review (Reject) → Reset Step → Hearts](#flow-3--core-loop-check-in--peer-review-reject--reset-step--hearts)  
4. [Flow 4 — Slap (P2P Push Notification)](#flow-4--slap-p2p-push-notification)  
5. [Flow 5 — Widget: Active vs Idle](#flow-5--widget-active-vs-idle)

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
  F --> G[Gửi lời mời - push/in-app - tới các thành viên]
  G --> H{Thành viên phản hồi?}
  H -->|Accept| I[Member state = JOINED]
  H -->|Decline| J[Member state = DECLINED]
  I --> K{Tới Start Date?}
  K -->|Chưa| L[Chờ thêm accept/decline]
  K -->|Đúng| M{Số JOINED >= 2? - tính cả Host}
  M -->|Có| N[Challenge state = ACTIVE]
  M -->|Không| O[Challenge bị hủy tự động]
```

## Flow 3 — Core Loop: Check-in → Peer Review (Reject) → Reset Step → Hearts

### Mục tiêu

Trong mỗi Step:

- mỗi người upload 01 ảnh (Rule of Proof)

- người khác có thể Reject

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

  %% Peer review
  H --> I{Squadmate xem ảnh}
  I -->|Accept ngầm| J[Không làm gì]
  I -->|Reject| K[Reject ảnh]
  K --> L[Xóa ảnh cũ + DONE -> PENDING]
  L --> E

  %% Reset evaluation
  C --> M[Đến thời điểm Reset Step]
  M --> N{100% members DONE?}
  N -->|Có| O[Step success -> giữ Hearts]
  N -->|Không| P[Step fail -> Hearts - 1]
  O --> Q[Step mới bắt đầu]
  P --> Q
  Q --> C
```

### Notes (SRS rules):

Rule of Proof: mỗi Task/Step chỉ 01 ảnh để chứng minh kết quả cuối.

- Reject: bất kỳ thành viên nào có thể Reject ảnh của người khác trong cùng Step.

- Hearts: fail step → trừ 1 Heart. Heart = 0 → Game Over.


## Flow 4 — Slap (P2P Push Notification)

### Mục tiêu

Tăng áp lực xã hội đúng lúc bằng hành động Slap đối với thành viên PENDING.

### Mermaid diagram

```mermaid
flowchart TD
  A[Challenge View - Step hiện tại] --> B[Danh sách thành viên + trạng thái]
  B --> C{Có member PENDING?}
  C -->|Không| D[Không hiển thị nút Slap]
  C -->|Có| E[Hiển thị nút Slap cạnh member PENDING]
  E --> F[User nhấn Slap]
  F --> G[Gửi push notification + âm thanh cảnh báo]
  G --> H[Thiết bị mục tiêu nhận Slap < 5s]
  H --> I[Target mở app -> vào Challenge View]
  I --> J[Thực hiện check-in để DONE]
```



## Flow 5 — Widget: Active vs Idle

### Mục tiêu

Widget là lớp “giám sát thụ động”, giúp người dùng thấy trạng thái mà không mở app.

### Mermaid diagram

```mermaid
flowchart TD
  A[Home Screen Widget] --> B{Có Challenge ACTIVE?}
  B -->|Có| C[Widget state = ACTIVE]
  B -->|Không| D[Widget state = IDLE]

  C --> E[Hiển thị: Challenge name, current streak, Hearts]
  C --> F{Có nguy cơ? - sắp reset hoặc có PENDING}
  F -->|Không| G[Màu xanh: an toàn]
  F -->|Có| H[Màu đỏ: nguy hiểm]

  D --> I[Hiển thị: Leaderboard theo streak]
  D --> J[CTA: Tạo Challenge mới]
```

### Điều hướng

- ⬅️ Trước: [A1 - MVP-Features](A1-MVP-Features)
- ⬆️ [Về đầu trang](#top)