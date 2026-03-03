<a id="top"></a>

# A1 — MVP Features

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Mục tiêu: phân tích và ưu tiên tính năng theo ma trận **Impact–Effort**, chọn tập tính năng tối thiểu để kiểm chứng giả thuyết giá trị cốt lõi.

---

## 1) Impact–Effort Matrix (hình minh hoạ)

[![Impact–Effort Matrix](/images\mvp-features\Effort-Impact-Metrics.png)](/images\mvp-features\Effort-Impact-Metrics.png)

---

## 2) Bảng phân tích & ưu tiên tính năng MVP

| Mã | Tên tính năng (Feature) | Phân loại (Góc phần tư) | Tác động (Impact) | Nỗ lực (Effort) | Lý do phân loại & quyết định cho MVP (Rationale) |
|---|---|---|---|---|---|
| **F1** | Chụp ảnh check-in & Duyệt chéo (Peer-review) | **DO IT** *(Easy Wins)* | Cao | Thấp | **Quyết định: Bắt buộc làm.** Thay vì xây AI nhận diện (effort cực cao), cho người dùng tự chụp và bạn bè **Reject** giúp minh bạch ngay lập tức, chi phí code/server thấp. |
| **F2** | Tạo nhóm & Mời qua Deep Link (Dark Social) | **DO IT** *(Easy Wins)* | Cao | Thấp | **Quyết định: Bắt buộc làm.** Đây là luồng viral cốt lõi. Dùng Firebase Auth + Dynamic Links giúp triển khai nhanh nhưng tạo tăng trưởng theo nhóm mạnh. |
| **F3** | Widget đổi trạng thái Xanh/Đỏ real-time | **DO IT** *(Strategical Wins)* | Cao | Cao | **Quyết định: Bắt buộc làm (trái tim của MVP).** Dù khó (background sync/state), đây là tuyên bố giá trị cốt lõi. Không có widget đổi màu → sản phẩm mất khác biệt. |
| **F4** | Cơ chế gửi cảnh báo “The Slap” (P2P Push) | **DO IT** *(Strategical Wins)* | Cao | Cao | **Quyết định: Bắt buộc làm.** Push latency thấp + âm thanh ưu tiên cao cấu hình phức tạp, nhưng là “vũ khí” tạo **áp lực xã hội** — khác biệt lớn nhất so với đối thủ. |
| **F5** | Hệ thống “Sinh mệnh nhóm” (Shared Hearts) | **DO IT** *(Strategical Wins)* | Cao | Cao | **Quyết định: Bắt buộc làm.** Logic reset step + trừ tim nhóm yêu cầu state phức tạp, nhưng là cơ chế sống còn để giữ chân (retention) và tạo “shared fate”. |
| **F6** | Tuỳ chỉnh giao diện (Skins) & Đổi avatar | **AVOID** *(Weak Wins)* | Thấp | Thấp | **Quyết định: Loại khỏi MVP (để Phase sau).** Dễ làm nhưng không giúp kiểm chứng lõi “áp lực rèn luyện”; chỉ là nice-to-have. |
| **F7** | Tích hợp AI nhận diện ảnh thật/giả | **AVOID** *(No Win)* | Thấp | Cao | **Quyết định: Loại bỏ hoàn toàn.** Train model + GPU server tốn kém, kéo dài timeline. Chống gian lận đã được giải bằng **Peer-review (F1)**. |
| **F8** | Khung chat nội bộ trong app (In-app Chat) | **AVOID** *(No Win)* | Thấp | Cao | **Quyết định: Loại bỏ hoàn toàn.** Chat tốn công xây dựng nhưng impact thấp vì người dùng vẫn dùng Zalo/Messenger. |

---

## 3) Giải thích lựa chọn MVP (Explanation for MVP Release)

### 3.1 Vì sao MVP chỉ chọn F1, F2, F3, F4, F5?

MVP (Minimum Viable Product) không phải sản phẩm hoàn thiện, mà là **tập tối thiểu** để kiểm chứng **giả thuyết giá trị cốt lõi (Core Value Hypothesis)**.

**Giả thuyết của SnapOrSlap:**  
> “Sự hiển thị trực quan trên widget kết hợp với áp lực trừng phạt từ bạn thân sẽ ép sinh viên từ bỏ sự trì hoãn.”

Do đó, roadmap MVP được cấu trúc nghiêm ngặt theo Impact–Effort:

### 3.2 Tập trung vào “Strategical Wins” (F3, F4, F5)

- Dù **High Effort**, đây là các cơ chế tạo **khác biệt không thể thiếu**:
  - **Widget real-time**: giám sát thụ động, tạo cảm giác “không trốn được”
  - **The Slap (P2P Push)**: can thiệp trực tiếp đúng thời điểm
  - **Shared Hearts**: biến thất bại cá nhân thành hậu quả tập thể (shared fate)
- Nếu thiếu widget, SOS dễ trượt thành một ứng dụng nhắc nhở vô tri và không chứng minh được giá trị cốt lõi.

### 3.3 Khai thác “Easy Wins” (F1, F2)

- **Peer-review (F1)**: thay AI bằng cơ chế nhóm tự giám sát → nhanh, rẻ, đủ hiệu quả ở giai đoạn MVP.
- **Deep link (F2)**: tận dụng “dark social” (group chat) để kéo người dùng theo cụm → tăng trưởng tự nhiên và đúng hành vi của sinh viên.

### 3.4 Loại bỏ “No Win & Weak Wins” (F6–F8)

- Các tính năng râu ria (skins/avatar) không giúp kiểm chứng giả thuyết.
- Các tính năng “tự chế lại bánh xe” (chat, AI nhận diện) làm tăng effort, kéo dài thời gian phát hành.
- Mục tiêu MVP là **time-to-market** và tránh “death march” (trễ deadline vì scope lan man).

---

### Điều hướng

- ⬅️ Trước: [A1 — Business Model](A1-Business-Model)
- ➡️ Sau: [A1 — User Flows](A1-User-Flows)
- ⬆️ [Về đầu trang](#top)