<a id="top"></a>

# A1 — Business Model Canvas (Mô hình kinh doanh)

> **SnapOrSlap (SOS)** — *Snap to prove — Slap to move*  
> Mục tiêu: trình bày Business Model Canvas và chiến lược kinh doanh ở mức “inception”, ưu tiên rõ ràng, ngắn gọn và khả thi cho MVP.

---

## 1) Business Model Canvas (bảng tóm tắt)

| Thành tố | Nội dung tóm tắt |
| --- | --- |
| **1. Vấn đề (Problems)** | (1) Tự rèn luyện dễ bỏ cuộc vì không có hậu quả xã hội. (2) Widget ảnh dễ “vô nghĩa” và thành “không gian chết”. (3) Habit tracker hiện tại rườm rà, tốn công quản lý. |
| **2. Khách hàng/người dùng (Customers/Users)** | Thị trường mục tiêu: **Sinh viên đại học (19–22)** tại thành phố lớn. Đặc trưng: thích tương tác “cà khịa”, sợ trễ deadline nhưng hay trì hoãn; phù hợp với văn hoá nhóm và widget. |
| **3. Kênh phân phối (Channels)** | Viral: TikTok/Reels (tình huống “Slap” hài hước). Direct: mời qua group chat Zalo/Messenger/Discord (viral loop). Retention: widget hiện diện 24/7 trên màn hình chính. |
| **4. Giải pháp (Solutions)** | (1) **Shared-state engine + P2P Slap**: Squad Hearts + nhắc nhở trực tiếp. (2) **State-driven widget**: widget đổi màu xanh/đỏ theo trạng thái nhóm. (3) **Peer-review**: duyệt chéo ảnh, tự giám sát nhau. |
| **5. Lợi thế (Advantages)** | Định vị độc nhất: **áp lực thực thi cao + tương tác xã hội cao**. Moat: **micro-closed network effect** (khó kéo cả nhóm rời đi) + **độc quyền “slot” widget** trên màn hình chính. |
| **6. Chi phí (Costs)** | Build: nhân sự core + phí Apple/Google. Run: real-time DB, cloud storage/CDN, OTP SMS, push. Grow: campus ambassadors + sản xuất nội dung meme/viral. Có điểm tiết kiệm nhờ peer-review (không cần AI/ML). |
| **7. Giá trị (Value)** | (1) Giúp người dùng duy trì kỷ luật cá nhân lâu hơn. (2) Giúp việc xây dựng thói quen bớt cô đơn và bớt nhàm chán. (3) Giúp check-in và theo dõi tiến độ trở nên nhanh, rõ và đáng tin hơn. |
| **8. Chỉ số (Metrics)** | Proofs > 100; 3–5 squad hoạt động > 7 ngày; Slap > 150; widget refresh > 500; critical bugs < 3; feedback chất lượng > 10. |
| **9. Doanh thu (Revenue)** | Hybrid: **IAP** (tim hồi sinh, âm thanh slap) + **Freemium/Subscription PRO** (mở rộng quy mô nhóm, tính năng nâng cao). |

![Bảng Business Canvas cho dự án Snap Or Slap](images/business-canvas/business-canvas-table.png)

---

## 2) Vấn đề & bối cảnh (Problems)

### Top 3 pain points

1) **Thiếu trách nhiệm giải trình**: tự rèn luyện dễ thoả hiệp vì thất bại không gây hậu quả xã hội.  
2) **Tương tác thụ động nhanh chán**: widget/mạng xã hội ảnh lặp lại, thiếu mục đích, dễ thành “không gian chết”.  
3) **Công cụ quá phức tạp**: nhiều app game hoá/habit tracker khiến người dùng “quản lý công cụ” hơn là làm thật.

### Giải pháp thay thế hiện có (để đối chiếu)

