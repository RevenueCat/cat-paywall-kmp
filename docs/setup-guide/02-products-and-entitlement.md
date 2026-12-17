# 2. Products and entitlement

## Goal

Create a subscription product and the `premium` entitlement it unlocks. The app checks `premium` for unlimited reading, premium-only articles and bookmarks.

## Steps

### Create the product (Test Store)

1. In the sidebar, open **Product catalog** > **Products** and click **New product**.
2. Under **Choose an App**, pick your Test Store app.
3. Fill in the form:
   - **Identifier**: for example `cat_premium_monthly`.
   - **Product type**: **Auto-renewing subscription**.
   - **Duration**: **Monthly**.
   - A price.
4. Click **Create Product**.

You can't edit a Test Store product's identifier, duration or price after you save it. To change them, create a new product and swap it into the offering.

If your project already has Test Store products (new projects come with some), you can use one of them instead.

**Using Google Play and the App Store instead of steps 1 to 4:** create the subscriptions in Google Play Console and App Store Connect first (see [Google Play product setup](https://www.revenuecat.com/docs/getting-started/entitlements/android-products) and [iOS product setup](https://www.revenuecat.com/docs/getting-started/entitlements/ios-products)). Then click **New product** once per store, pick the store's app, and either import the products or enter each identifier exactly as it appears in the store. Attach both products to `premium` in step 7.

### Create the entitlement

5. Open **Product catalog** > **Entitlements** and click **New entitlement**.
6. Set **Identifier** to `premium`, exactly. Home, Bookmarks and the article screen compare this string. Set **Display Name** to `Premium`, then click **Add**.
7. Open the `premium` entitlement. In **Associated products**, click **Attach**, select your product, and click **Attach**.

Every product a reader can buy in this app must be attached to `premium`. A purchase of an unattached product succeeds but unlocks nothing.

## Where this lives in the code

- `private const val ENTITLEMENT_PREMIUM = "premium"` in each screen that checks it:
  - `feature/home/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/home/CatArticlesHome.kt`
  - `feature/article/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/article/CatArticlesDetail.kt`
  - `feature/bookmarks/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/bookmarks/BookmarksScreen.kt`
- `feature/subscriptions/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/subscriptions/SubscriptionManagementScreen.kt`: a literal `"premium"`.
- The daily quota is `FREE_DAILY_QUOTA = 3`, defined separately in `CatArticlesHome.kt`, `CatArticlesDetail.kt` and `CatArticlesDetailViewModel.kt`.
- `feature/article/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/article/CatArticlesDetailViewModel.kt`: the "You're on a roll!" promo sheet treats any active entitlement as subscribed, not only `premium`. With `premium` as your only entitlement, this makes no difference.
- No product identifier appears in the code. The app only sees products through the offering (chapter 3).

## Check it works

1. In the dashboard, open **Product catalog** > **Entitlements** > `premium`. **Associated products** lists your product.
2. You test a purchase in the app after chapter 3.
