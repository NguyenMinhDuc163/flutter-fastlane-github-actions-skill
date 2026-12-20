---
name: capacitor-ios-fastlane-testflight
description: Configure, review, or debug Capacitor iOS builds uploaded to TestFlight with Fastlane Match and GitHub Actions. Use for web apps with a Capacitor ios/ directory; do not use for Flutter Runner projects.
---

# Capacitor iOS Fastlane TestFlight

## Scope

Use this skill for a Capacitor iOS project. First inspect `capacitor.config.*`,
`package.json`, `ios/`, the Xcode project, Fastlane files, and existing GitHub
workflows. Derive the real Bundle ID and Xcode paths from source; do not assume
Flutter's `Runner.xcodeproj` layout.

Do not dispatch a workflow, upload to TestFlight, create/revoke Apple assets,
or change GitHub secrets unless the user explicitly asks.

## Required shape

- Use the newest requested macOS runner; use `macos-26` when no different
  runner is required by the project.
- Build the web bundle, then run Capacitor sync before archive.
- Configure Ruby/Bundler **before** `cap sync ios`, because Capacitor invokes
  `pod install` during sync.
- Pin Fastlane and CocoaPods in `ios/Gemfile`; use `ruby/setup-ruby@v1` with
  the Gemfile directory as `working-directory`.
- Use Fastlane Match in `readonly: true` from application CI. Signing asset
  creation/import belongs in the central signing repository.
- Scope manual signing to the application target only. Do not pass a global
  provisioning-profile `xcargs` value: it also affects CocoaPods targets.

Read [the detailed guide](references/capacitor-ios-testflight.md) for workflow
shape, Fastfile conventions, secrets, and error-to-fix mapping.

## Validation

Before a live build, validate paths, YAML, Ruby syntax, and the configured
Bundle ID without exposing secrets. Treat successful Match installation as a
separate checkpoint from a successful archive and TestFlight upload.
