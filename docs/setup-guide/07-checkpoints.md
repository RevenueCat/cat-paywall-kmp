# 7. Checkpoints

## Goal

Know why Targeting by Checkpoint is not part of this sample yet.

## Status

Checkpoints are not available in this sample yet, because purchases-kmp exposes no checkpoint API. Checkpoints need RevenueCat iOS SDK 5.110.0 or later and Android SDK 11.10.0 or later. The latest purchases-kmp, 4.5.0, bundles purchases-ios 5.109.0 and purchases-android 11.9.0, both below those minimums. This sample uses purchases-kmp 4.2.1.

The SwiftUI, Jetpack Compose and React Native versions of Cat Articles already use two Checkpoints, `article_opened` and `bookmark_tapped`, with the boolean custom variable `daily_limit_reached`. Targeting rules are project-wide and keyed by Checkpoint name, so if you share one RevenueCat project between the samples, rules you create for those apps never reach this one.

## Where this lives in the code

- `gradle/libs.versions.toml`: `purchases-kmp = "4.2.1"`.
- No file in this sample calls a Checkpoint.

## Check it works

Nothing to check. In this sample, the daily limit and bookmarks keep the in-app rules from chapter 5.
