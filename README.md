# Zalor

Ứng dụng nhắn tin cho Android và máy Mac, dùng tài khoản Zalo và đồng bộ lên Google Drive của chính bạn. Kho này chỉ chứa bộ cài.

Tải ở mục [Releases](../../releases/latest): tệp `.apk` cho điện thoại, tệp `.dmg` cho máy Mac.

## Cài trên Android

1. Trên điện thoại, mở trang Releases rồi bấm vào tệp `.apk`.
2. Mở tệp vừa tải. Nếu Android hỏi, cho phép trình duyệt cài ứng dụng từ nguồn này.
3. Mở Zalor và quét mã QR bằng ứng dụng Zalo trên một điện thoại khác.

Từ bản 0.2.4, Zalor tự tìm bản mới: Cài đặt → **Cập nhật ứng dụng**. Các bản sau không phải tải tay nữa.

Cần Android 10 trở lên, máy 64-bit, Android System WebView 91 trở lên.

## Cài trên máy Mac

1. Mở tệp `.dmg` rồi kéo Zalor vào Applications.
2. Mở Zalor. Bản này chưa có chứng chỉ của Apple nên macOS có thể chặn lần đầu. Khi đó vào Cài đặt hệ thống → Quyền riêng tư & Bảo mật → **Vẫn mở**.
3. Đã đăng nhập trên điện thoại thì bấm **Lấy đăng nhập từ máy khác**, đừng quét mã QR mới.

Từ bản 0.3.7, Zalor tự cập nhật: Cài đặt → **Cập nhật ứng dụng** → **Tải và cài**. Các bản sau không phải tải tay nữa.

Cần chip Apple (M1 trở lên) và macOS 13 trở lên.

## Dùng chung một đăng nhập trên hai máy

1. Để hai máy cùng một Wi-Fi và tắt VPN.
2. Trên máy đang đăng nhập: Cài đặt → Thiết bị → **Dùng chung đăng nhập với máy khác**.
3. Trên máy kia: bấm **Lấy đăng nhập từ máy khác**. Mã 6 số hiện ở máy này, gõ mã đó vào máy đang đăng nhập.

Đăng nhập đi thẳng giữa hai máy, không qua Google Drive. Phần này mới chỉ thử trên máy ảo.

## Nên biết

- Zalor dùng thư viện không chính thức `zca-js`. Tài khoản có thể bị Zalo hạn chế, nên hãy thử bằng tài khoản phụ trước.
- Mỗi tài khoản chỉ có một kết nối kiểu này. Hai máy dùng chung đăng nhập thì thay nhau giữ kết nối. Quét mã QR ở máy khác hoặc mở Zalo Web thì Zalor bị ngắt.
- Ngôn ngữ: Cài đặt → Giao diện → Ngôn ngữ (theo thiết bị, tiếng Việt, English).
