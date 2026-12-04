# AutoMorph Patched Builds

![Active Apps](https://img.shields.io/badge/Active_Apps-7-20cfce?style=flat-square) ![Architecture](https://img.shields.io/badge/Arch-arm64-v8a-4A7FC8?style=flat-square) ![Signing Cert](https://img.shields.io/badge/Signing_Cert-97c5c6b996e6-10B981?style=flat-square) ![Obtainium Ready](https://img.shields.io/badge/Obtainium-Ready-6366F1?style=flat-square)

Automated Android APK builds patched locally with **AutoMorph** & **Morphe Desktop** and distributed via GitHub Releases.

> [!TIP]
> **Quick-Install with Obtainium (1-Click Import)**
> 1. Copy or import the config URL: `https://github.com/LoginRs99/automorph-builds/releases/download/automorph-config/obtainium-github-export.json`
> 2. In Obtainium, open **Import/Export → Obtainium Import** (`Verify Latest Tag: OFF` is pre-configured for all apps).
> 3. *(Private repo only)* Add a read-only GitHub PAT under **Settings → Source-Specific → GitHub PAT**.
>
> Browse: [**CHANGELOG.md**](./CHANGELOG.md) · [**catalog.json**](./catalog.json)

## Release & Update Behavior

- Release tags are scoped per app as `<slug>-v<upstream-version>`; APK assets include the app slug and architecture.
- Obtainium imports filter both the release tag and APK asset by app slug, with automatic architecture filtering enabled.
- The exported version remains the APK's real upstream version so it can be reconciled with Android's installed version.

> **Same-version patch rebuilds:** if the patch set changes but the upstream app version does not, the release asset is replaced under the same tag and version. Obtainium may not report this as a new app version. This is intentional: fabricating a higher Android version would risk version reconciliation and update compatibility. Use a manual refresh/reinstall for a patch-only rebuild.

## Available Builds

| App | Version | Size | Android SDK | Patches | Updated (UTC) | Download |
| --- | --- | --- | --- | --- | --- | --- |
| **com.poncle.vampiresurvivors** (`com-poncle-vampiresurvivors`) | `v1.16.111` | 1.16 GB | API 24–35 | 1 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/com-poncle-vampiresurvivors-v1.16.111/com-poncle-vampiresurvivors-1.16.111-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.poncle.vampiresurvivors%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22com.poncle.vampiresurvivors%22%2C%22latestVersion%22%3A%221.16.111%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-poncle%5C%5C%5C%5C-vampiresurvivors-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22com.poncle.vampiresurvivors%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-poncle%5C%5C%5C%5C-vampiresurvivors-v%5C%22%7D%22%7D)** |
| **com.yazio.android** (`com-yazio-android`) | `v26.47.2` | 41.71 MB | API 32–36 | 3 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/com-yazio-android-v26.47.2/com-yazio-android-26.47.2-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.yazio.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22com.yazio.android%22%2C%22latestVersion%22%3A%2226.47.2%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-yazio%5C%5C%5C%5C-android-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22com.yazio.android%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-yazio%5C%5C%5C%5C-android-v%5C%22%7D%22%7D)** |
| **Reddit** (`reddit`) | `v2026.48.1` | 69.17 MB | API 32–36 | 83 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/reddit-v2026.48.1/reddit-2026.48.1-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.reddit.frontpage%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Reddit%22%2C%22latestVersion%22%3A%222026.48.1%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ereddit-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Reddit%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ereddit-v%5C%22%7D%22%7D)** |
| **Spotify** (`spotify`) | `v9.2.4.2644` | 114.27 MB | API 24–37 | 7 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/spotify-v9.2.4.2644/spotify-9.2.4.2644-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.spotify.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Spotify%22%2C%22latestVersion%22%3A%229.2.4.2644%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Espotify-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Spotify%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Espotify-v%5C%22%7D%22%7D)** |
| **TikTok** (`tiktok`) | `v48.0.4` | 237.43 MB | API 23–36 | 139 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/tiktok-v48.0.4/tiktok-48.0.4-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.zhiliaoapp.musically%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22TikTok%22%2C%22latestVersion%22%3A%2248.0.4%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Etiktok-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22TikTok%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Etiktok-v%5C%22%7D%22%7D)** |
| **X** (`x`) | `v12.19.1-release.0` | 213.79 MB | API 28–35 | 69 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/x-v12.19.1-release.0/x-12.19.1-release.0-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.twitter.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22X%22%2C%22latestVersion%22%3A%2212.19.1-release.0%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ex-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22X%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ex-v%5C%22%7D%22%7D)** |
| **YouTube** (`youtube`) | `v21.47.483` | 136.76 MB | API 32–37 | 133 | 2026-12-04 | **[⬇ APK](https://github.com/LoginRs99/automorph-builds/releases/download/youtube-v21.47.483/youtube-21.47.483-arm64-v8a-morphe.apk)** · **[📲 Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22YoutubeAPP.fixedname%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22YouTube%22%2C%22latestVersion%22%3A%2221.47.483%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Eyoutube-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22YouTube%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Eyoutube-v%5C%22%7D%22%7D)** |

## Expandable App Cards

<details><summary><strong>com.poncle.vampiresurvivors</strong> (<code>com.poncle.vampiresurvivors</code> — v1.16.111)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.poncle.vampiresurvivors` |
| **Patched Package** | `com.poncle.vampiresurvivors` |
| **Version Code** | `64959276` |
| **Morphe Engine** | `2.3.0` |
| **APK SHA-256** | `0c30a35aa628921995aecc3e4c7e84426855f44d308648e4330591fd4ef6e2d7` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/FoxxoOwO/foxxo-patches` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.poncle.vampiresurvivors%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22com.poncle.vampiresurvivors%22%2C%22latestVersion%22%3A%221.16.111%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-poncle%5C%5C%5C%5C-vampiresurvivors-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22com.poncle.vampiresurvivors%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-poncle%5C%5C%5C%5C-vampiresurvivors-v%5C%22%7D%22%7D) |