- Group chat Zalo/Messenger: dễ trôi, thiếu chế tài rõ ràng.  
- Alarmy: hiệu quả nhưng cô lập và gây stress.  
- Habitica: có nhóm nhưng quá nhiều cơ chế, cần chủ động mở app.

---

## 3) Khách hàng mục tiêu (Customers/Users)

### 3.1 Phân khúc thị trường (tóm lược)

| Đặc điểm đoạn thị trường | Nhóm Học sinh THPT (15 - 18 tuổi / Gen Z) | Nhóm Sinh viên Đại học (19 - 22 tuổi / Gen Z) | Nhóm Người đi làm trẻ (23 - 29 tuổi / Late Millennials - Early Z) | Nhóm Trưởng thành/Gia đình (30+ tuổi / Millennials & Gen X) |
| --- | --- | --- | --- | --- |
| **Là ai?** | Đang học cấp 3, sống cùng gia đình. Bị quản lý thời gian khá khe. Mạng lưới bạn bè tập trung ở cùng một lớp học/trường học. | Đang học đại học, ở trọ/KTX. Có toàn quyền kiểm soát thời gian nhưng thiếu kỷ luật. Có các hội nhóm chơi thân (cliques) rất rõ ràng. | Mới ra trường, bắt đầu đi làm. Áp lực công việc cao, thời gian rảnh ít dần, các nhóm bạn bắt đầu xa cách. | Đã ổn định, có gia đình. Mối quan tâm chuyển sang con cái, tài chính, sức khỏe cá nhân. |
| **Lợi ích từ ứng dụng** | Tạo ra các “trend” vui vẻ để chơi cùng bạn bè trong lớp ngoài giờ học. | Công cụ ép nhau chạy deadline, học tiếng Anh, tập thể dục. Thỏa mãn nhu cầu “cà khịa” và kết nối liên tục với hội bạn thân. | Duy trì thói quen cá nhân (đọc sách, gym) và giữ liên lạc nhẹ nhàng với vài người bạn thân hiếm hoi. | Không có nhiều lợi ích. Việc nhận thông báo ồn ào (Slap) gây phiền toái. |
| **Khách hàng tiềm năng** | Học sinh tại các trường THPT khu vực thành thị. | Sinh viên các trường đại học lớn, đặc biệt các nhóm làm đồ án, ban điều hành CLB. | Dân văn phòng, freelancer muốn duy trì kỷ luật sau giờ làm. | Rất khó khai thác. |
| **Quy mô thị trường** | Rất lớn, tốc độ bắt trend cực nhanh nhưng dễ cả thèm chóng chán. | Rất lớn, độ gắn kết mạng lưới (Network Density) hoàn hảo cho tính viral của app. | Trung bình. Tính kết nối nhóm giảm mạnh, thường chỉ tương tác 1-1. | Nhỏ, không phù hợp văn hóa app. |
| **Đối thủ cạnh tranh** | Zalo, Facebook Messenger, TikTok. | Locket, BeReal, Discord, Alarmy. | Todoist, Notion, Apple Fitness. | Các app quản lý gia đình, sức khỏe chuyên dụng. |

### 3.2 Chọn thị trường tiền tiêu (scoring)

**Quy tắc chấm điểm:**  
Điểm cơ bản: Rất tốt (+2), Tốt (+1), Trung bình (+0), Kém (-1), Rất kém (-2).  
Điểm thành phần = (Điểm cơ bản) × (Trọng số).

