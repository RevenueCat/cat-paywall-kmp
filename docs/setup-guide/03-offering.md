# 3. Offering

## Goal

Put the product in an offering and make it the default offering. The app never asks for an offering by identifier: it loads `offerings.current`, which is the default offering unless Targeting serves another one.

## Steps

1. In the sidebar, open **Product catalog** > **Offerings** and click **New offering**.
2. Set **Identifier** to, for example, `default`. You can't change it later. Set **Display Name** to, for example, `Cat Articles`.
3. Click **New Package**:
   - **Identifier**: **Monthly** (the SDK sees it as `$rc_monthly`). The app does not look for a specific package type, so any identifier works.
   - **Description**: for example `Monthly premium`.
   - For your Test Store app, **Select product** and pick the product from chapter 2. With real stores, pick the Google Play product and the App Store product in the same package.
4. Click **Save**.
5. Back on the **Offerings** list, open the three-dot menu on your offering's row and choose **Make Default**. Confirm with **Make default**. If the offering is already the default, the item is disabled.

## Where this lives in the code

- `core/data/src/commonMain/kotlin/com/revenuecat/catpaywalls/core/data/PaywallsRepositoryImpl.kt`: `fetchOffering()` emits `offerings.current`. `awaitPurchase(packageId)` looks the package up in `offerings.current` by identifier.
- `feature/paywalls/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/paywalls/CatCustomPaywalls.kt`: the `Paywall` composable gets no offering, so it shows the current offering.
- `feature/article/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/article/PromoBottomSheet.kt`: lists every package of the current offering.

## Check it works

1. Relaunch the app.
2. Tap an article that shows the **Premium** pill with a lock. The paywall screen opens and lists your package. Until you design one in chapter 4, RevenueCat shows its default paywall, which lists every package in the offering.
