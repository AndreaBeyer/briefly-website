<div align="center">
  <img src="assets/briefly.png" alt="Briefly app icon" width="100">
  <h1>Briefly</h1>
  <p><strong>Your sources. The essentials.</strong></p>
  <p>A mobile news reader with on-device and cloud AI summaries, designed for phones and tablets.</p>
  <p><strong>Android beta</strong> · React Native · Expo · TypeScript · Gemini Nano</p>
  <p>
    <a href="https://briefly.andrea-beyer.fr/">Official website</a> ·
    <a href="https://github.com/AndreaBeyer/briefly-website/releases">Download beta</a> ·
    <a href="README.fr.md">🇫🇷 Français</a>
  </p>
</div>

---

## The product

Briefly provides a single reading environment for Google News, Feedly, Inoreader, and YouTube. The idea is simple: browse your usual sources, read at your own pace, and summarize the material you choose without needing another account.

| Feature | What it offers |
| --- | --- |
| Unified reader | Dedicated web views, navigation, provider sessions and share links. |
| Local AI | Gemini Nano summarizes article text on compatible Android devices without an API key. |
| Online AI | Optional Gemini API with a personal key. Switch during a slow local summary after explicit confirmation; the preferred engine is preserved. |
| Personal library | Favorites, captured article text and summaries stored on the device. |
| Video | YouTube playback; optional SponsorBlock and DeArrow; summaries when accessible transcripts are available. |
| Accessibility & design | Light/dark/system themes, 16 languages, responsive phone and tablet layouts. |

## Technical overview

- **Mobile:** React Native, Expo SDK 58, TypeScript, Expo Router.
- **Native integration:** Android WebView bridge, on-device Gemini Nano through Expo AI, and native screen keep-awake during long local generations.
- **Data:** SQLite for local settings and favorites; SecureStore for the optional Gemini API key.
- **Reliability:** explicit consent for cloud transfer, cancellable local generation, guarded fallback so late results cannot replace the selected engine's response.
- **Quality:** 39 automated tests for local/cloud switching, language coverage, filters, and YouTube-related behavior; TypeScript check, lint (no errors), and signed Android release build. Manual validation on a Galaxy Z Fold7.

The application has no Briefly-operated backend. Provider websites and online AI services retain their own availability, account requirements, terms, and limits.

## Try the Android beta

1. Open [the latest beta release](https://github.com/AndreaBeyer/briefly-website/releases).
2. Download the signed Android APK (ARM64 and x86-64, Android 8.0+).
3. Open it on your device. Android may ask you to authorize installation from the app handling the download.
4. Choose your summary engine in Settings. Gemini Nano requires a compatible device; online summaries require a personal Gemini API key and acceptance of the applicable API terms.

The release is a **pre-release**, not a Google Play distribution. Only install it if you want to test the app. A previously installed version can only be updated in place if its signing certificate matches.

## About this repository

This public repository contains Briefly's presentation website, documentation and downloadable beta builds. The mobile app source is kept private. The APK is distributed for evaluation; GitHub's automatically generated source archives contain the website, not the mobile app.

Developed as a personal mobile application project by [Andréa Beyer](https://andrea-beyer.fr/). Feedback is welcome.

[Privacy policy](https://briefly.andrea-beyer.fr/en/privacy-policy.html) · [Terms of use](https://briefly.andrea-beyer.fr/en/terms.html)
