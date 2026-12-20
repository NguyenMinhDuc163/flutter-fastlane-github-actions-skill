# 04 - Double-check và sửa lỗi

## Checklist trước khi bấm Run workflow

### Apple Developer

- [ ] Main App ID tồn tại.
- [ ] Nếu Flow B: Extension App ID tồn tại.
- [ ] Nếu Flow B: main app và extension đã gắn cùng App Group.
- [ ] Mỗi signed target có profile **App Store**.
- [ ] Nếu Flow B: các profile liệt kê App Groups.
- [ ] Certificate của từng profile có ngày hết hạn trùng certificate Match.

### apple-signing

- [ ] Main profile đã import vào Match.
- [ ] Extension profile đã import vào Match.
- [ ] Temporary Base64 secrets đã xóa sau import.

### Repository ứng dụng

- [ ] Bundle IDs trong source khớp Apple Developer.
- [ ] Entitlements main/extension dùng cùng App Group.
- [ ] Đủ 7 GitHub secrets runtime.
- [ ] `MATCH_GIT_URL` chỉ là URL.
- [ ] Workflow dùng Match `readonly: true`.
- [ ] Không có `.mobileprovision`, `.p12`, `.p8` trong staged files.

## Double-check sau khi workflow chạy

Các dấu hiệu đúng trong log:

```text
Successfully decrypted certificates repo
All required keys, certificates and provisioning profiles are installed
```

Warning sau có thể xuất hiện lúc keychain tạm vừa tạo và không cần sửa nếu job
tiếp tục xanh:

```text
There are no local code signing identities found
security: SecItemCopyMatching: The specified item could not be found in the keychain
```

Kết quả cần có:

- GitHub Actions job xanh.
- IPA artifact được upload.
- App Store Connect → TestFlight xuất hiện build mới sau khi Apple xử lý.

## Bảng lỗi nhanh

| Log | Nguyên nhân | Sửa đúng |
| --- | --- | --- |
| `IOS_TEAM_ID is not set` | Secret thiếu ở repo app | Thêm `IOS_TEAM_ID` vào repo app. |
| `protocol 'MATCH_GIT_URL = https' is not supported` | Secret chứa cả tên biến | Chỉ lưu URL Git. |
| `profile doesn't include signing certificate` | Profile chọn certificate khác Match | Generate profile mới với certificate Match, rồi import đè. |
| `App Groups` không hiện trong profile | Capability/group được thêm sau khi tạo profile | Edit/Generate profile lại, rồi import đè. |
| Pod target không hỗ trợ profile | Global signing `xcargs` áp lên Pods | Xóa global xcargs, scope signing cho app targets. |
| `Path is invalid` Xcode project | Fastfile dùng path template sai | Dùng path thật được generate, ví dụ `KoViKey.xcodeproj`. |
| Thiếu profile extension | Chỉ import profile main | Tạo/import profile App Store riêng cho extension. |

## Quy trình thay profile sau này

Khi certificate hết hạn hoặc capability thay đổi:

```text
Edit profile on Apple Developer
-> choose correct existing Match certificate
-> Generate + Download
-> create temporary Base64 secret
-> Import App Store Profile with replace_existing=true
-> delete temporary secret
-> rerun TestFlight workflow
```

Khi certificate Match hết hạn, đọc thêm [05 - Gia hạn certificate hết hạn](05-certificate-rotation.md)
trước. Certificate phải được thay trong Match trước khi generate lại profile.
