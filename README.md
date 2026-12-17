# Talking Mirror releases / إصدارات المراية الناطقة

Public release channel for the Talking Mirror app (المراية الناطقة).

This repository is not the adhan app. The adhan app lives in `isma-adhan-app/isma-adhan-android-release` and `isma-adhan-app/isma-adhan-releases`, and nothing here is shared with it: different app, different package, different signing key.

## The update feed

The app reads exactly one file:

```
https://github.com/isma-adhan-app/talking-mirror-releases/releases/latest/download/latest.json
```

Its shape, with these exact key names:

```
{
  "versionCode": 11,
  "versionName": "1.11",
  "url": "https://github.com/isma-adhan-app/talking-mirror-releases/releases/download/v1.11/TalkingMirror-1.11.apk",
  "size": 18706791,
  "sha256": "<64 lowercase hex characters>",
  "notes": "ملاحظات قصيرة بالعربي"
}
```

Rules that keep the feed working:

- Each release carries `latest.json` and the APK together, and is marked **Latest**, not a pre-release, because the feed address is the `releases/latest/...` form.
- The APK asset is named `TalkingMirror-<versionName>.apk`.
- The release tag is `v<versionName>`.
- The APK is signed with the app's own key, never the adhan key.
- Before the first release exists, the feed address answers 404. The app should treat 404, an unreadable feed, a size or hash mismatch as "no update", and say so honestly rather than offering a file it could not verify.

## Addresses

- Release page: `https://github.com/isma-adhan-app/talking-mirror-releases/releases/tag/v<versionName>`
- APK: `https://github.com/isma-adhan-app/talking-mirror-releases/releases/download/v<versionName>/TalkingMirror-<versionName>.apk`
- Feed: `https://github.com/isma-adhan-app/talking-mirror-releases/releases/latest/download/latest.json`
