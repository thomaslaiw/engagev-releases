# EngageV / DeepDict — releases

APK releases for the **DeepDict (EngageV)** vocabulary app, developed as an EdUHK final-year project.

## ⚠️ Protected work — EdUHK honour project

> **This project is protected under the EdUHK Honour Code. Copying, reproducing, redistributing
> or submitting this work (in whole or in part) as one's own is NOT allowed.**
>
> © 2026 Lai Tsz Yeung (Thomas Lai) · The Education University of Hong Kong.
> This repository contains **compiled application packages only** (no source code).
> All rights reserved. No permission is granted to reuse, decompile, re-publish or
> submit this work for assessment. See [LICENSE](LICENSE).

## Download

| Version | Date | File |
|---|---|---|
| 1.1.0 | 2026-12-16 | [deepdict-1.1.0.apk](deepdict-1.1.0.apk) |
| 1.0.0 | 2026-12-15 | [deepdict-1.0.0.apk](deepdict-1.0.0.apk) |

Install: open the `.apk` on an Android device → allow "install unknown apps" → install.

## Check for updates inside the app

The app's **Splash screen** (first page) shows:

- `v1.1.0` — the running version
- **check update** — compares with `version.json` in this repo
- **versions** — list of releases (tap one to download its APK)

`version.json` is the update manifest:

```json
{
  "latest": "1.1.0",
  "releasedAt": "2026-12-16",
  "releases": [
    { "version": "1.1.0", "date": "2026-12-16", "apk": "<url>", "notes": ["..."] }
  ]
}
```

## How a new release is published

1. Bump the version in `package.json` (single source of truth; `vite.config.js`
   injects it as `__APP_VERSION__`) and in `android/app/build.gradle`
   (`versionCode` + `versionName`).
2. `npm run build && npx cap sync android`
3. `cd android && JAVA_HOME=<jdk-21> ./gradlew assembleDebug --no-daemon`
4. Copy `android/app/build/outputs/apk/debug/app-debug.apk` → `deepdict-<version>.apk`
5. Add the entry at the top of `version.json`, commit, push.

This repository is public **only** so the in-app update check can fetch `version.json`
without requiring an account. No source code is published here.