| Tiêu chí đánh giá | Trọng số | Học sinh THPT (15-18) | Sinh viên Đại học (19-22) | Người đi làm trẻ (23-29) | Người trưởng thành (30+) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **1. Hấp dẫn về mặt kinh tế (*)** | 2 | +2 (Tốt) | +4 (Rất tốt) | +2 (Tốt) | -4 (Rất kém) |
| **2. Tăng trưởng người dùng (Viral)** | 1 | +2 (Rất tốt) | +2 (Rất tốt) | +0 (Trung bình) | -2 (Rất kém) |
| **3. Tuyên bố giá trị mạnh mẽ (*)** | 2 | +2 (Tốt) | +4 (Rất tốt) | +0 (Trung bình) | -2 (Kém) |
| **4. Mức độ cạnh tranh** | 1 | -1 (Cao) | +1 (Ít cạnh tranh) | -1 (Cao) | -1 (Cao) |
| **5. Giá trị chiến lược (*)** | 2 | +2 (Tốt) | +4 (Rất tốt) | +0 (Trung bình) | -2 (Kém) |
| **TỔNG ĐIỂM** | N/A | **+7** | **+15** | **+1** | **-11** |
| **MỨC HẠNG** | N/A | **2** | **1** | **3** | **4** |

> Mức hạng: 1 (hấp dẫn nhiều nhất) đến 4 (hấp dẫn ít nhất).  
> Yếu tố quyết định chính (*) là yếu tố quan trọng để tính điểm và xếp hạng.
> Tập trung giai đoạn đầu: **Sinh viên (19–22)** tại TP.HCM/Hà Nội/Đà Nẵng, sống ở trọ/KTX, quen làm việc nhóm và chịu áp lực deadline.

---

## 4) Giải pháp (Solutions) — “trái tim kỹ thuật”

### 4.1 Bản đồ hoá pain → solution

| Pain point | Giải pháp | Tác động chính |
| --- | --- | --- |
| Cô độc, dễ bỏ cuộc | **Shared-state engine (Squad Hearts) + P2P Slap** | Tạo áp lực xã hội “đúng lúc” và có hậu quả nhóm |
| Widget thụ động, vô nghĩa | **State-driven widget (xanh/đỏ theo realtime state)** | Widget trở thành bảng trạng thái hành động, không phụ thuộc việc “có ảnh mới” |
| App rườm rà, mệt quản lý | **Peer-review phi tập trung (Reject)** | Chống gian lận và giữ tính nhẹ mà không cần AI phức tạp |

### 4.2 Ba cơ chế cốt lõi (định nghĩa ngắn)

- **Shared-state engine:** tiến độ cá nhân gắn vào biến trạng thái nhóm (**Squad Hearts**).  
- **P2P Slap:** người dùng có quyền kích hoạt nhắc nhở trực tiếp (push ưu tiên cao) tới người đang PENDING gần giờ reset.  
- **Peer-review (Reject):** thành viên trong squad tự xác thực ảnh check-in; ảnh có thể bị reject và buộc làm lại.

---

## 5) Kênh phân phối (Channels)

### Phễu 3 tầng (Top → Mid → Bottom)

| Tầng | Mục tiêu | Kênh chính | Ý nghĩa |
| --- | --- | --- | --- |
| **Top (Acquisition)** | Tạo nhận diện | TikTok/Reels (meme tình huống Slap), seeding cộng đồng FB | Người dùng “hiểu SOS trong 3 giây” |
| **Mid (Activation)** | Tải app & vào nhóm | ASO từ khoá ngách; mời qua Zalo/Messenger/Discord | “Dark social” là kênh chốt mạnh nhất |
| **Bottom (Retention/Referral)** | Duy trì & lan truyền | **Widget** + **Slap** + bắt buộc nhóm ≥2 người | Sản phẩm tự tạo viral loop |

---

## 6) Lợi thế cạnh tranh (Advantages)

### 6.1 Định vị (Positioning)

Hai trục thị trường:

- **Áp lực thực thi (Pressure):** nhẹ → khắc nghiệt
- **Tương tác xã hội (Engagement):** đơn độc → cường độ cao  

**SnapOrSlap** chiếm “góc trên-phải”: **áp lực cao + tương tác cao** (khác Alarmy: áp lực cao nhưng đơn độc; khác group chat/Locket: tương tác cao nhưng áp lực thấp).

### 6.2 Defensive moats (rào cản gia nhập)

