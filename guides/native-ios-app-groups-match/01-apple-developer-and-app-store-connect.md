# 01 - Apple Developer và App Store Connect

> Nếu đã chọn Flow A (một app target), bỏ qua phần A và App ID extension trong
> phần B. Khi đó chỉ tạo một main App ID và một App Store profile.

## A. Tạo App Group trước (chỉ Flow B)

Vào Apple Developer → **Certificates, Identifiers & Profiles** →
**Identifiers** → **App Groups** → `+`.

Ví dụ:

```text
Description: My App Shared Data
Identifier:  group.com.example.notes
```

Lưu lại. App Group có tiền tố `group.` và phải khớp chính xác với entitlement
trong source code.

**Double-check:** App Group xuất hiện trong danh sách Identifiers → App Groups.

## B. Tạo/kiểm tra App ID cho từng target

Tạo hoặc mở từng App ID:

```text
Main app:  com.example.notes
Extension: com.example.notes.keyboard
```

Với từng ID:

1. Bật capability **App Groups**.
2. Chọn cùng App Group `group.com.example.notes`.
3. Save.

Chỉ bật capability thực sự có trong entitlement/source. Nếu source dùng Push,
Sign in with Apple hoặc iCloud thì bật capability tương ứng trước khi tạo
profile.

**Double-check:** Mở cả hai App ID; mục App Groups phải hiển thị đúng group.

## C. Tạo App Store provisioning profile cho từng target

Flow A tạo một profile main app. Flow B tạo một profile cho mỗi signed target.

Vào **Profiles** → `+` → chọn **App Store**.

Tạo hai profile riêng:

| Profile | App ID |
| --- | --- |
| Main | `com.example.notes` |
| Extension | `com.example.notes.keyboard` |

Ở màn hình chọn certificate, chọn **Apple Distribution certificate hiện có
trong `apple-signing`**. Không chọn certificate mới hơn chỉ vì cùng tên.

Cách nhận biết certificate đúng:

1. Mở log build CI thành công gần nhất dùng `apple-signing`.
2. Tìm bảng `Installed Certificate`.
3. Dùng certificate Apple Developer có cùng ngày hết hạn với `End Datetime`.

Generate rồi Download từng `.mobileprovision`.

**Double-check từng profile:**

- Type: **App Store**.
- App ID đúng Bundle ID.
- Enabled Capabilities có **App Groups**.
- Certificate được chọn có ngày hết hạn đúng certificate Match.

Nếu vừa bật/sửa capability, phải **Edit → Generate** lại profile trước khi
download. Profile cũ không tự nhận entitlement mới.

## D. Tạo App Store Connect app record

Vào App Store Connect → **Apps** → `+` → **New App**.

Chỉ tạo record cho Bundle ID của **main app** (`com.example.notes`). Extension
không có app record riêng.

Điền tên, ngôn ngữ, SKU và Bundle ID, rồi Create. Chưa cần submit review;
build đầu tiên sẽ lên TestFlight internal testing.

**Double-check:** App Store Connect app hiển thị đúng main Bundle ID.
