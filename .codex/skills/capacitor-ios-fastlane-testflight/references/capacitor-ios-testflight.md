# Capacitor iOS TestFlight guide

## Setup order

1. Set the same Bundle ID in Capacitor configuration, Xcode target settings,
   Fastlane `Appfile`, and Apple Developer.
2. Register that App ID in Apple Developer and enable only required
   capabilities.
3. Create an **App Store** provisioning profile for the ID and the active
   Apple Distribution certificate. Development and Ad Hoc profiles cannot be
   uploaded to TestFlight.
4. Store the encrypted profile in the central Fastlane Match repository. Do
   not commit a plaintext `.mobileprovision`, `.p12`, or `.p8` file to the app
   repository.
5. Create the corresponding App Store Connect app record before first upload.

## Application repository secrets

Each application repository needs its own secrets; secrets in the Match/signing
repository are not inherited.

```text
APP_STORE_CONNECT_KEY_ID
APP_STORE_CONNECT_ISSUER_ID
APP_STORE_CONNECT_API_KEY_P8
IOS_TEAM_ID
MATCH_GIT_URL
MATCH_PASSWORD
MATCH_GIT_BASIC_AUTHORIZATION
```

`MATCH_GIT_URL` must be only the URL, for example:

```text
https://github.com/OWNER/apple-signing.git
```

Do not paste `MATCH_GIT_URL = ` before the URL.

## GitHub Actions sequence

Use this order in the iOS job:

```text
checkout
-> validate secrets
-> write temporary .p8 file
-> setup Node and npm ci
-> setup Ruby/Bundler from ios/Gemfile
-> build web app and cap sync ios
-> bundle exec pod install
-> bundle exec fastlane ios beta
```

Example Ruby setup:

```yaml
- uses: ruby/setup-ruby@v1
  with:
    ruby-version: "3.3"
    bundler-cache: true
    working-directory: frontend/ios
```

For a project whose Capacitor folder is `frontend`, run the mobile build from
that folder. A push trigger is explicit and opt-in because every push may
create a TestFlight build:

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

## Fastfile signing

The Fastfile working directory is usually `ios/`, while Capacitor puts Xcode
files under `ios/App/`. Use the real paths, for example:

```ruby
PROJECT = "App/App.xcodeproj"
WORKSPACE = "App/App.xcworkspace"
SCHEME = "App"
```

For an existing Match profile:

```ruby
match(
  type: "appstore",
  platform: "ios",
  app_identifier: app_identifier,
  readonly: true,
  api_key: api_key
)

update_code_signing_settings(
  path: PROJECT,
  use_automatic_signing: false,
  targets: [SCHEME],
  build_configurations: ["Release"],
  team_id: team_id,
  code_sign_identity: "Apple Distribution",
  profile_name: profile_name
)
```

Pass the profile mapping to `build_app` through `export_options`; do **not**
set `PROVISIONING_PROFILE_SPECIFIER` or `CODE_SIGN_STYLE=Manual` in global
`xcargs`. CocoaPods targets such as `Capacitor` do not support that profile.

```ruby
export_options: {
  method: "app-store",
  signingStyle: "manual",
  teamID: team_id,
  provisioningProfiles: { app_identifier => profile_name }
}
```

## Diagnosing common failures

| Log evidence | Cause | Fix |
| --- | --- | --- |
| `IOS_TEAM_ID is not set` | Secret missing in the application repository | Add `IOS_TEAM_ID`; it is not inherited from the signing repository. |
| `protocol 'MATCH_GIT_URL = https' is not supported` | URL secret includes its variable name | Save only the plain HTTPS Git URL. |
| `Could not find gem 'fastlane (...)'` while `cap sync` runs | Capacitor invoked Homebrew CocoaPods before Bundler setup | Move `ruby/setup-ruby` before sync and pin Fastlane/CocoaPods in `ios/Gemfile`. |
| `Path is invalid` for `App.xcodeproj` | Fastlane assumes a Flutter-style root Xcode project | Point to the actual Capacitor path, commonly `App/App.xcodeproj`. |
| Pod target says it does not support provisioning profiles | Global `xcargs` applied the App profile to Pods | Remove global signing `xcargs`; scope manual signing to the app target and export options. |
| `There are no local code signing identities found` before Match finishes | Temporary CI keychain is initially empty | Ignore only if Match continues, installs its certificate/profile, and the job succeeds. |

Do not update Fastlane merely because it prints an available-version notice.
