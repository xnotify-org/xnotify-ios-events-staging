# xNotify iOS Events SDK (Staging)

Event tracking for iOS apps, for the xNotify **Staging** environment. This repository holds the
Swift package for the prebuilt SDK. Current version: **1.2.10**.

Push notifications, in-app messages and inbox are a separate package (`https://github.com/xnotify-org/xnotify-ios-push-staging`).

## Requirements

- **iOS 13.0 or later**
- **Xcode 26.1.1 or later.** This version was built with Xcode 26.1.1. Newer Xcode versions can use
  it; older ones cannot read its Swift interfaces and fail to build.

## Install

1. In Xcode, open **File → Add Package Dependencies…**
2. Paste `https://github.com/xnotify-org/xnotify-ios-events-staging` and choose **Dependency Rule: Up to Next Major Version** from `1.2.10`.
3. Add the `XNotifyEventTracker` product to your **app** target.

Xcode also adds the shared **XNotifyStore** package (`https://github.com/xnotify-org/xnotify-ios-store`, 1.10.1 or a
newer compatible version) for you. Do not add it yourself. An app that also uses the Push package gets
one copy of it.

Then follow the integration guide your xNotify contact sent you to initialise the SDK.

## Updating

**File → Packages → Update to Latest Package Versions.** Versions follow semantic versioning:
updates inside the same major version need no code changes.

## Moving from the single xNotify package

If the app uses the earlier package that held every framework (`xnotify-ios-sdk-staging`), remove it
first: both contain XNotifyStore, and Xcode rejects two packages with the same framework.

1. Select the project, open **Package Dependencies** and remove `xnotify-ios-sdk-staging`.
2. Add this package as above (and the Push package if you use push notifications).
3. Clean the build folder (**Product → Clean Build Folder**) and build.
