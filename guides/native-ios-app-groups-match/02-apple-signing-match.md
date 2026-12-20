# 02 - Đưa profile vào apple-signing/Match

`apple-signing` là nơi duy nhất ghi certificate/profile. Repository ứng dụng
chỉ chạy `match(... readonly: true)` để đọc asset đã mã hóa.

Lặp lại quy trình này cho **mỗi** profile. Flow A chỉ có main app; Flow B có
main app và mỗi extension.

## A. Chuyển profile thành secret tạm

Không commit profile vào Git. Encode Base64 rồi đặt thành temporary repository
secret trong repo `apple-signing`.

Windows PowerShell, từ thư mục chứa profile:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes(".\main.mobileprovision")) | Set-Clipboard
```

Trong `apple-signing` → **Settings** → **Secrets and variables** →
**Actions** → **New repository secret**, tạo ví dụ:

```text
MYAPP_MAIN_PROFILE_BASE64
```

Dán clipboard vào value.

Làm tương tự với extension, ví dụ:

```text
MYAPP_EXTENSION_PROFILE_BASE64
```

## B. Import profile vào Match

Trong `apple-signing` → **Actions** → **Import App Store Profile** →
**Run workflow**.

Main app:

```text
bundle_id:           com.example.notes
profile_secret_name: MYAPP_MAIN_PROFILE_BASE64
replace_existing:    false
confirm_import:      true
```

Extension:

```text
bundle_id:           com.example.notes.keyboard
profile_secret_name: MYAPP_EXTENSION_PROFILE_BASE64
replace_existing:    false
confirm_import:      true
```

`replace_existing` chỉ đặt `true` khi bạn đã Generate/Download profile mới để
thay profile cũ cùng Bundle ID. Đây là cách đúng để sửa mismatch certificate
hoặc entitlement thay đổi.

Workflow xác nhận Bundle ID, loại App Store/TestFlight rồi mã hóa profile bằng
`MATCH_PASSWORD` vào:

```text
profiles/appstore/AppStore_<bundle-id>.mobileprovision
```

## C. Dọn secret tạm

Khi workflow xanh, xóa hai secret profile Base64 trong `apple-signing`. Chúng
chỉ là kênh chuyển file một lần; Match đã lưu bản mã hóa.

**Double-check:** Workflow import có các step xanh:

```text
Decode and validate App Store profile
Encrypt and store profile in Match
```

## Khi profile và certificate không khớp

Triệu chứng trong build app:

```text
Provisioning profile "..." doesn't include signing certificate "Apple Distribution ..."
```

Không sửa Fastlane. Làm lại tại Apple Developer:

1. Edit profile.
2. Chọn certificate có ngày hết hạn trùng Match certificate.
3. Generate và Download profile mới.
4. Chạy importer với `replace_existing: true`.
