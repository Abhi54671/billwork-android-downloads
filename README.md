# Billwork for Android

These downloads are for **regular Billwork** only. If your app is called **Billwork AWS Pilot**, get the separate private AWS Pilot update from Billwork support. Installing regular Billwork will not move your Pilot records.

**Never uninstall Billwork or clear its storage to fix a signature error.** Finish any open entries before updating. Keep your company backup and confirm pending entries with your office.

## Choose the correct download

Use build 45 for regular Billwork. Use build 37 only for a signing conflict with an older installation. This change is permanent. On Android 9 through 12, [Google advises against key rotation](https://source.android.com/docs/security/features/apksigning/v3). Contact Billwork support for a matching-key update if you prefer to keep the existing signing key.

1. **New installation or existing owner-signed app** — [Download Billwork 1.12.67 build 45](https://github.com/Abhi54671/billwork-android-downloads/releases/download/v1.12.67-45/Billwork-Android-1.12.67.apk). Open the downloaded APK. For an existing installation select **Update**.
2. **An older regular Billwork installation reports a signature conflict on Android 9 or later** — [Download the one-time signing update, build 37](https://github.com/Abhi54671/billwork-android-downloads/releases/download/v1.12.58-38/Billwork-regular-1.12.58-37.apk). Open it in the same phone profile. Choose **Update**, open Billwork and check your usual company and waiting entries. Once you have checked your entries, install [build 45](https://github.com/Abhi54671/billwork-android-downloads/releases/download/v1.12.67-45/Billwork-Android-1.12.67.apk). This switches supported legacy installations to Billwork’s owner signing key. Older signing keys cannot be used to roll it back.
3. **Android 7 or 8 with a signature conflict** — These versions do not support key rotation. Contact Billwork support for an update matching your original certificate. Do not use build 37.
4. **If the update is refused or Android offers to install a separate copy**, stop and keep your original app. Contact Billwork support with your app name, version and Android version. Do not share your PIN or OTP. Do not re-enter existing transactions.

Only use your usual Android profile. If prompted, allow installation from your browser or file manager temporarily and turn that permission back off afterwards. Keep Play Protect enabled.

## What's included

Owners and administrators can manage voucher actions, voucher types and individual reports in Sales team. Open a member and choose **Role and permissions**. Editing permissions requires an updated company server and rights to manage roles.

## Verify the files

Both downloads are for package `in.billwork.mobile`. The current signing certificate SHA-256 is `C3:6E:69:C4:D5:CF:B0:38:DA:79:92:97:0D:53:6A:88:D8:A2:7E:38:E2:10:66:FF:CE:D4:F7:04:C8:83:8C:EA`.

- [Build 45 SHA-256](https://github.com/Abhi54671/billwork-android-downloads/releases/download/v1.12.67-45/Billwork-Android-1.12.67.apk.sha256) · Android 7 or later
- [Build 37 SHA-256](https://github.com/Abhi54671/billwork-android-downloads/releases/download/v1.12.58-38/Billwork-regular-1.12.58-37.apk.sha256) · Android 9 or later, one-time transition for the supported legacy certificate

These are direct downloads. Opening this page does not install anything automatically.