1) **Micro-closed network effect → switching cost theo nhóm:** đối thủ phải thuyết phục cả squad chuyển app, không chỉ một cá nhân.  
2) **Độc quyền slot widget trên màn hình chính:** màn hình chính là tài nguyên hữu hạn; khi SOS đã chiếm chỗ, đối thủ khó “chen vào” bằng trải nghiệm hiển thị thụ động 24/7.

---

## 7) Cấu trúc chi phí (Costs)

| Nhóm chi phí | Hạng mục chính | Ghi chú |
| --- | ---| --- |
| **Build (R&D)** | Mobile (widget + camera), backend realtime, UI/UX gamification; phí Apple/Google | Chi phí nền tảng bắt buộc |
| **Run (Ops)** | Real-time DB (Firestore/DynamoDB), storage + CDN (S3/CloudFront), OTP SMS, push notification | Tăng theo người dùng & tần suất check-in |
| **Grow (Growth)** | Campus ambassadors, seeding/meme content, đảm bảo push ưu tiên cao | Tối ưu CAC thấp nhờ viral loop |

**Điểm tiết kiệm quan trọng:** peer-review giúp tránh chi phí AI/Computer Vision để kiểm duyệt ảnh.

---

## 8) Giá trị mang lại (Value Propositions)

### High-level concept

**“A survival-style habit-building app that helps users build personal discipline through visible group accountability.”**


### Tuyên bố giá trị tổng quát

SnapOrSlap là ứng dụng giúp người trẻ xây dựng kỷ luật cá nhân và duy trì thói quen lâu hơn bằng cách biến việc rèn luyện hằng ngày thành một thử thách nhóm có trách nhiệm rõ ràng, ít ma sát thao tác và luôn hiện diện trên màn hình chính.

### 3 giá trị cốt lõi

#### 1. Giúp người dùng duy trì kỷ luật cá nhân lâu hơn
SnapOrSlap giúp người dùng bớt tự thỏa hiệp với bản thân và duy trì được thói quen trong thời gian dài hơn so với khi rèn luyện một mình.

#### 2. Giúp việc xây dựng thói quen bớt cô đơn và bớt nhàm chán
SnapOrSlap biến quá trình rèn luyện thành một trải nghiệm có tính hiện diện xã hội, giúp người dùng có thêm động lực, nhịp điệu và cảm giác đồng hành trong hành trình cải thiện bản thân.

#### 3. Giúp check-in và theo dõi tiến độ trở nên nhanh, rõ và đáng tin hơn
SnapOrSlap giảm ma sát thao tác trong quá trình duy trì thói quen, nhưng vẫn giữ được tính cam kết và độ tin cậy thông qua cơ chế minh chứng bằng ảnh, theo dõi trạng thái rõ ràng và kiểm tra chéo giữa các thành viên.

> ### Phân biệt giữa Value Proposition và Features
> 
> Value Proposition là **giá trị mà khách hàng thực sự nhận được**.  
> Features là **cơ chế hoặc thành phần của sản phẩm dùng để tạo ra các giá trị đó**.
> 
> Nói cách khác:
> 
> - **Value** trả lời: *Người dùng được lợi gì?*
> - **Feature** trả lời: *Sản phẩm làm điều đó bằng cách nào?*

### Bảng ánh xạ giữa giá trị và tính năng

| Value Proposition | Ý nghĩa đối với người dùng | Supporting Features |
|---|---|---|
| Giúp người dùng duy trì kỷ luật cá nhân lâu hơn | Người dùng bớt tự thỏa hiệp, có thêm ràng buộc đủ mạnh để duy trì thói quen | Shared Hearts, Game Over logic, Group Challenge, Step-based progression |
| Giúp việc xây dựng thói quen bớt cô đơn và bớt nhàm chán | Người dùng cảm thấy mình không cố gắng một mình, có thêm động lực và nhịp sống cho challenge | Squad-based challenge, Slap reminders, Peer visibility, Shared progress |
| Giúp check-in và theo dõi tiến độ trở nên nhanh, rõ và đáng tin hơn | Người dùng check-in nhanh, nhìn tiến độ rõ, nhưng vẫn có cơ chế giữ tính xác thực | In-app Camera, One-photo Proof, Peer Review / Reject, Home Screen Widget |

