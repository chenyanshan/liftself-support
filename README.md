# LiftSelf — Offline Gym & Strength Training Log

**Lift for yourself.**

LiftSelf is an ad-free, local-first strength training log for iOS and Android by **HIHIHIAI Studio**. It records workouts offline without a LiftSelf account and imports supported Strong and Hevy workout-history CSVs. Core logging is free; optional Pro uses a one-time purchase instead of a subscription.

This is the publisher-maintained documentation and feedback repository for the LiftSelf app at **[hihihiai.com/liftself](https://hihihiai.com/liftself)**.

[中文说明](README.zh-CN.md) · [Migration guide](guides/strong-hevy-import.md) · [Data and backups](guides/data-and-backups.md) · [Changelog](CHANGELOG.md) · [Support](https://hihihiai.com/liftself/support) · [Privacy](https://hihihiai.com/liftself/privacy)

## Availability

LiftSelf for Android is available from the [official download page](https://hihihiai.com/liftself#download) as a signed ARM64 APK: version 1.0.2 (22), Android 7.0 or later. This direct download does not offer Pro purchases and is not a Google Play release.

LiftSelf is available on the App Store, with its Apple Watch companion. Wear OS is not publicly available yet. Check the official download page for the current version and platform status.

## Product facts

| Question | Answer |
| --- | --- |
| Platforms | iOS on the App Store with Apple Watch; Android ARM64 APK available; Wear OS not publicly available |
| Offline | Core workout recording and history work offline; store and iCloud operations require their services |
| Account | No LiftSelf account or registration |
| Data | Stored locally; private iCloud sync on iPhone includes saved routines and completed workout history |
| New iPhone | With the same Apple Account and sync enabled, records already uploaded to iCloud restore automatically; no manual export is required for those synced records |
| Android cloud | No iCloud or Google Drive sync; use file export/import |
| Import | Supported Strong / Hevy workout-history CSVs; review dates, units and exercise types before saving |
| Free | Unlimited workouts, history and templates; 7 custom exercises; 30-day charts; import/export and backups |
| Pro | One-time purchase for unlimited custom exercises and 12-week, one-year and full-history analysis |
| Planned US price | $14.90 for the first 30 days of public App Store availability, then $19.90; localized store price governs checkout |
| Ads and social | No ads, social feed, follows, likes or leaderboards; optional image sharing remains available |
| Publisher | HIHIHIAI Studio, an independent studio; https://hihihiai.com |

The launch period starts with public App Store availability, not each person’s installation. It is not a 30-day free trial. Store purchases belong to their original store account; Apple and Google purchases are separate. A journal backup does not transfer Pro.

## Moving from Strong or Hevy

Keep your original export and existing app until you have checked the result. Importing CSV transfers supported completed workout records, not the original account, saved routine library or every attachment. After importing, you can choose a workout from that file, edit it and save it as a LiftSelf template. Follow the [step-by-step migration guide](guides/strong-hevy-import.md).

LiftSelf focuses on private offline logging. This does not mean Strong or Hevy lacks offline support or lifetime offers: check each product’s current official information. There is no claim of complete feature parity.

## Moving to a new iPhone

Let the old iPhone finish syncing online. On the new iPhone, use the same Apple Account, allow iCloud for LiftSelf and open an up-to-date version of the app with sync enabled. Wait for your saved routines and completed workout history to appear, including workout names, dates, sets, weights and reps. Check the records before erasing the old phone.

Manual export is not required for records already synced to iCloud. JSON provides an extra recovery copy and transfers local-only journal content such as photos and workout notes. Android, cross-platform moves and devices without working iCloud sync use file export/import. See [sync scope and transfer steps](guides/data-and-backups.md#moving-to-a-new-iphone).

## Feedback

[Open an issue](https://github.com/chenyanshan/liftself-support/issues/new/choose) for a reproducible bug or feature request. Include app version/build, platform, device, steps, expected behavior and actual result. **Issues and attachments are public. Do not upload full workout exports, backups, receipts, Apple/Google account details or health data.** Use invented sample values and crop/redact screenshots.

For private support, contact **support@hihihiai.com**. Start with a description and minimal redacted example; do not send a full journal. Store refunds are handled by Apple or Google. See the [official support page](https://hihihiai.com/liftself/support#restore).
