<a id="top"></a>

# A1 — MVP Features

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Mục tiêu: phân tích và ưu tiên tính năng theo ma trận **Impact–Effort**, chọn tập tính năng tối thiểu để kiểm chứng giả thuyết giá trị cốt lõi.

---

## 1) Impact–Effort Matrix (hình minh hoạ)

![Impact–Effort Matrix](images/mvp-features/Effort-Impact-Metrics.png)

---

## 2) Bảng phân tích & ưu tiên tính năng MVP

| Mã | Tên tính năng (Feature) | Phân loại (Góc phần tư) | Tác động (Impact) | Nỗ lực (Effort) | Lý do phân loại & quyết định cho MVP (Rationale) |
|---|---|---|---|---|---|
| **F1** | Chụp ảnh check-in (Photo Proof) | **DO IT** *(Easy Wins)* | Cao | Thấp | **Quyết định: Bắt buộc làm.** Thay vì xây AI nhận diện (effort cực cao), MVP yêu cầu người dùng tự chụp ảnh minh chứng để tăng tính cam kết và độ tin cậy của check-in. |
| **F2** | Tạo Challenge & Mời bạn bè | **DO IT** *(Easy Wins)* | Cao | Thấp | **Quyết định: Bắt buộc làm.** Đây là luồng xã hội cốt lõi: người dùng tạo thử thách, mời friends và đưa mục tiêu cá nhân vào bối cảnh nhóm. |
| **F3** | Challenge Hub & trạng thái tiến độ rõ ràng | **DO IT** *(Strategical Wins)* | Cao | Trung bình | **Quyết định: Bắt buộc làm.** Người dùng cần thấy Active / Formation / History, Hearts, tiến độ check-in và trạng thái thành viên trong app một cách nhanh, rõ. |
| **F4** | Cơ chế nhắc nhở “The Slap / Nudge” | **DO IT** *(Strategical Wins)* | Cao | Trung bình | **Quyết định: Bắt buộc làm.** Đây là “vũ khí” tạo **áp lực xã hội** bằng in-app notification/reminder, khác biệt so với habit tracker cá nhân. |
| **F5** | Hệ thống “Sinh mệnh nhóm” (Shared Hearts) | **DO IT** *(Strategical Wins)* | Cao | Cao | **Quyết định: Bắt buộc làm.** Logic reset step + trừ tim nhóm yêu cầu state phức tạp, nhưng là cơ chế sống còn để giữ chân (retention) và tạo “shared fate”. |
| **F6** | Tuỳ chỉnh giao diện (Skins) & Đổi avatar | **AVOID** *(Weak Wins)* | Thấp | Thấp | **Quyết định: Loại khỏi MVP (để Phase sau).** Dễ làm nhưng không giúp kiểm chứng lõi “áp lực rèn luyện”; chỉ là nice-to-have. |
| **F7** | Tích hợp AI nhận diện ảnh thật/giả | **AVOID** *(No Win)* | Thấp | Cao | **Quyết định: Loại bỏ hoàn toàn.** Train model + GPU server tốn kém, kéo dài timeline. MVP ưu tiên photo proof đơn giản và rõ hành vi hơn là kiểm duyệt ảnh phức tạp. |
| **F8** | Khung chat nội bộ trong app (In-app Chat) | **AVOID** *(No Win)* | Thấp | Cao | **Quyết định: Loại bỏ hoàn toàn.** Chat tốn công xây dựng nhưng impact thấp vì người dùng vẫn dùng Zalo/Messenger. |

---

## 3) Giải thích lựa chọn MVP (Explanation for MVP Release)

### 3.1 Vì sao MVP chỉ chọn F1, F2, F3, F4, F5?

MVP (Minimum Viable Product) không phải sản phẩm hoàn thiện, mà là **tập tối thiểu** để kiểm chứng **giả thuyết giá trị cốt lõi (Core Value Hypothesis)**.

**Giả thuyết của SnapOrSlap:**  
> “Photo proof kết hợp với áp lực nhắc nhở từ bạn thân sẽ giúp sinh viên giảm trì hoãn và duy trì thói quen tốt hơn.”

Do đó, roadmap MVP được cấu trúc nghiêm ngặt theo Impact–Effort:

### 3.2 Tập trung vào “Strategical Wins” (F3, F4, F5)

- Dù **High Effort**, đây là các cơ chế tạo **khác biệt không thể thiếu**:
  - **Challenge Hub/status visibility**: hiển thị trạng thái challenge, thành viên và Hearts rõ ràng
  - **The Slap / Nudge**: can thiệp trực tiếp đúng thời điểm bằng reminder trong app
  - **Shared Hearts**: biến thất bại cá nhân thành hậu quả tập thể (shared fate)
- Nếu thiếu trạng thái nhóm rõ ràng, SOS dễ trượt thành một ứng dụng nhắc nhở cá nhân và không chứng minh được giá trị cốt lõi.

### 3.3 Khai thác “Easy Wins” (F1, F2)

- **Photo proof (F1)**: thay AI bằng ảnh minh chứng đơn giản → nhanh, rẻ, đủ hiệu quả ở giai đoạn MVP.
- **Invite friends (F2)**: kéo người dùng theo cụm bạn bè → tăng trưởng tự nhiên và đúng hành vi của sinh viên.

### 3.4 Loại bỏ “No Win & Weak Wins” (F6–F8)

- Các tính năng râu ria (skins/avatar) không giúp kiểm chứng giả thuyết.
- Các tính năng “tự chế lại bánh xe” (chat, AI nhận diện) làm tăng effort, kéo dài thời gian phát hành.
- Mục tiêu MVP là **time-to-market** và tránh “death march” (trễ deadline vì scope lan man).

---

### Điều hướng

- ⬅️ Trước: [A1 — Business Model](A1-Business-Model)
- ➡️ Sau: [A1 — User Flows](A1-User-Flows)
- ⬆️ [Về đầu trang](#top)
