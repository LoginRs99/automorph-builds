# AutoMorph Patched Builds

![Active Apps](https://img.shields.io/badge/Active_Apps-10-20cfce?style=flat-square) ![Architecture](https://img.shields.io/badge/Arch-arm64-v8a-4A7FC8?style=flat-square) ![Signing Cert](https://img.shields.io/badge/Signing_Cert-97c5c6b996e6-10B981?style=flat-square) ![Obtainium Ready](https://img.shields.io/badge/Obtainium-Ready-6366F1?style=flat-square)

Automated Android APK builds patched locally with **AutoMorph** & **Morphe Desktop** and distributed via GitHub Releases.

> [!TIP]
> **Import into Obtainium**
> 1. Download the [Obtainium configuration](https://github.com/LoginRs99/automorph-builds/releases/download/automorph-config/obtainium-github-export.json) onto your Android device.
> 2. In Obtainium, open **Import/Export → Obtainium Import** and select the downloaded JSON file.
> 3. *(Private repo only)* Add a read-only GitHub PAT under **Settings → Source-Specific → GitHub PAT**.
>
> Obtainium asks you to confirm the imported app list; this only adds app sources and does not install APKs.
>
> Browse: [**CHANGELOG.md**](./CHANGELOG.md) · [**catalog.json**](./catalog.json)

## Release & Update Behavior

- Release tags are scoped per app as `<slug>-v<upstream-version>`; APK assets include the app slug and architecture.
- Obtainium imports filter GitHub release titles and APK assets per app, with automatic architecture filtering enabled.
- The filtered-release Update Health check is disabled per app because all apps share one repository; update checks and other health checks remain enabled.
- The exported version remains the APK's real upstream version so it can be reconciled with Android's installed version.

> **Same-version patch rebuilds:** if the patch set changes but the upstream app version does not, the release asset is replaced under the same tag and version. Obtainium may not report this as a new app version. This is intentional: fabricating a higher Android version would risk version reconciliation and update compatibility. Use a manual refresh/reinstall for a patch-only rebuild.

## Available Builds

| App | Version | Size | Android SDK | Patches | Updated (UTC) | Links |
| --- | --- | --- | --- | --- | --- | --- |
| **com.alibaba.aliexpresshd** (`com-alibaba-aliexpresshd`) | `v8.180.6` | 36.79 MB | API 21–36 | 12 | 2026-12-13 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/com-alibaba-aliexpresshd-v8.180.6/com-alibaba-aliexpresshd-8.180.6-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.alibaba.aliexpresshd%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22AliExpress%22%2C%22latestVersion%22%3A%228.180.6%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C.alibaba%5C%5C%5C%5C.aliexpresshd%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-alibaba%5C%5C%5C%5C-aliexpresshd-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22AliExpress%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **com.poncle.vampiresurvivors** (`com-poncle-vampiresurvivors`) | `v1.17.129` | 1.20 GB | API 32–36 | 1 | 2026-12-24 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/com-poncle-vampiresurvivors-v1.17.129/com-poncle-vampiresurvivors-1.17.129-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.poncle.vampiresurvivors%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Vampire%20Survivors%22%2C%22latestVersion%22%3A%221.17.129%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C.poncle%5C%5C%5C%5C.vampiresurvivors%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-poncle%5C%5C%5C%5C-vampiresurvivors-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Vampire%20Survivors%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **com.yazio.android** (`com-yazio-android`) | `v26.50.4` | 49.25 MB | API 32–36 | 3 | 2026-12-20 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/com-yazio-android-v26.50.4/com-yazio-android-26.50.4-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.yazio.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22YAZIO%22%2C%22latestVersion%22%3A%2226.50.4%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C.yazio%5C%5C%5C%5C.android%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-yazio%5C%5C%5C%5C-android-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22YAZIO%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **ginlemon.flowerfree** (`ginlemon-flowerfree`) | `v6.6 build 029` | 15.86 MB | API 32–36 | 4 | 2026-12-08 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/ginlemon-flowerfree-v6.6-build-029/ginlemon-flowerfree-6.6-build-029-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ginlemon.flowerfree%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Smart%20Launcher%22%2C%22latestVersion%22%3A%226.6%20build%20029%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5Eginlemon%5C%5C%5C%5C.flowerfree%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Eginlemon%5C%5C%5C%5C-flowerfree-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Smart%20Launcher%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **Reddit** (`reddit`) | `v2026.40.0` | 68.94 MB | API 32–36 | 83 | 2026-12-10 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/reddit-v2026.40.0/reddit-2026.40.0-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.reddit.frontpage%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Reddit%22%2C%22latestVersion%22%3A%222026.40.0%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5EReddit%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ereddit-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Reddit%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **Spotify** (`spotify`) | `v9.2.4.2644` | 114.41 MB | API 24–37 | 7 | 2026-12-10 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/spotify-v9.2.4.2644/spotify-9.2.4.2644-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.spotify.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Spotify%22%2C%22latestVersion%22%3A%229.2.4.2644%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5ESpotify%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Espotify-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Spotify%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **TikTok** (`tiktok`) | `v48.3.3` | 239.26 MB | API 23–36 | 146 | 2026-12-23 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/tiktok-v48.3.3/tiktok-48.3.3-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.zhiliaoapp.musically%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22TikTok%22%2C%22latestVersion%22%3A%2248.3.3%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5ETikTok%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Etiktok-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22TikTok%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **X** (`x`) | `v12.48.1-prod.01` *(⚠️ failed `v12.53.0-prod.01`)* | 132.91 MB | API 32–36 | 49 | 2026-12-10 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/x-v12.48.1-prod.01/x-12.48.1-prod.01-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.twitter.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22X%22%2C%22latestVersion%22%3A%2212.48.1-prod.01%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5EX%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ex-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22X%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **YouTube** (`youtube`) | `v21.35.448` | 128.70 MB | API 32–37 | 132 | 2026-12-10 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/youtube-v21.35.448/youtube-21.35.448-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22YoutubeAPP.fixedname%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22YouTube%22%2C%22latestVersion%22%3A%2221.35.448%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5EYouTube%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Eyoutube-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22YouTube%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |
| **yqtrack.app** (`yqtrack-app`) | `v3.1.6988` | 69.32 MB | API 24–36 | 1 | 2026-12-20 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/yqtrack-app-v3.1.6988/yqtrack-app-3.1.6988-arm64-v8a-morphe.apk)** · **[📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22yqtrack.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22yqtrack.app%22%2C%22latestVersion%22%3A%223.1.6988%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5Eyqtrack%5C%5C%5C%5C.app%20v%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Eyqtrack%5C%5C%5C%5C-app-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22yqtrack.app%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22updateHealthFilteredReleases%5C%22%3A%20%5C%22off%5C%22%7D%22%7D)** |

## Expandable App Cards

<details><summary><strong>com.alibaba.aliexpresshd</strong> (<code>com.alibaba.aliexpresshd</code> — v8.180.6)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.alibaba.aliexpresshd` |
| **Patched Package** | `com.alibaba.aliexpresshd` |
| **Version Code** | `80006006` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `374533863b822b6d10414a982ff8c82d301f7e6206f90e43759337db3f88f38e` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/hxreborn/morphe-patches` |

**Applied Patches:**
- Collect daily coins
- Disable analytics
- Disable update prompts
- Enable image saving
- Fix dark mode
- GmsCore support
- Hide navigation buttons
- Remove bundle deals
- Remove promotional popups
- Remove sponsored items
- Skip splash promotions
- Use daily spin

</details>

<details><summary><strong>com.poncle.vampiresurvivors</strong> (<code>com.poncle.vampiresurvivors</code> — v1.17.129)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.poncle.vampiresurvivors` |
| **Patched Package** | `com.poncle.vampiresurvivors` |
| **Version Code** | `64959696` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `02626fc9de8e56070c009fa47dee58406bbc54f6bcbc83fdee46f47921bca5ee` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/FoxxoOwO/foxxo-patches` |

**Applied Patches:**
- Unlock all DLC

</details>

<details><summary><strong>com.yazio.android</strong> (<code>com.yazio.android</code> — v26.50.4)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.yazio.android` |
| **Patched Package** | `com.yazio.android` |
| **Version Code** | `612161524` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `1518f2904c130b04e884cf9a442e2c55f0ddc327dc7a1c6911ef0ead9b3dd7f5` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/kondratjev/morphe-patches` |

**Applied Patches:**
- Disable Pairip license check
- Disable analytics
- Unlock Premium

</details>

<details><summary><strong>ginlemon.flowerfree</strong> (<code>ginlemon.flowerfree</code> — v6.6 build 029)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `ginlemon.flowerfree` |
| **Patched Package** | `ginlemon.flowerfree` |
| **Version Code** | `660290` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `d7414b64d96b9733906e625fbcdf1c312a7a6e7704642466cd91cc3c20b18bd6` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/heval99/Heval-Morphe-Patches` |

**Applied Patches:**
- Disable telemetry
- Enable Premium
- Hide promotions
- Spoof signature

</details>

<details><summary><strong>Reddit</strong> (<code>com.reddit.frontpage</code> — v2026.40.0)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.reddit.frontpage` |
| **Patched Package** | `com.reddit.frontpage` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `0250165c8b5eab963758b61a393e31995440171d8d31ddadaf16cc239bc1447d` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/MorpheApp/morphe-patches` |

**Applied Patches:**
- Always show Hide
- App icon
- AutoModerator comments
- Collapse all comments
- Colorize comment indent lines
- Comment emoji reply
- Content-type filter
- Copy text
- Custom Feeds sidebar row
- Custom font
- Customize navigation bar
- Customize post layout
- Default video quality
- Disable Play Store updates
- Disable bottom bar auto-hide
- Disable home feed auto-refresh
- Disable modern home
- Disable post detail swipe
- Disable refresh on back to exit
- Disable screenshot popup
- Disable trackers
- Double-tap to upvote
- Download all from gallery
- Download location
- Enable debugging
- Feed auto-scroll
- Feed media max height
- Finer text size
- Fix NSFW warnings and unintended reveals
- Flair filters
- Force system font
- Full width feed media
- Full-screen reply
- Hide Answers preview
- Hide Ask button
- Hide People also search for section
- Hide Related Posts section
- Hide Trending shelves
- Hide Videos for you shelf
- Hide ads
- Hide comment flairs and badges
- Hide communities shelf
- Hide community highlights
- Hide community menu badge
- Hide home tabs
- Hide interactive posts
- Hide media viewer components
- Hide navigation buttons
- Hide post buttons
- Hide sidebar components
- Hide suspension banner
- High quality avatars
- High-contrast navigation buttons
- Home feed tabs
- Immersive mode
- Keep feed position
- Keep media viewer in subreddit
- Keyword filters
- Media viewer black background
- Media viewer fade
- Open links directly
- Open links externally
- Open system share sheet
- Permanently disable NSFW content
- Post quick buttons
- Post side panel
- Private browsing mode
- Redgifs audio
- Remember collapsed comments
- Remove subreddit dialog
- Sanitize sharing links
- Search hidden profiles
- See-through status bar
- Settings in sidebar
- Share post content
- Show flairs in home feed
- Spoof signature
- Start as guest
- Swipe up for comments
- Tablet grid feed
- Theme
- Video picture-in-picture
- Video playback speed

</details>

<details><summary><strong>Spotify</strong> (<code>com.spotify.music</code> — v9.2.4.2644)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.spotify.music` |
| **Patched Package** | `com.spotify.music` |
| **Version Code** | `148916300` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `7123459a7d65ec202c607411921b8ecfa681d93983ce54b51b73dc8462b5ad0d` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/spicetify/morphe-patches` |

**Applied Patches:**
- Clean sharing links
- Hide Home and Browse ads
- Hide Premium tab
- Hide player ad cards
- Pin shortcuts on Home
- Spicetify extensions
- Theme colors

</details>

<details><summary><strong>TikTok</strong> (<code>com.zhiliaoapp.musically</code> — v48.3.3)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.zhiliaoapp.musically` |
| **Patched Package** | `com.zhiliaoapp.musically` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `73d2af9f277b73161267b876e8854bd266db9371100db0251460fcefc82964f9` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/SysAdminDoc/hushfeed` |

**Applied Patches:**
- Account cleanup
- Activity status log
- Allow Duet and Stitch
- Allow screenshots and Circle to Search
- Always show publish date
- Always upload in HD
- App lock
- Automatic video advance
- Block author button
- Block contact list access
- Block installed app scanning
- Block popups
- Block sound on sound pages
- Block suggested video notifications
- Camera and microphone indicator
- Comment publish diagnostics
- Comment send fix
- Comment sort controls
- Comment tools
- Confirm feed interactions
- Copy bio and IDs
- Copy comments without username
- Create stickers
- Custom offline videos limit
- Device privacy guard
- Diagnostic tools
- Disable login requirement
- Disable screen capture detection
- Disable telemetry
- Disable the long press quick share
- Disable the long press repost
- Double-tap controls
- Downloads
- Drop the animated image cache
- Enable creator playlists
- Enable voice comments
- Expand activity list
- Feature Gate Lab
- Feed filter
- Feed tab navigation
- Feed text sizes
- Fit the video to the screen
- Fix Google login
- Fix Spotify login
- Fix notifications on OPPO, OnePlus and realme
- Foldable split comment view
- Follow diagnostics
- Freeze TikTok's experiments
- Gallery video preview
- Ghost mode
- Group likes per comment
- Hide CAPTCHA popups
- Hide Play Store update offer
- Hide TikTok's sticker sets
- Hide already seen videos
- Hide comment popup ads
- Hide comment typing suggestions
- Hide feed LIVE button
- Hide feed follow button
- Hide feed save button
- Hide feed search button
- Hide floating promotions
- Hide inbox items
- Hide inbox stories
- Hide profile shortcuts
- Hide read receipts
- Hide search suggestions
- Hide sound page buttons
- Hide suggested accounts
- Hide the launcher shortcuts
- Hide video overlays
- Hold-and-slide 2x lock
- In-app browser privacy guard
- Keep a streak going
- Keep playing in the background
- Keep pulled sounds
- Keep recent stickers
- Keep the Favorites tab
- Keep the app language
- Keep the next videos in full screen
- Keep the screen's brightness in the camera
- Keep the screen's refresh rate
- Keep unsent messages
- LIVE controls
- Lift text length limits
- Limit background traffic
- Load all saved stickers
- Location access governor
- Long-press controls
- Mute feed videos
- Network proxy
- Not interested button
- Notification controls
- Open external links directly
- Open the comments at full height
- Paused video buttons
- Picture-in-picture
- Play SDR instead of HDR
- Play original audio
- Playback quality
- Playback speed
- Prefer H.264 playback
- Profile background
- Remember clear display
- Remove avatar rings
- Report a newer phone to effects
- Report a newer phone to game LIVE
- Repost diagnostics
- Resource and battery governor
- Resume videos after scrolling
- SIM spoof
- Sanitize sharing links
- Schedule posts
- Settings
- Share sheet tools
- Show LIVE search
- Show author region
- Show commenter handle and region
- Show engagement rate
- Show exact counts
- Show follow status
- Show the progress bar
- Show the progress bar thumbnail
- Skip content warnings
- Skip passkey sign-in
- Skip the splash ad
- Skip update checks
- Smaller text sizes
- Split activity list
- Stay on the video in full screen
- Stop on-device AI profiling
- Stop recording watch history
- Stop saving search history
- Stop search autoplay
- Stop video looping
- Story controls
- Subtitle tools
- Swipe-left controls
- Translate comments
- Translate one comment
- Turn off haptics
- Turn off screen transitions
- Turn profiles and comment pictures on tablets
- UI scale
- Use non-personalized search
- Use system font

</details>

<details><summary><strong>X</strong> (<code>com.twitter.android</code> — v12.48.1-prod.01)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.twitter.android` |
| **Patched Package** | `com.twitter.android` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `a30db83865df2d76f4f36ddcd4f794e7963f7f67704cdbe4f155c990fdb6d299` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/crimera/piko` |

**Applied Patches:**
- Disable Play Store updates
- NewX: Client-side bookmark folders
- NewX: Crash logs
- NewX: Custom font
- NewX: Custom sharing domain
- NewX: Customize drawer items
- NewX: Customize inline actions
- NewX: Customize media menu items
- NewX: Customize navigation bar
- NewX: Customize post menu items
- NewX: Customize profile tabs
- NewX: Customize timeline tabs
- NewX: Disable automatic timeline refresh
- NewX: Disable blur effects
- NewX: Disable video player scrolling
- NewX: Enable quality-of-life feature flags
- NewX: Feature switch overrides
- NewX: Filter For You by topic
- NewX: Filter posts by keyword
- NewX: Gallery profile Photos tab
- NewX: Hide AI-generated posts
- NewX: Hide Discover more
- NewX: Hide Spaces bar
- NewX: Hide Videos for you
- NewX: Hide compose button
- NewX: Hide new posts pill
- NewX: Hide post author actions
- NewX: Hide post reply bar
- NewX: Hide posts by verified account type
- NewX: Hide premium upsell
- NewX: Hide timeline tabs bar
- NewX: Hide who to follow
- NewX: Inline download button
- NewX: Open canonical URLs
- NewX: Permanent share links
- NewX: Redirect downloads to chosen folder
- NewX: Remove ads
- NewX: Remove share tracking parameters
- NewX: Restore pinned home tab
- NewX: Restore timeline position
- NewX: Set default media tab
- NewX: Set default profile post sorting
- NewX: Set default reply sorting
- NewX: Show poll results
- NewX: Show sensitive media
- NewX: Theme
- NewX: Translator
- NewX: Unlock color customization
- NewX: Unlock downloads

</details>

<details><summary><strong>YouTube</strong> (<code>YoutubeAPP.fixedname</code> — v21.35.448)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.google.android.youtube` |
| **Patched Package** | `YoutubeAPP.fixedname` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `4308581ca9db9cb06974ead24e540d2a44b3ad4b3ea7716f37a1cabf6f71f452` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/MorpheApp/morphe-patches` |

**Applied Patches:**
- Add to queue
- Ambient mode
- Android Auto parked app mode
- App refresh rate
- Ask flyout menu
- Autoplay control
- Bypass image region restrictions
- Bypass link redirects
- Captions
- Casting
- Change form factor
- Change header
- Change picture-in-picture actions
- Change start page
- Channel search
- Channel whitelist
- Check watch history domain name resolution
- Clone app
- Comment search
- Copy text
- Copy video link
- Custom branding
- Custom font
- Custom player overlay opacity
- DeArrow
- Disable DRC audio
- Disable Play Store updates
- Disable QUIC protocol
- Disable Shorts resuming on startup
- Disable auto feed refresh
- Disable continue watching prompt
- Disable double tap actions
- Disable fullscreen gestures
- Disable haptic feedback
- Disable layout updates
- Disable player popup panels
- Disable playlist autoplay
- Disable rolling number animations
- Disable scrolling speed limit
- Disable sign in to TV popup
- Disable video codecs
- Double tap to seek
- Download post images
- Downloads
- Enable Shorts scrolling in incognito
- Enable debugging
- Exit fullscreen mode
- Feed card layout
- Feed video actions
- Feed view count
- Force animations
- Force fullscreen landscape
- Force original audio
- Fullscreen playlist panel
- Fullscreen video scale
- Ghost mode
- Glass menus
- GmsCore support
- Hide Shorts components
- Hide ads
- Hide autoplay preview
- Hide end screen cards
- Hide end screen suggested video
- Hide info cards
- Hide layout components
- Hide player flyout menu components
- Hide player overlay buttons
- Hide related video overlay
- Hide related videos
- Hide status bar
- Hide timestamp
- Hide video action buttons
- Hold gesture
- Loop count
- Loop video
- Mark as watched
- Media notification controls
- Miniplayer
- Mute button
- Navigation bar
- Niconico comments
- On-the-go player
- Open Shorts in regular player
- Open channel of live avatar
- Open links externally
- Open post images in fullscreen
- Open system share sheet
- Open videos fullscreen
- Override YouTube Music buttons
- Picture-in-picture button
- Play all
- Playback buffer
- Playback in feeds
- Playback speed
- Player icon style
- Playlist button
- Playlist improvements
- Playlist search
- PoToken provider
- Reload video
- Remember live stream playback position
- Remove background playback restrictions
- Remove viewer discretion dialog
- Replay slower button
- Restore original titles
- Return YouTube Dislike
- Return YouTube Username
- Reverse playlist autoplay
- Sanitize sharing links
- Save to Watch later
- Seekbar
- Series tracking
- Settings menu filter
- Shorts action buttons
- Shorts autoplay
- Shorts icon style
- Skip silence
- Snackbar
- SponsorBlock
- Spoof app version
- Spoof device dimensions
- Spoof video streams
- Swipe controls
- Theme
- Translate live chat
- Translate posts
- Ungroup notifications
- Video delay
- Video effects
- Video quality
- Voice over translation
- Wide search bar

</details>

<details><summary><strong>yqtrack.app</strong> (<code>yqtrack.app</code> — v3.1.6988)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `yqtrack.app` |
| **Patched Package** | `yqtrack.app` |
| **Version Code** | `10488` |
| **Morphe Engine** | `2.6.3` |
| **APK SHA-256** | `75979a56996ff56d7bbea3cd0f867b4a32a680d206725f77d5ebaf14a5ca8999` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/rimixyz/morphe-patches` |

**Applied Patches:**
- Disable ads and tracking

</details>
