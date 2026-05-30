# A3 — User Guide (Hướng dẫn sử dụng)

> Hướng dẫn này dành cho người dùng demo/tester cài APK Android và trải nghiệm SnapOrSlap MVP.

---

## 1) Nền tảng hỗ trợ

| Platform | Trạng thái |
|---|---|
| Android APK | Có EAS preview profile build APK trong `snap-or-slap-mobile/eas.json`. |
| iOS | Có script `npm run ios`, nhưng submission hiện tập trung Android APK. |
| Android target SDK | Xác nhận theo metadata của EAS build nếu giảng viên yêu cầu. |

---

## 2) Cài đặt APK

1. Download APK.
   - [Expo EAS build](https://expo.dev/accounts/bkmobilesos/projects/MyApp/builds/7e78fbca-7780-4dec-90b7-6934cae6aa95)
2. Trên Android, cho phép cài app từ nguồn ngoài nếu hệ thống hỏi.
3. Mở file APK và cài đặt.
4. Mở app **Snap Or Slap**.
5. Đảm bảo thiết bị có internet vì app gọi backend API.

---

## 3) Tạo tài khoản và đăng nhập

### Register

1. Mở app.
2. Đi qua onboarding.
3. Chọn Create Account/Register.
4. Nhập email, password và username.
5. Submit.
6. Hoàn tất profile setup và permission setup nếu app yêu cầu.

Username rule từ backend:

- 4-20 ký tự,
- chỉ gồm chữ, số, underscore,
- phải unique.

Password rule:

- tối thiểu 8 ký tự.

### Login

1. Chọn Login.
2. Nhập email và password.
3. Submit.
4. App lưu session để lần mở sau tự restore.

---

## 4) Main user flows

### 4.1 Find / Add Friend

1. Mở tab **Friends**.
2. Chọn Add Friend hoặc Find Friends.
3. Search theo username.
4. Mở user preview.
5. Send friend request.

Kết quả mong đợi: request ở trạng thái pending cho tới khi người kia accept.

### 4.2 Accept Friend Request

1. Mở tab **Friends**.
2. Mở Friend Requests.
3. Xem incoming requests.
4. Accept hoặc decline.

Kết quả mong đợi: user được accept xuất hiện trong friends list.

### 4.3 Create Challenge

1. Mở tab **Challenges**.
2. Tap **Create Challenge**.
3. Nhập challenge name, description, task instruction và cover URL nếu có.
4. Chọn schedule, duration, reset time và frequency.
5. Cấu hình total hearts, max members, privacy.
6. Invite friends nếu cần.
7. Review và submit.

Kết quả mong đợi: challenge xuất hiện ở Formation.

### 4.4 Join Challenge

1. Mở challenge invite từ Notifications hoặc Formation list.
2. Accept invite.
3. Mark ready nếu challenge yêu cầu.

Kết quả mong đợi: user trở thành accepted member; challenge có thể chuyển Active khi đủ điều kiện.

### 4.5 Photo Check-in

1. Mở active challenge.
2. Tap check-in action.
3. Grant camera permission nếu được hỏi.
4. Chụp ảnh proof.
5. Thêm caption nếu muốn.
6. Submit.

Kết quả mong đợi: proof được upload, check-in được lưu, Challenge Detail cập nhật trạng thái.

### 4.6 View Progress

1. Mở tab **Challenges**.
2. Mở active challenge.
3. Xem Hearts, cycle/progress, member status và evidence feed/gallery.

Kết quả mong đợi: member đã check-in có status done; member pending có thể được nudge nếu hợp lệ.

### 4.7 Slap / Nudge Member

1. Mở active challenge.
2. Tìm member chưa check-in trong cycle hiện tại.
3. Tap Slap/Nudge.

Kết quả mong đợi: target nhận in-app notification. App/backend chặn self-nudge, chặn nudge người đã check-in và chặn nudge lặp trong cùng cycle.

### 4.8 View History

1. Mở tab **Challenges**.
2. Chuyển sang **History**.
3. Mở challenge đã completed, failed hoặc cancelled.

Kết quả mong đợi: app hiển thị kết quả, stats và evidence preview.

---

## 5) Troubleshooting

| Vấn đề | Cách kiểm tra |
|---|---|
| Không login được | Kiểm tra email/password, backend availability và account có active không. |
| Username bị từ chối | Dùng 4-20 ký tự, chỉ chữ/số/underscore. |
| Không upload ảnh | Kiểm tra internet, backend, Cloudinary config, image type/size. Backend hỗ trợ JPG, PNG, WEBP tối đa 5 MB. |
| Camera permission lỗi | Vào Android App Settings và cấp quyền camera cho Snap Or Slap. |
| Backend unavailable | App sẽ hiện loading/error state. Kiểm tra `EXPO_PUBLIC_API_BASE_URL`. |
| Challenge chưa active | Formation cần đủ accepted members, ready state và start time. |
| Slap button disabled | Member có thể đã check-in, challenge chưa active, hoặc user đang cố slap chính mình. |
| App không cập nhật | Cài APK mới nhất hoặc kiểm tra cấu hình Expo Updates nếu dùng OTA. |

---

## 6) Privacy note

Ảnh proof dùng để chứng minh check-in trong phạm vi challenge. Người dùng không nên upload ảnh nhạy cảm hoặc riêng tư. Dữ liệu demo nên được xem là dữ liệu chia sẻ trong phạm vi dự án.

---

### Điều hướng

- Trước: [A3 — Testing Report](A3-Testing-Report)
- Sau: [A3 — Deployment](A3-Deployment)
- Home: [Home](../Home)
