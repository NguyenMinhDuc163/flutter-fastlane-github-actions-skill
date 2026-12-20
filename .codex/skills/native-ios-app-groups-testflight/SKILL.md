---
name: native-ios-app-groups-testflight
description: Set up or debug TestFlight CI for native iOS apps with App Groups and extension targets using Fastlane Match. Use for Swift/Xcode/XcodeGen projects with multiple signed Bundle IDs; do not use for single-target Flutter or Capacitor apps.
---

# Native iOS App Groups TestFlight

Use this skill when the app has a main target plus signed extensions such as a
keyboard, widget, or share extension. Inspect the source/project generator to
derive every Bundle ID, entitlement, target name, Xcode project path, and App
Group before changing signing.

Keep Match readonly in the application CI. The central `apple-signing`
repository imports/maintains the encrypted profiles. Do not create/revoke
certificate assets or dispatch TestFlight uploads unless explicitly requested.

Read the complete human-operable guide before configuring a new app:

`../../../guides/native-ios-app-groups-match/README.md`

The guide supplies the required Apple Developer steps, profile import process,
project workflow shape, verification checklist, and known failure mappings.

For an existing app's signing change, read
`../../../guides/native-ios-app-groups-match/06-apple-signing-modes.md` before
choosing `verify`, `maintain`, certificate renewal, or profile import.
