# Termux Script Translator

Turn plain-language requests into Termux shell scripts. The web translator runs
entirely in your browser; the Android app bundles the same page and works
offline.

## Download the Android app

Open the repository's **Releases** page and download the latest
`termux-translator-*.apk`. If installing manually, Android may ask you to allow
installing apps from your browser or file manager.

Release APKs are built with a debug signing key for convenient testing and
direct installation. They are not signed for Google Play distribution.

## Build locally

Install JDK 17, Gradle 8.9, and Android SDK platform 35/build tools 35.0.0, then
run:

```sh
gradle assembleRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`. The
build copies the root `index.html` into the app assets, so the web page remains
the single source of truth.

Pushing to `main` builds an APK artifact in GitHub Actions. Pushing a version
tag such as `v1.0.0` also publishes the APK as a GitHub Release asset.

## Smarter translation (v1.1.0)

- **Offline engine**: handles package installs (with unknown-package fallback), updates, storage access, web servers (port, folder, LAN sharing), SSH start/stop, `git clone user/repo`, file downloads, timestamped backups, folders/files, Python venv and pip, wake lock, Termux:API actions and system info. Destructive requests are refused.
- **AI mode (optional)**: tick "AI mode (Claude)", paste your own Anthropic API key, and describe any task in plain language. Use **Refine** to tweak the last script ("also log output to a file"). If the API call fails, the offline result is shown instead. The key is only saved on the device if you tick "Remember".
