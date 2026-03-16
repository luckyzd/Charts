# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Charts (ios-charts) is a Swift charting library for iOS (8.0+), tvOS (9.0+), and macOS (10.11+). It is the Swift port of MPAndroidChart. The library source lives in `Source/Charts/` (134 Swift files). Demo apps are in `ChartsDemo/` (iOS/tvOS) and `ChartsDemo-OSX/` (macOS).

### Platform limitation (critical)

This project **requires macOS + Xcode 9+** for building, testing, and running demo apps. It depends on Apple-exclusive frameworks: `CoreGraphics`, `UIKit` (iOS/tvOS), and `AppKit/Cocoa` (macOS). `swift build` will always fail on Linux with `error: no such module 'CoreGraphics'`.

### What works on Linux

- **`swift package resolve` / `swift package describe`**: SPM manifest validation works.
- **`swiftlint lint`**: Static analysis / linting works (SwiftLint 0.63.2 installed at `/usr/local/bin/swiftlint`). No `.swiftlint.yml` config exists in the repo, so default rules apply.
- **`swiftc -parse <file>`**: Syntax checking individual `.swift` files that don't import Apple frameworks works.

### What does NOT work on Linux

- **`swift build`**: Fails due to missing `CoreGraphics`/`UIKit`/`AppKit` modules.
- **`swift test`**: No test target in `Package.swift`. Tests are Xcode-only (XCTest + FBSnapshotTestCase).
- **`bundle exec rake ci[iOS]`**: Requires `xcodebuild` (macOS only). The `Gemfile.lock` is also pinned to Bundler 1.15.4 which is incompatible with Ruby 3.2+.
- **Demo apps**: Require Xcode to open `.xcodeproj` files.

### Ruby / Bundler

The `Gemfile` provides `cocoapods`, `xcpretty`, `rake`, and `github_changelog_generator`. These are only useful on macOS for CI builds (`bundle exec rake ci[$PLATFORM]`) and CocoaPods publishing. The `Gemfile.lock` was generated with Bundler 1.15.4, which is incompatible with Ruby >= 3.0 (`untaint` method removed). On macOS, use Ruby 2.x or regenerate the lockfile.

### Running lint

```sh
swiftlint lint                    # entire repo
swiftlint lint Source/Charts      # library source only
```

### Key paths

| Path | Description |
|------|-------------|
| `Source/Charts/` | Library source (134 Swift files) |
| `Tests/Charts/` | XCTest-based tests (Xcode only) |
| `ChartsDemo/` | iOS/tvOS demo app (Objective-C) |
| `ChartsDemo-OSX/` | macOS demo app + Playgrounds |
| `Package.swift` | SPM manifest (swift-tools-version:4.0) |
| `Charts.xcodeproj` | Xcode project |
| `Rakefile` | CI task definitions (xcodebuild wrappers) |
