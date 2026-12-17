# 7. Checkpoints

## Goal

Know why Targeting by Checkpoint is not part of this sample yet.

## Status

Checkpoints are not available in this sample yet, because purchases-kmp exposes no checkpoint API. This sample uses purchases-kmp 4.2.1.

The SwiftUI, Jetpack Compose and React Native versions of Cat Articles already use two Checkpoints, `article_opened` and `bookmark_tapped`, with the boolean custom variable `daily_limit_reached`. Targeting rules are project-wide and keyed by Checkpoint name, so if you share one RevenueCat project between the samples, rules you create for those apps never reach this one.

## Where this lives in the code

- `gradle/libs.versions.toml`: `purchases-kmp = "4.2.1"`.
- No file in this sample calls a Checkpoint.

## Check it works

Nothing to check. In this sample, the daily limit and bookmarks keep the in-app rules from chapter 5.
