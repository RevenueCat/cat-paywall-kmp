# 1. Project and API keys

## Goal

Create a RevenueCat project with the apps for this sample, and put their public API keys where the Android app and the iOS app read them.

## Choose a store

| | Test Store (recommended) | Google Play and App Store |
| - | ------------------------ | ------------------------- |
| Store setup | None. Every project comes with a Test Store. | A Google Play app and an App Store app, each with products and credentials |
| Purchases | A RevenueCat dialog simulates the purchase. No real money. | Google Play license testing and StoreKit sandbox |
| Keys | One `test_` key, used for both platforms | A `goog_` key for Android and an `appl_` key for iOS |
| Builds | Debug builds only | Any build |

Never ship an app configured with a Test Store key.

## Steps

### Create the project

1. Sign in to the [RevenueCat dashboard](https://app.revenuecat.com).
2. Open the project switcher in the top left corner and click **Create new project**. Give it a name, for example `Cat Articles`.

### Option A: Test Store

3. In the sidebar, open **Apps**.
4. Copy the Test Store API key. It starts with `test_`. On a project with no store apps yet, the key sits under **Get started with a Test Store**. Once the project has store apps, it moves to the **Test configuration** section below the app list.
   - If you see a **New test store** button instead of a key, click it first. A new project normally has a Test Store already.
   - The same key is also listed on the **API keys** page.

### Option B: Google Play and App Store

3. In the sidebar, open **Apps**, click **New app** (**New app configuration** on a project with no store apps yet), then choose **Google Play Store**. Enter the **App name**, the **Google Play package name** and the service credentials JSON.
4. Click **New app** again and choose **App Store**. Enter the **App name** and the **App Bundle ID**, plus the shared secret and the In-App Purchase Key from App Store Connect. See [Connect apps and web providers](https://www.revenuecat.com/docs/projects/connect-a-store) for where to find each value.
5. In the sidebar, open **API keys**. Under **SDK API keys**, copy the `goog_` key of the Google Play app and the `appl_` key of the App Store app.
6. Change `applicationId` in `androidApp/build.gradle.kts` and both `PRODUCT_BUNDLE_IDENTIFIER` entries in `iosApp/iosApp.xcodeproj/project.pbxproj` to the IDs you entered.

### Put the keys in the project

7. **Android, Test Store:** add the key to `local.properties` in the repository root. It is gitignored.

   ```properties
   revenuecat.test.api.key=test_YOUR_TEST_STORE_KEY
   ```

   When this property is set, it wins over the constant below.
8. **Android, Google Play:** leave `revenuecat.test.api.key` out of `local.properties`, and replace the placeholder in `androidApp/src/main/kotlin/com/revenuecat/catpaywalls/CatArticlesApplication.kt`:

   ```kotlin
   private const val REVENUECAT_API_KEY = "goog_YOUR_GOOGLE_PLAY_KEY"
   ```

9. **iOS:** replace the placeholder in `iosApp/iosApp/iosAppApp.swift` with your `test_` key or your `appl_` key:

   ```swift
   ConfigurePurchasesKt.configurePurchases(apiKey: "test_YOUR_TEST_STORE_KEY")
   ```

10. Run the `androidApp` configuration, or open `iosApp/iosApp.xcworkspace` in Xcode and run the `iosApp` target. The `Pods` folder is not committed. If it is missing, sync the project in Android Studio, which runs the pod installation, or run `./gradlew :composeApp:generateDummyFramework` and then `pod install` in `iosApp`. Use debug builds with a Test Store key.

## Where this lives in the code

- `androidApp/build.gradle.kts`: reads `revenuecat.test.api.key` from `local.properties` into `BuildConfig.REVENUECAT_TEST_API_KEY`.
- `androidApp/src/main/kotlin/com/revenuecat/catpaywalls/CatArticlesApplication.kt`: uses `BuildConfig.REVENUECAT_TEST_API_KEY` when it is not blank, otherwise `REVENUECAT_API_KEY`, and calls `Purchases.configure(PurchasesConfiguration(apiKey = apiKey) { appUserId = null })` with `Purchases.logLevel = LogLevel.DEBUG`.
- `iosApp/iosApp/iosAppApp.swift` calls `configurePurchases(apiKey:)` from `composeApp/src/iosMain/kotlin/com/revenuecat/catpaywalls/ConfigurePurchases.kt`. The iOS app has no direct RevenueCat dependency: purchases-kmp bundles the SDK inside the `ComposeApp` framework.

## Check it works

1. Run the app. The Home screen shows the article grid and the banner `0 / 3 free articles read today`. The articles load from a public gist, so they appear even without a key.
2. Logcat on Android, or the Xcode console on iOS, shows the RevenueCat debug log. Check it for API key errors.

Until you finish chapter 3, the paywall screen shows an error because the project has no offering yet. That is expected.