### Khung tuyên bố giá trị (Value Proposition Canvas)

Khung tuyên bố giá trị của SnapOrSlap được xây dựng dựa trên hai phần: **Hồ sơ khách hàng** và **Bản đồ giá trị**.

---

### 8.1. Hồ sơ khách hàng

#### Công việc khách hàng cần làm

##### Công việc chức năng
- Hình thành và duy trì kỷ luật cá nhân
- Giữ được một thói quen trong thời gian dài
- Không bỏ quên việc cần làm mỗi ngày
- Check-in hằng ngày nhanh, không phiền
- Theo dõi xem bản thân đã hoàn thành hay chưa

##### Công việc xã hội
- Có một môi trường mà người khác cũng đang cùng cố gắng
- Có trách nhiệm hơn vì biết hành động của mình ảnh hưởng đến người khác
- Không trở thành người kéo chậm tập thể
- Duy trì cam kết với bạn bè hoặc những người cùng mục tiêu

##### Công việc cá nhân / tình cảm
- Có thêm động lực khi rèn luyện bản thân
- Bớt cảm giác cô đơn khi xây dựng thói quen
- Bớt nhàm chán khi lặp lại hành động mỗi ngày
- Cảm thấy mình đang tiến bộ và trở thành phiên bản tốt hơn
- Cảm thấy việc cố gắng mỗi ngày có ý nghĩa rõ ràng hơn

#### Nỗi đau
- Thường mất động lực sau vài ngày hoặc vài tuần
- Dễ tự thỏa hiệp với bản thân khi không có ai chứng kiến
- Việc rèn luyện một mình dễ tạo cảm giác cô đơn
- Những hành động lặp lại hằng ngày nhanh chóng trở nên nhàm chán
- Dễ quên hoặc trì hoãn việc cần làm
- Nhiều công cụ habit tracker quá phức tạp, khiến người dùng phải “quản lý công cụ” thay vì hành động thật
- Check-in truyền thống quá nhẹ, quá hình thức, không tạo cảm giác cam kết

#### Lợi ích
- Có trách nhiệm hơn với chính bản thân
- Duy trì thói quen lâu hơn
- Có động lực hơn mỗi ngày
- Cảm thấy việc rèn luyện bớt cô đơn
- Cảm thấy thử thách có ý nghĩa và có nhịp sống
- Ít phải tốn công quản lý app, tập trung vào hành động thật
- Trở thành phiên bản tốt hơn của bản thân
- Có thêm cảm giác cam kết vì mình không cố gắng một mình

---

### 8.2. Bản đồ giá trị

#### Sản phẩm
- Group habit challenge
- Photo-based check-in
- Peer Review / Reject
- Slap reminder
- Shared Hearts
- Home Screen Widget
- Challenge history / Rematch

#### Giải pháp giảm nỗi đau
- **Shared Hearts** giúp giảm xu hướng tự thỏa hiệp vì thất bại cá nhân giờ có hậu quả rõ ràng
- **Group challenge** giúp giảm cảm giác rèn luyện một mình
- **Slap** giúp giảm tình trạng trì hoãn hoặc quên nhiệm vụ
- **Widget** giúp giảm việc quên trạng thái challenge và giảm ma sát khi theo dõi
- **One-photo proof** giúp giảm sự phức tạp trong thao tác check-in
- **Peer Review / Reject** giúp giảm tính hình thức của việc check-in

