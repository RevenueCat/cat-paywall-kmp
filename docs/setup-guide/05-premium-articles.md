# 5. Premium articles

## Goal

Check that premium-only articles open the paywall from chapter 4, and understand why this sample has no exit offer.

## How the app decides

The article feed marks three articles with `"premium": true`. The pure function `resolveArticleAccess` decides what a tap on Home does, in this order:

1. The `premium` entitlement is active: open the article.
2. The article is premium: open the paywall screen. The daily quota never applies to premium articles.
3. The reader has used today's 3 free articles: open the paywall screen.
4. Otherwise: open the article.

Bookmarks apply only rule 2, through `requiresPremiumPaywall`. Tapping a bookmark icon without `premium` also opens the paywall screen.

## Steps

There is nothing to configure in the dashboard for premium articles. They reuse the default offering (chapter 3) and its paywall (chapter 4).

**Exit offers are not available in this sample.** An exit offer needs a presented paywall (`presentPaywall` or `PaywallDialog`), and purchases-kmp only provides the embedded `Paywall` composable, which never shows exit offers. If you configure an **Exit offer** in the paywall's **Settings**, this app ignores it.

## Where this lives in the code

- `core/model/src/commonMain/kotlin/com/revenuecat/catpaywalls/core/model/Article.kt`: `premium` is `false` when the feed omits the key.
- `core/model/src/commonMain/kotlin/com/revenuecat/catpaywalls/core/model/ArticleAccess.kt`: `resolveArticleAccess` and `requiresPremiumPaywall`.
- `feature/home/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/home/CatArticlesHome.kt`: both `ArticleAccess.PremiumPaywall` and `ArticleAccess.DailyLimitPaywall` navigate to `CatArticlesScreen.Paywalls`.
- `feature/bookmarks/src/commonMain/kotlin/com/revenuecat/catpaywalls/feature/bookmarks/BookmarksScreen.kt`: the premium-only check for the bookmarks list.

## Check it works

Start as a free reader (see [Testing tips](README.md#testing-tips)).

1. Tap an article with the **Premium** pill and lock. The paywall screen opens.
2. Close it with its close button. You are back on Home and the article does not open.
3. Tap the premium article again and buy: in the Test Store dialog, tap **Test valid purchase**. The paywall screen closes.
4. Tap the premium article once more. It opens. Back on Home, the quota banner is gone and the **Premium** pills no longer show a lock.

The other purchase entry points use the same offering: the **Join Now** buttons on the article screen open the paywall screen, and the "You're on a roll!" sheet that appears after the third article lists the packages and buys one directly.
