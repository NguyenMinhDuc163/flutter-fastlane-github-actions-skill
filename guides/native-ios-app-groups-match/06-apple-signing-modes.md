# 06 - Chọn mode Apple Signing Maintenance

Khi app đã có Bundle ID, dùng bảng này để quyết định trước khi chạy bất kỳ
workflow nào trong `apple-signing`.

| Mục tiêu | Chọn gì |
| --- | --- |
| Kiểm tra asset đang có | `verify` |
| Match thiếu profile | `maintain`, không force |
| Capability/profile thay đổi | `maintain` + force profile |
| Certificate Match hết hạn | renew certificate, rồi renew profiles |
| Có file profile tải từ Apple | Import App Store Profile |

## Verify

An toàn nhất; không tạo, không renew và không push asset:

```text
mode=verify
platform=ios
type=appstore
force_profile_renewal=false
renew_expired_certificate=false
confirm_write=false
```

## Maintain profile

Cho phép Match ghi profile mới vào signing storage:

```text
mode=maintain
platform=ios
type=appstore
force_profile_renewal=false
renew_expired_certificate=false
confirm_write=true
```

Đặt `force_profile_renewal=true` chỉ khi profile phải được regenerate, ví dụ
vừa thay App Groups hoặc capability.

## Certificate hết hạn

Pha 1, chạy một lần để thay certificate đã hết hạn:

```text
mode=maintain
platform=ios
type=appstore
force_profile_renewal=false
renew_expired_certificate=true
confirm_write=true
```

Pha 2, chạy cho **mỗi Bundle ID** để profile mới chọn certificate vừa tạo:

```text
mode=maintain
platform=ios
type=appstore
force_profile_renewal=true
renew_expired_certificate=false
confirm_write=true
```

App có extension cần phase 2 cho main app và từng extension.

## Import file profile

Khi tạo profile thủ công trên Apple Developer, Base64 profile chỉ là secret
tạm. Import lần đầu dùng `replace_existing=false`; profile thay thế dùng
`replace_existing=true`. Xóa secret Base64 sau workflow xanh.

Đọc hướng dẫn đầy đủ trong project `apple-signing`:

`docs/USING_APPLE_SIGNING.md`