#### Giải pháp tạo lợi ích
- **Group accountability** giúp người dùng có trách nhiệm hơn với bản thân
- **Shared Hearts** tạo động lực duy trì vì mỗi bước tiến có ý nghĩa với cả nhóm
- **Widget visibility** tạo cảm giác challenge luôn hiện diện
- **One-photo proof** giúp việc duy trì thói quen trở nên nhẹ hơn và dễ lặp lại hơn
- **Peer visibility** giúp người dùng cảm thấy mình đang cố gắng cùng người khác, không đơn độc
- **Step-based challenge structure** giúp người dùng cảm nhận tiến trình rõ ràng và dễ gắn bó hơn

---

### 8.3. Kết luận của tuyên bố giá trị

Về bản chất, khách hàng không tìm kiếm một “app cho tương tác nhóm” như đích đến cuối cùng.  
Điều họ thực sự tìm kiếm là một cách để xây dựng kỷ luật cá nhân, duy trì thói quen và trở thành phiên bản tốt hơn của bản thân.

SnapOrSlap lựa chọn **cơ chế tập thể** như một phương tiện để hiện thực hóa mục tiêu đó.  
Nói cách khác, **kỷ luật cá nhân là mục tiêu**, còn **trách nhiệm tập thể là giải pháp chiến lược mà sản phẩm sử dụng**.

### Hình minh họa khung tuyên bố giá trị

![Khung tuyên bố giá trị của SnapOrSlap](../images/business-canvas/value-proposition-canvas-sos.png)

---

## 9) Chỉ số kiểm chứng (Metrics) — Alpha test quy mô nhỏ

> Quy mô test định hướng: ~5 squad (20–25 người).

| Mã | Chỉ số | Mục tiêu | Ý nghĩa |
| ---: | --- | ---: | --- |
| M0 | Tổng ảnh minh chứng | > 100 | Backend + camera chạy được dữ liệu thật |
| M1 | Số squad duy trì > 7 ngày | 3–5 | Áp lực nhóm đủ để giữ chân ≥ 1 tuần |
| M2 | Tổng lượt Slap thành công | > 150 | Tính năng “cà khịa” có tương tác thật |
| M3 | Số lượt widget refresh | > 500 | Đồng bộ widget ổn định |
| M4 | Critical bugs | < 3 | MVP đủ ổn định trên thiết bị thật |
| M5 | Feedback cải tiến sâu | > 10 | Có dữ liệu nâng cấp vòng tiếp theo |

---

## 10) Doanh thu & định giá (Revenue)

### 10.1 Mô hình doanh thu (hybrid)

| Nhóm | Cơ chế | Ví dụ | Vai trò |
| --- | --- | --- | --- |
| **IAP (micro-transactions)** | Bán vật phẩm tiêu hao | “Tim hồi sinh”, “Âm thanh Slap” | Tối ưu cho sinh viên, mua nhỏ – nhanh |
| **Freemium/PRO** | Subscription giá thấp | 39.000đ/tháng | Mở rộng quy mô squad, thống kê |

### 10.2 Định giá (đề xuất)

- **Tim hồi sinh:** ~9.000đ/tim (giá trị “chuộc lỗi”, rẻ hơn chi phí mâu thuẫn trong nhóm).  
- **Âm thanh Slap premium:** ~19.000đ/âm thanh (đánh vào văn hoá meme).  
- **SOS PRO:** 39.000đ/tháng (penetration pricing, giảm rào cản trả lần đầu).

### 10.3 Free vs Pro

| Gói | Giới hạn | Phù hợp |
| --- | --- | --- |
| Free | tối đa 2 squad cùng lúc; tối đa 5 người/squad | nhóm bạn thân nhỏ |
| Pro | tăng giới hạn squad & số thành viên (ví dụ 15) + thống kê | nhóm học/CLB/luyện thi |

---

## Điều hướng

- ⬅️ Trước: [A1 — Market Research](A1-Market-Research)
- ➡️ Sau: [A1 — MVP Features](A1-MVP-Features)
- ⬆️ [Về đầu trang](#top)