**Applied Patches:**
- Unlock all DLC

</details>

<details><summary><strong>com.yazio.android</strong> (<code>com.yazio.android</code> — v26.47.2)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.yazio.android` |
| **Patched Package** | `com.yazio.android` |
| **Version Code** | `611201527` |
| **Morphe Engine** | `2.3.0` |
| **APK SHA-256** | `f906ceac80d2cbc20210bd53fea494082d422e9300cc97a531c407b08af8ded2` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/kondratjev/morphe-patches` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.yazio.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22com.yazio.android%22%2C%22latestVersion%22%3A%2226.47.2%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-yazio%5C%5C%5C%5C-android-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22com.yazio.android%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ecom%5C%5C%5C%5C-yazio%5C%5C%5C%5C-android-v%5C%22%7D%22%7D) |

**Applied Patches:**
- Disable Pairip license check
- Disable analytics
- Unlock Premium

</details>

<details><summary><strong>Reddit</strong> (<code>com.reddit.frontpage</code> — v2026.48.1)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.reddit.frontpage` |
| **Patched Package** | `com.reddit.frontpage` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.2` |
| **APK SHA-256** | `1abeff3926cef8498c6a324461ef9dd628e11310ae8441ba4c9973b6e98ac0d2` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/MorpheApp/morphe-patches` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.reddit.frontpage%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Reddit%22%2C%22latestVersion%22%3A%222026.48.1%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ereddit-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Reddit%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ereddit-v%5C%22%7D%22%7D) |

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
| **Morphe Engine** | `2.3.0` |
| **APK SHA-256** | `965e54fada60309076db7af3c16f34a43fd458c183bc9231f226718e2f596af9` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/spicetify/morphe-patches` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.spotify.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22Spotify%22%2C%22latestVersion%22%3A%229.2.4.2644%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Espotify-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22Spotify%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Espotify-v%5C%22%7D%22%7D) |

**Applied Patches:**
- Clean sharing links
- Hide Home and Browse ads
- Hide Premium tab
- Hide player ad cards
- Pin shortcuts on Home
- Spicetify extensions
- Theme colors

</details>

<details><summary><strong>TikTok</strong> (<code>com.zhiliaoapp.musically</code> — v48.0.4)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.zhiliaoapp.musically` |
| **Patched Package** | `com.zhiliaoapp.musically` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.2` |
| **APK SHA-256** | `0bedf175f8bd0165d59881048ee8f54185b77ebbf4f4bc4f521e855e40af4bf1` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/SysAdminDoc/hushfeed` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.zhiliaoapp.musically%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22TikTok%22%2C%22latestVersion%22%3A%2248.0.4%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Etiktok-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22TikTok%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Etiktok-v%5C%22%7D%22%7D) |

**Applied Patches:**
- Account cleanup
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
- Ghost mode
- Group likes per comment
- Hide CAPTCHA popups
- Hide Play Store update offer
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
- Turn off haptics
- Turn off screen transitions
- Turn profiles and comment pictures on tablets
- UI scale
- Use non-personalized search
- Use system font

</details>

<details><summary><strong>X</strong> (<code>com.twitter.android</code> — v12.19.1-release.0)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.twitter.android` |
| **Patched Package** | `com.twitter.android` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.3.0` |
| **APK SHA-256** | `bdf9cae2e4d9ba591c21d934a07b5a85ca6941f2b54f8ee8dc00f586ac1aa777` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/crimera/piko` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22com.twitter.android%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22X%22%2C%22latestVersion%22%3A%2212.19.1-release.0%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Ex-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22X%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Ex-v%5C%22%7D%22%7D) |

