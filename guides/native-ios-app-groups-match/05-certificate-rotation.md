# 05 - Khi Apple Distribution certificate hết hạn

## Hiểu đúng việc “map” certificate

Không có mapping thủ công kiểu `app -> certificate` trong source code.

```text
Certificate + private key
        ↓
Provisioning profile chứa certificate đó
        ↓
Match cài certificate và profile tương ứng khi CI build
```

Vì vậy khi certificate hết hạn, mọi profile được tạo bằng certificate đó cũng
không thể dùng để ký. Cần làm hai việc theo thứ tự:

1. Thay certificate trong `apple-signing`.
2. Generate lại profile cho từng Bundle ID và lưu lại vào Match.

## A. Chỉ khi certificate đã hết hạn

Trong `apple-signing` → **Actions** → **Apple Signing Maintenance** →
**Run workflow**, chọn một Bundle ID iOS đang tồn tại. Ví dụ main app:

```text
mode:                      maintain
platform:                  ios
type:                      appstore
bundle_id:                 com.example.notes
force_profile_renewal:     false
renew_expired_certificate: true
confirm_write:             true
```

`renew_expired_certificate` chỉ tạo replacement khi certificate Match đã hết
hạn. Nó không revoke certificate trên Apple Developer Portal.

**Double-check:** Log Match phải ghi certificate mới được cài; lưu lại ngày
`End Datetime`. Đây là certificate mới mà tất cả profile sau đó phải dùng.

Nếu Apple báo hết certificate slots, dừng lại. Không revoke certificate còn
hạn để “dọn dẹp”. Chỉ xem xét revoke certificate đã hết hạn sau khi xác định
không app nào còn cần nó.

## B. Renew profile cho từng Bundle ID

Sau certificate mới, chạy **Apple Signing Maintenance** một lần cho từng
Bundle ID App Store:

```text
mode:                      maintain
platform:                  ios
type:                      appstore
bundle_id:                 <bundle-id>
force_profile_renewal:     true
renew_expired_certificate: false
confirm_write:             true
```

Ví dụ app có Keyboard Extension cần chạy hai lần:

```text
com.example.notes
com.example.notes.keyboard
```

**Double-check:** Mở profile mới trong Apple Developer. Ngày hết hạn của
profile phải khớp certificate Match mới, và capability như App Groups vẫn có.

## C. Nếu maintenance không thể generate profile

Dùng đường dự phòng có kiểm soát:

1. Apple Developer → Edit profile.
2. Chọn certificate mới có `End Datetime` đúng Match log.
3. Generate + Download profile.
4. Encode file Base64 thành temporary secret trong `apple-signing`.
5. Chạy **Import App Store Profile** với:

```text
bundle_id:        <bundle-id>
replace_existing: true
confirm_import:   true
```

6. Xóa temporary profile Base64 secret khi workflow import xanh.

## D. Build xác nhận

Chạy workflow TestFlight của app.

Các dấu hiệu đúng:

```text
All required keys, certificates and provisioning profiles are installed
```

Không được có:

```text
Provisioning profile "..." doesn't include signing certificate "Apple Distribution ..."
```

Nếu lỗi đó còn xuất hiện, profile đang dùng certificate khác. Quay lại phần C,
chọn certificate có expiry đúng Match log và import đè profile.

## Không dùng flow này khi certificate còn hạn

`renew_expired_certificate` không phải nút rotate sớm. Nếu certificate còn
hạn nhưng muốn chủ động thay, dừng và lên kế hoạch riêng: certificate mới cần
private key được lưu vào Match cùng lúc với profile mới. Không tạo `.cer` thủ
công rồi nghĩ rằng Match có thể tải private key từ Apple; Apple không cung cấp
lại private key đó.
