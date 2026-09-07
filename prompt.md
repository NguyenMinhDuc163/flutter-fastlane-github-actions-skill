# Migrate Flutter Store Release CI/CD to Fastlane Match

Bạn đang nâng cấp CI/CD store release có sẵn cho một dự án Flutter. Không thiết kế lại pipeline nếu cấu trúc hiện có đã đáp ứng mục tiêu.

## Bắt buộc

Đọc đầy đủ các skill trong repository trước khi sửa:

```text
.codex/skills/flutter-mobile-store-github-actions/SKILL.md
.codex/skills/flutter-android-fastlane-google-play/SKILL.md
.codex/skills/flutter-ios-fastlane-testflight/SKILL.md
```

Không chạy `flutter build`, `fastlane ios beta`, `fastlane android deploy*`, workflow dispatch, hoặc upload store trừ khi tôi yêu cầu rõ. Không in secret hoặc nội dung `.p8`, `.p12`, provisioning profile, keystore, `key.properties`, JSON service account.

## Khảo sát và scope

Tự đọc source để xác định bundle ID, Android application ID, Team ID, Flutter/FVM version, workflow active, Fastlane lanes, version settings Runner/RunnerTests, `.env` có thực sự được release entrypoint dùng, và thay đổi local sẵn có. Không ghi đè thay đổi local không liên quan. Giữ Android nguyên trạng khi request chỉ là iOS Match migration.

## iOS Match

Chỉ triển khai Match khi signing repository, app identifier và Team ID đã được cung cấp hoặc có authority rõ ràng.

- Thêm Matchfile dùng `MATCH_GIT_URL`, Git storage, app identifier, `appstore`, team ID.
- Trong `beta`: `setup_ci` → App Store Connect API key `.p8` → `match(... readonly: true ...)` → require `MATCH_PROVISIONING_PROFILE_MAPPING` cho đúng bundle ID → `IOS_PROVISIONING_PROFILE_NAME` → build → archive validation → TestFlight upload.
- Không custom keychain, import P12/profile thủ công, `match nuke`, `readonly: false`, hay sửa signing repository.
- Bỏ personal `apple_id` nếu API-key/Match flow không cần nó. Xoá workflow references tới P12/profile Base64 thủ công nhưng không xoá secret GitHub; chỉ đề nghị xoá sau một TestFlight Match thành công.

## Version và archive

- Runner Debug/Profile/Release phải dùng `MARKETING_VERSION = "$(FLUTTER_BUILD_NAME)"` và `CURRENT_PROJECT_VERSION = "$(FLUTTER_BUILD_NUMBER)"`; không sửa RunnerTests nếu không cần.
- Dùng một archive path tuyệt đối derive từ `GITHUB_WORKSPACE` hoặc repo root, cho cả `build_app` lẫn validation.
- Trước upload, đọc archive `Runner.app/Info.plist` và bắt buộc version/build khớp `pubspec.yaml`.
- Nếu App Store Connect báo pre-release train closed hay approved-version rejection, tăng marketing version trước `+`; tăng build number không mở lại train.

## Pre-release validation

Thêm reusable Ubuntu validation trước bump:

```text
release_config -> validate_project -> bump_version -> build_testflight / build_google_play
```

Validation read-only kiểm tra presence, expected Team ID/Match URL nếu được cung cấp, P8 PEM, Base64 Basic auth (`user:token`), Git read signing repo bằng `MATCH_GIT_BASIC_AUTHORIZATION`, decrypt Match readonly, profile mapping/team/app identifier, và App Store Connect API access. Không in secret, upload, create hoặc revoke.

Trên Ubuntu, gọi Match với `output_path: $RUNNER_TEMP/match-profiles`, parse profile copy bằng `FastlaneCore::ProvisioningProfile`; không gọi `profiles_path` vì helper đó cần Xcode. Trên macOS build lane, để Match cài profile cho Xcode.

Chỉ thêm `ENV_FILE_CONTENTS` khi source chứng minh release cần nó (asset `.env` hoặc `dotenv.load` active). Template cũ, comment hoặc lockfile không phải bằng chứng.

## Workflow và validation

- Một job duy nhất tăng `version: x.y.z+n`, chỉ tăng `n`, commit `[skip ci]`, output commit SHA; cả build jobs checkout SHA đó và không depend lẫn nhau.
- Không đặt `funding.yml` trong `.github/workflows/`; Funding phải ở `.github/FUNDING.yml`.
- Không nâng Gemfile/lockfile nếu không cần. Ruby version CI phải tương thích lockfile.
- Chỉ chạy static/non-upload checks: YAML parse, `ruby -c`, `plutil -lint`, `git diff --check`, `actionlint` nếu sẵn có.

## Báo cáo

Báo identifiers suy ra từ source, files đã sửa, secrets mới/cũ, validation đã chạy, và production action chưa chạy.