**Applied Patches:**
- Add ability to copy media link
- Block redirecting to X Lite
- Block update screen
- Clear tracking params
- Control video auto scroll
- Custom download folder
- Custom emoji font
- Custom font
- Custom share menu
- Custom sharing domain
- Customise post font size
- Customize Inline action Bar items
- Customize Navigation Bar items
- Customize default reply sorting
- Customize explore tabs
- Customize notification tabs
- Customize profile tabs
- Customize search suggestions
- Customize search tab items
- Customize side bar items
- Customize timeline top bar
- Delete from database
- Disable Play Store updates
- Disable auto timeline scroll on launch
- Disable chirp font
- Download patch
- Enable Undo Posts
- Enable debug menu for posts
- Enable force HD videos
- Force enable translate
- Handle custom twitter links
- Hide Banner
- Hide FAB
- Hide FAB Menu Buttons
- Hide Live Threads
- Hide Recommended Users
- Hide badges from navigation bar icons
- Hide bookmark icon in timeline
- Hide community badges
- Hide followed by context
- Hide hidden replies
- Hide immersive player
- Hide nudge button
- Hide post metrics
- Hide promote button
- Hide recommendation items
- Hook feature flag
- Import/Export login token
- Legacy share links
- Log server response
- More information on profile
- Native downloader
- Native reader mode
- Native translator
- No shortened URL
- Pause search suggestions
- Remove Ads
- Remove premium upsell
- Remove search suggestions
- Remove view count
- Restore legacy follower lists
- Round off numbers
- Selectable Text
- Share Tweet as Image
- Show changelogs
- Show poll results
- Show post source label
- Show sensitive media
- Support external downloader

</details>

<details><summary><strong>YouTube</strong> (<code>YoutubeAPP.fixedname</code> — v21.47.483)</summary>

| Property | Value |
| --- | --- |
| **Source Package** | `com.google.android.youtube` |
| **Patched Package** | `YoutubeAPP.fixedname` |
| **Version Code** | `2147483647` |
| **Morphe Engine** | `2.6.2` |
| **APK SHA-256** | `8a58b228cdbad98e8ac0beeb50f389e8d357b3ac9091ad50f5a6d3ce66022901` |
| **Signing Cert SHA-256** | `97c5c6b996e6e589bb8d0ad097587395637c1d05e5b1c15467f08b1fa78aad3a` |
| **Patch Sources** | `https://github.com/MorpheApp/morphe-patches` |
| **1-Click Obtainium** | [📲 Add to Obtainium](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22YoutubeAPP.fixedname%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FLoginRs99%2Fautomorph-builds%22%2C%22author%22%3A%22LoginRs99%22%2C%22name%22%3A%22YouTube%22%2C%22latestVersion%22%3A%2221.47.483%22%2C%22preferredApkIndex%22%3A0%2C%22overrideSource%22%3A%22GitHub%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3A%20false%2C%20%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22filterReleaseTitlesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22filterReleaseNotesByRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22verifyLatestTag%5C%22%3A%20false%2C%20%5C%22dontSortReleasesList%5C%22%3A%20false%2C%20%5C%22useLatestAssetDateAsReleaseDate%5C%22%3A%20false%2C%20%5C%22releaseTitleAsVersion%5C%22%3A%20false%2C%20%5C%22trackOnly%5C%22%3A%20false%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22versionDetection%5C%22%3A%20true%2C%20%5C%22releaseDateAsVersion%5C%22%3A%20false%2C%20%5C%22useVersionCodeAsOSVersion%5C%22%3A%20false%2C%20%5C%22apkFilterRegEx%5C%22%3A%20%5C%22%5Eyoutube-.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%20%5C%22invertAPKFilter%5C%22%3A%20false%2C%20%5C%22autoApkFilterByArch%5C%22%3A%20true%2C%20%5C%22appName%5C%22%3A%20%5C%22YouTube%5C%22%2C%20%5C%22shizukuPretendToBeGooglePlay%5C%22%3A%20false%2C%20%5C%22allowInsecure%5C%22%3A%20false%2C%20%5C%22exemptFromBackgroundUpdates%5C%22%3A%20false%2C%20%5C%22skipUpdateNotifications%5C%22%3A%20false%2C%20%5C%22about%5C%22%3A%20%5C%22%5C%22%2C%20%5C%22refreshBeforeDownload%5C%22%3A%20false%2C%20%5C%22filterReleasesByRegEx%5C%22%3A%20%5C%22%5Eyoutube-v%5C%22%7D%22%7D) |

**Applied Patches:**
- AI channel filter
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
