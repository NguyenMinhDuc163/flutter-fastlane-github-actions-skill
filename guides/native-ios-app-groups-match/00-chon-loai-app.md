# 00 - Chọn loại app trước khi setup

Chọn **một** flow. Không tạo App Group hoặc extension profile cho app bình
thường nếu source không dùng chúng.

## Flow A - App iOS bình thường, một target

Dùng khi project chỉ có một app target, ví dụ:

```text
Bundle ID: com.example.notes
```

Cần tạo:

```text
1 App ID
1 App Store provisioning profile
1 App Store Connect app record
```

Fastlane Match dùng một Bundle ID:

```ruby
app_identifier: "com.example.notes"
```

Bỏ qua hoàn toàn:

```text
App Group
Extension App ID
Extension provisioning profile
Extension profile mapping
```

Đọc tiếp [01 - Apple Developer và App Store Connect](01-apple-developer-and-app-store-connect.md),
nhưng chỉ làm phần **main app**.

## Flow B - App có App Groups và extension

Dùng khi source có Keyboard/Widget/Share Extension hoặc entitlement
`com.apple.security.application-groups`.

Ví dụ:

```text
Main app:       com.example.notes
Extension:      com.example.notes.keyboard
App Group:      group.com.example.notes
```

Cần tạo:

```text
1 App Group
1 App ID cho main app
1 App ID cho mỗi extension
1 App Store profile cho mỗi signed target
1 App Store Connect app record chỉ cho main app
```

Fastlane Match phải nhận profile cho mọi Bundle ID ký trong archive:

```ruby
app_identifier: ["com.example.notes", "com.example.notes.keyboard"]
```

## Cách biết mình thuộc flow nào

Kiểm tra source trước khi tạo asset trên Apple:

| Dấu hiệu trong source | Chọn flow |
| --- | --- |
| Chỉ có một application target, không entitlement App Groups | Flow A |
| Có `.appex`, target type `app-extension`, hoặc `UIInputViewController` | Flow B |
| Có entitlement `com.apple.security.application-groups` | Flow B |

Nếu không chắc, dừng ở đây và kiểm tra Xcode project/XcodeGen/entitlements. Tạo
thừa App Group không phá build, nhưng tạo sai profile làm flow khó bảo trì.
