# FOSS PDF

A simple, privacy-friendly open-source PDF reader for Android.

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![CI](https://github.com/Momro/FOSS-PDF/actions/workflows/release.yml/badge.svg)](https://github.com/Momro/FOSS-PDF/actions)
[![min Android](https://img.shields.io/badge/min%20Android-8.0%20(API%2026)-brightgreen.svg)]()

## About

FOSS PDF is a minimal PDF reader built with Kotlin and Jetpack Compose. It works fully offline: the app requests no internet permission and uses no accounts, analytics, or tracking. Documents are opened through the Android system file picker (Storage Access Framework) and only referenced by URI — nothing is uploaded anywhere. The "recently opened" list is stored locally on the device.

The app UI is available in English and German (depending on the system language).

## Features

- Open PDFs via the system file picker, with a "recently opened" list
- Swipe to turn pages
- Double-tap zooms the current page; pinch zooms continuously (single tap toggles the UI)
- Select and copy text: an invisible, selectable text layer sits on top of each page; in "select text" mode (top bar) the page is shown without the pager so long-press selection works directly on the PDF
- Full-text search with hit counter, previous/next, and highlighting in the document
- Share PDFs via the Android share sheet
- Rename PDFs directly
- The app version is shown in the home top bar

## Install

- **GitHub:** download the latest APK from the [Releases](https://github.com/Momro/FOSS-PDF/releases) page and install it. If you previously installed a test build, uninstall it once first (test builds use a different signing key).
- **F-Droid:** a [Request for Packaging](https://gitlab.com/fdroid/rfp/-/work_items/4894) has been filed; once it is processed, the app will be available in the official F-Droid catalog and will receive automatic updates from there.

## Tech stack

- Kotlin, Jetpack Compose (Material 3)
- Android ViewModel/Lifecycle, DataStore Preferences (local "recently opened" list)
- [PDFBox-Android](https://github.com/TomRoush/PdfBox-Android) (Apache-2.0) for page rendering and text extraction
- minSdk 26 (Android 8.0), targetSdk 35; Gradle (Kotlin DSL), JDK 17 toolchain

## Repository structure

- `app/` — the Android app module (source under `app/src/main/java/dev/momro/fosspdf/`)
- `fastlane/metadata/android/` — store listing texts (EN/DE) and app icon, read by F-Droid from this repo
- `fdroid/` — draft fdroiddata metadata for F-Droid
- `.github/workflows/release.yml` — CI that builds the APK and publishes it as a GitHub release
- `docs/wiki/` — architecture and CI notes

## Contributing

Bug reports and feature ideas are welcome via [GitHub Issues](https://github.com/Momro/FOSS-PDF/issues). Pull requests are welcome as well.

## License

This project is licensed under **GPL-3.0** — see [LICENSE](LICENSE). The PDF rendering library PDFBox-Android is licensed under Apache-2.0.
