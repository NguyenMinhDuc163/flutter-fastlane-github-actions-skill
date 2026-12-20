# Thêm app iOS mới có App Groups + Extension lên TestFlight

Dùng folder này cho app iOS native có nhiều target ký riêng, ví dụ app chính
và Keyboard Extension, Share Extension hoặc Widget Extension. Mục tiêu là để
mỗi app mới dùng chung certificate/profile storage `apple-signing`, nhưng CI
của app chỉ đọc asset qua Fastlane Match.

Làm theo thứ tự này. Không bỏ qua bước kiểm tra ở cuối mỗi phần.

| Bước | Làm ở đâu | Kết quả cần có |
| --- | --- | --- |
| 1 | Apple Developer + App Store Connect | App ID, extension ID, App Group, App Store profiles |
| 2 | `apple-signing` | Hai profile được mã hóa trong Match |
| 3 | Repository app | Fastlane + workflow TestFlight + GitHub secrets |
| 4 | GitHub Actions | IPA được ký và upload TestFlight |

Đọc lần lượt:

1. [00 - Chọn loại app](00-chon-loai-app.md)
2. [01 - Apple Developer và App Store Connect](01-apple-developer-and-app-store-connect.md)
3. [02 - Đưa profile vào apple-signing/Match](02-apple-signing-match.md)
4. [03 - Cấu hình project và GitHub Actions](03-project-and-github-actions.md)
5. [04 - Double-check và sửa lỗi](04-double-check-and-troubleshooting.md)
6. [05 - Gia hạn certificate hết hạn](05-certificate-rotation.md)
7. [06 - Chọn mode Apple Signing](06-apple-signing-modes.md)

## Khi nào cần App Groups?

App bình thường chỉ có một signed target thì **không cần App Groups** và chỉ
cần một App Store profile. Chỉ dùng phần App Groups/extension trong guide khi
source có extension hoặc entitlement chia sẻ dữ liệu. Xem [bước chọn flow](00-chon-loai-app.md)
trước khi tạo bất kỳ Apple asset nào.

## Ví dụ naming cho flow có App Groups

Ví dụ app có bundle ID chính `com.example.notes` và Keyboard Extension:

```text
Main app:       com.example.notes
Extension:      com.example.notes.keyboard
App Group:      group.com.example.notes
```

Chỉ main app có app record trong App Store Connect. Extension được đóng gói bên
trong main app, nhưng vẫn cần App ID và App Store profile riêng.

## Quy tắc an toàn

- Không chạy `match nuke`, revoke certificate, hoặc tạo certificate mới chỉ để
  thử lỗi.
- Không commit `.mobileprovision`, `.p12`, `.p8`, hay nội dung secret.
- Không dùng Development/Ad Hoc profile cho TestFlight.
- Không tự chạy build/upload trước khi các checklist profile và certificate
  đều pass.
