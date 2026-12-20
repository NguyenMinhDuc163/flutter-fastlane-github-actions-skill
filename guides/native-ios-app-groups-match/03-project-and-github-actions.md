# 03 - Cấu hình project và GitHub Actions

## A. Source code phải thống nhất identifier

Flow A chỉ kiểm tra Bundle ID main app. Flow B kiểm tra cả Bundle ID extension
và App Group.

Kiểm tra Bundle ID và App Group trong source/project generator/Xcode target:

```text
Main app:        com.example.notes
Extension:       com.example.notes.keyboard
App Group:       group.com.example.notes
```

Entitlement main app và extension phải dùng cùng App Group. Một ký tự khác
nhau cũng khiến archive fail.

## B. Fastlane Match cho một hoặc nhiều target

Flow A dùng một Bundle ID:

```ruby
app_identifier: "com.example.notes"
```

Flow B dùng mảng Bundle ID như bên dưới.

Fastfile cần yêu cầu cả hai profile:

```ruby
match(
  type: "appstore",
  platform: "ios",
  app_identifier: ["com.example.notes", "com.example.notes.keyboard"],
  readonly: true,
  api_key: api_key
)
```

Lấy `MATCH_PROVISIONING_PROFILE_MAPPING`, sau đó áp profile main chỉ cho target
main và profile extension chỉ cho target extension qua
`update_code_signing_settings`.

Khi gọi `build_app`, truyền mapping cho cả hai Bundle ID trong
`export_options.provisioningProfiles`.

Không đặt các giá trị sau trong global `xcargs`:

```text
PROVISIONING_PROFILE_SPECIFIER
CODE_SIGN_STYLE=Manual
```

Vì `xcargs` áp lên Pods và các target phụ; Pods không được ký bằng App Store
profile.

## C. Secrets ở repository ứng dụng

Mỗi repo app cần secret riêng; secret trong `apple-signing` không tự xuất hiện
ở repository app:

```text
APP_STORE_CONNECT_KEY_ID
APP_STORE_CONNECT_ISSUER_ID
APP_STORE_CONNECT_API_KEY_P8
IOS_TEAM_ID
MATCH_GIT_URL
MATCH_PASSWORD
MATCH_GIT_BASIC_AUTHORIZATION
```

`MATCH_GIT_URL` phải là URL thuần, ví dụ:

```text
https://github.com/OWNER/apple-signing.git
```

Không nhập `MATCH_GIT_URL = https://...`.

## D. GitHub Actions order

Workflow TestFlight nên làm theo thứ tự:

```text
checkout
-> validate secrets
-> write temporary AuthKey.p8
-> generate Xcode project (nếu dùng XcodeGen)
-> bundle exec pod install
-> bundle exec fastlane ios beta
-> upload IPA/log artifact
-> remove AuthKey.p8
```

Dùng `macos-26` khi không có ràng buộc Xcode khác. Pin Ruby/Fastlane/CocoaPods
trong `Gemfile`; dùng `ruby/setup-ruby` trước `pod install`.

## E. Chạy build đầu tiên

Trước tiên dùng `workflow_dispatch`, không tự trigger mọi push. Sau một build
xanh, nếu muốn auto build ở `main`, thêm:

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

Mỗi push sẽ upload một build mới, nên chỉ bật khi đó là chủ ý.
