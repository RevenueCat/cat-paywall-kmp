# Setup guide: Cat Articles for Kotlin Multiplatform

This guide walks you through the RevenueCat dashboard and this project, one feature at a time. Follow the chapters in order. Each chapter ends with a check you can run in the app.

## What you will build

The Cat Articles demo for Android and iOS, from one Compose Multiplatform codebase:

- 3 free articles per day for readers without a subscription.
- A `premium` entitlement that unlocks unlimited reading, premium-only articles and bookmarks.
- A paywall you design in the Paywall Editor and serve from the dashboard.
- RevenueCat's Customer Center for subscription management.

This sample has no exit offers and no Checkpoints yet. Chapter 5 and chapter 7 explain why.

## Prerequisites

- A RevenueCat account. You create the project in chapter 1.
- Android Studio, and Xcode with CocoaPods for iOS. See [How to Build This Project](../../README.md).
- For chapter 6 (Customer Center): a Pro or Enterprise plan.
- No App Store Connect or Google Play Console setup if you use the Test Store, which this guide recommends. Connecting the stores is optional and covered only briefly.

## Chapters

| # | Chapter | What you set up |
| - | ------- | --------------- |
| 1 | [Project and API keys](01-project-and-api-key.md) | The apps in your project, and their public API keys in `local.properties`, `CatArticlesApplication.kt` and `iosAppApp.swift` |
| 2 | [Products and entitlement](02-products-and-entitlement.md) | A subscription product and the `premium` entitlement |
| 3 | [Offering](03-offering.md) | The default offering the app loads as `offerings.current` |
| 4 | [Paywall](04-paywall.md) | A paywall from the Paywall Editor, attached to the default offering |
| 5 | [Premium articles](05-premium-articles.md) | The paywall route for premium-only articles, and why exit offers are not available |
| 6 | [Customer Center](06-customer-center.md) | In-app subscription management |
| 7 | [Checkpoints](07-checkpoints.md) | Not available in this sample yet |

## How long it takes

About 25 minutes for chapters 1 to 6 with the Test Store. Using the App Store and Google Play instead adds their store setup, which this guide links to but does not cover.

## Identifiers this app expects

| What | Value | Where in the code |
| ---- | ----- | ----------------- |
| Android API key | Test Store key, or your Google Play key | `revenuecat.test.api.key` in `local.properties` (wins when set), otherwise `REVENUECAT_API_KEY` in `androidApp/src/main/kotlin/com/revenuecat/catpaywalls/CatArticlesApplication.kt` |
| iOS API key | Test Store key, or your App Store key | `ConfigurePurchasesKt.configurePurchases(apiKey:)` in `iosApp/iosApp/iosAppApp.swift` |
| Entitlement | `premium` | `ENTITLEMENT_PREMIUM` in `CatArticlesHome.kt`, `CatArticlesDetail.kt` and `BookmarksScreen.kt` |
| Offering | The current offering. No offering identifier is hardcoded. | `PaywallsRepositoryImpl` in `core/data/src/commonMain/kotlin/com/revenuecat/catpaywalls/core/data/PaywallsRepositoryImpl.kt` |
| Packages | Any | The promo sheet lists every package of the current offering |
| Application ID and bundle ID | `com.revenuecat.catpaywalls` | `applicationId` in `androidApp/build.gradle.kts`, `PRODUCT_BUNDLE_IDENTIFIER` in `iosApp/iosApp.xcodeproj/project.pbxproj` |

## Testing tips

- **Become a free reader again.** A Test Store purchase belongs to the RevenueCat customer that made it, while the daily read count and bookmarks live on the device. This sample has no sign-in screen. Pick the reset you need:
  - **Everything (purchases, read count, bookmarks):** on iOS, delete the app and run it again. On Android, clear the app's data with `adb shell pm clear com.revenuecat.catpaywalls`, then run it again. The SDK then creates a new anonymous App User ID with no purchases. Prefer this to a reinstall: the app allows Android Auto Backup, which can restore the old data after a reinstall.
  - **Purchases only, from the dashboard:** delete the customer from their customer profile (**Customers**, then the **Manage** card). The SDK caches customer info for a few minutes, so wait before you relaunch the app.
- **The daily count** resets the next day. Only the full reset clears it sooner.
- **Dashboard changes** such as a newly published paywall reach the app when the SDK refreshes. If you don't see a change, force-quit and relaunch the app.

## A note on dashboard labels

Labels in this guide follow the RevenueCat dashboard as of December 2026. Where the RevenueCat docs still use an older name, the chapter gives both.
