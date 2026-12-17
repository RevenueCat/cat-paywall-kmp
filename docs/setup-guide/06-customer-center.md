# 6. Customer Center

## Goal

Let readers manage their subscription inside the app with RevenueCat's Customer Center. The app shows it on the Account screen. Customer Center is available on Pro and Enterprise plans.

## Steps

1. In the sidebar, open **Lifecycle** > **Customer Center**. If your plan does not include it, the page shows **Unlock Customer Center** instead.
2. Review the **Configuration**, **Appearance** and **Localization** tabs. The default configuration works as is: cancellation and missing purchases on both platforms, plus refund requests and plan changes on iOS, with a feedback survey on cancellation.
3. Optional: set a support email and adjust the paths and surveys. Promotional offers in Customer Center need offers created in Google Play Console and App Store Connect, so skip them while you use the Test Store.

See [Configure Customer Center](https://www.revenuecat.com/docs/tools/customer-center/customer-center-configuration) for every option.

## Where this lives in the code

- `feature/account/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/account/AccountScreen.kt`: the screen is the `CustomerCenter` composable from purchases-kmp, full screen. Its `onDismiss` navigates back.
- Unlike the other Cat Articles samples, this one has no sign-in form. Every reader uses an anonymous App User ID.

## Check it works

1. Buy a subscription first (chapter 5), so there is something to manage.
2. On Home, tap the account icon. The Customer Center opens and shows your subscription.
