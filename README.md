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
