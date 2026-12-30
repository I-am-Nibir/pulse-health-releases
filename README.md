# Pulse Health

Pulse Health is an Android app for viewing personal activity and health information in a calm and simple way. It can show steps, distance and calories, and it helps the user follow daily progress and goals from the phone.

## About this repository

This repository is the public home for official Pulse Health releases. Published Android packages and the update manifest live here so the app can check for a newer version and guide the user to install it.

The application source code is not published in this repository.

## Update manifest

The file named latest.json describes the newest public release. The app reads this file when it checks for updates.

```json
{
  "version": "1.1.0",
  "versionCode": 7,
  "notes": "A short summary of what changed in this release.",
  "changes": ["First change", "Second change"],
  "android": {
    "url": "https://raw.githubusercontent.com/I-am-Nibir/pulse-health-releases/main/releases/v1.1.0/pulse-health-v1.1.0.apk",
    "sha256": "checksum of the published package",
    "versionCode": 7
  }
}
```

The fields have the following meaning.

1. version is the public version name shown to the user.
2. versionCode is the numeric Android version used to decide whether an update is newer than the installed app.
3. notes is a short summary of the changes in that release.
4. changes lists the individual changes shown in the app before updating.
5. android.url is the direct download address of the Android package for that release.
6. android.sha256 is the checksum used to verify that the downloaded package is complete and unchanged.

## Installing a release

1. Open the newest release in this repository.
2. Download the Android package attached to that release.
3. Open the downloaded package on the phone and follow the Android prompts.
4. Android may ask for permission to install apps from the browser or file manager used for the download. Allow that permission only for the source you trust, then continue.
5. Installing a newer Pulse Health package over an older one keeps the existing app data when the package is signed with the same key.

Only install packages published in this repository or offered through the update check inside Pulse Health itself.

## Privacy

Health and location data stays on the device. Pulse Health reads activity information through the permissions the user grants on the phone, and this repository contains no personal health data and no personal location data. Downloading a release from GitHub is handled under the GitHub privacy policy.

## Developer

Pulse Health is developed by Arifur Rahaman.

## Support

If an update does not install, note the Pulse Health version shown in the app, the Android version of the phone and the exact message Android displays. That information makes the problem much easier to trace and fix.
