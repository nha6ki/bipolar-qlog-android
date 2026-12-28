# Bipolar Q-Log for Android

[日本語](README.ja.md) · [Releases](https://github.com/nha6ki/bipolar-qlog-android/releases) · [Privacy](policy.en.md) · [Terms](terms.en.md)

Track your mood, bedtime and wake time in English or Japanese. Choose your daily questions, set optional reminders, and review trends alongside six self-report scales. For an appointment, choose which entries and charts to include in a PDF.

## Install or update

**Requirements** · Android 9 or later and an up-to-date Android System WebView.

1. Open [Releases](https://github.com/nha6ki/bipolar-qlog-android/releases), choose a published version and expand **Assets**.
2. Download the file ending in `.apk`. For v0.8.3, choose `BipolarQLog-0.8.3.apk`. The source archives contain distribution documents. Only the APK installs the app.
3. Compare the APK’s SHA-256 with the entry in `SHA256SUMS` from the same release. If they differ, do not install it.
4. Open the APK on your Android device and follow the installation prompts.

**Before updating**, save an encrypted `.qlog` backup and keep its passphrase separately. Install the new APK over the existing app. If the update fails, keep the installed app and its records in place. Restoring a backup replaces current records.

### Version 0.8.3

- Added sleep quality, exercise (yes/no) and bowel movement (yes/no) to the 263 available prompts. The existing nighttime awakening count is easier to find.
- Review, appointment reports and both PDF formats now follow the order in **My questions**.
- Reports use shorter headings, wider charts and paired columns for short answers.

| Item | Value |
| --- | --- |
| Application ID | `io.github.nha6ki.bipolarqlog` |
| Version code | `11` |
| APK SHA-256 | `b822ae3faaea8fbc542b99d788d4f21ddd5a617c91a61733ba80ad243601b8b8` |
| Signing certificate SHA-256 | `e987ec83d658e6da58c5f60e48905d11d7d20a6889166b1f09f18323dcf9657d` |

Automated checks covered the APK signature and embedded screens. Installation, reminders, PDF export and backup restoration have not been tested on a physical device. Device settings may delay or suppress reminders.

## Records and reports

Records stay on your device. The app has no Internet permission and does not sync with the [web demo](https://nha6ki.github.io/bipolar-qlog/?lang=en), which uses fictional data only. **Exported PDFs are unencrypted.** Review the contents and destination before sharing.

The bedtime-to-wake interval includes time spent awake. Scores and charts summarize your entries. The app does not diagnose, treat, predict episodes or monitor emergencies. The Japanese BDSx translation has not been validated.

## Support and credits

For technical questions, use [Bipolar Q-Log Issues](https://github.com/nha6ki/bipolar-qlog/issues). **Posts are public.** Include the Android app version and steps using fictional examples. Omit personal details, health information, screenshots, PDFs, backups and passphrases.

The MIT License covers the original code, diary questions and documentation. Separate terms apply to artwork, assessments and translations.

[License and scope](LICENSE) · [Assessment credits](ASSESSMENT_CREDITS.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

© 2026 [Haruki Niwa](https://nha6ki.github.io/)
