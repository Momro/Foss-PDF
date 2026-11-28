# FOSS PDF

A simple, privacy-friendly open-source PDF reader for Android, built with Kotlin and Jetpack Compose (PDF rendering via PDFBox-Android, Apache-2.0).

The app requests no internet permission and uses no accounts, analytics, or tracking — it works fully offline.

## Features

- Open PDFs via the system file picker, with a "recently opened" list
- Swipe to turn pages
- Double-tap zooms the current page; pinch zooms continuously (single tap toggles the UI)
- Select and copy text: an invisible, selectable text layer sits on top of each page; in "select text" mode (top bar) the page is shown without the pager so long-press selection works directly on the PDF
- Full-text search with hit counter, previous/next, and highlighting in the document
- Share PDFs via the Android share sheet
- Rename PDFs directly
- The app version is shown in the home top bar

The app UI is available in English and German (depending on the system language).

## Install

Download the latest APK from the [Releases](https://github.com/Momro/FOSS-PDF/releases) page and install it. On first install after a test build, uninstall the old version once (test builds are signed with a different key).

The app is also being prepared for the official [F-Droid](https://f-droid.org) catalog (see below).

## Development

High-level documentation (architecture, feature notes, releases & CI) is drafted under `docs/wiki/` and mirrored into the GitHub wiki.

### Local build

Requires JDK 17.

```bash
./gradlew :app:assembleDebug
```

## Releases (automatic on every push)

GitHub Actions (`.github/workflows/release.yml`):

- **Every push to any branch** → test release as a pre-release (tag `test-<run-number>`)
- **Push of a tag `vX.Y.Z`** → regular release (tag `vX.Y.Z`, not a pre-release) with the APK attached

```bash
# adjust versionName in app/build.gradle.kts to match the tag, then:
git tag v1.0.1
git push origin v1.0.1
```

**Signed release:** once the following 4 repository secrets exist
(GitHub → Settings → Secrets and variables → Actions), the release APK is signed with them:

- `KEYSTORE_BASE64` – Base64-encoded PKCS12 keystore
- `KEYSTORE_PASSWORD` – keystore password
- `KEY_ALIAS` – e.g. `fosspdf`
- `KEY_PASSWORD` – key password

Create a keystore locally (PKCS12, suitable for Android signing):

```bash
keytool -genkeypair -v -keystore release.p12 -storetype PKCS12 -alias fosspdf \
  -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=FOSS PDF"
base64 -w0 release.p12   # macOS: base64 -i release.p12
```

Until the secrets are set, a debug-signed (installable) APK is published instead.

## F-Droid

Goal: inclusion in the official F-Droid catalog.

Already prepared in this repo:

- Store texts (EN/DE) and a 512px icon under `fastlane/metadata/android/` (F-Droid reads the fastlane structure from the app repo)
- Draft of the fdroiddata metadata under `fdroid/metadata.yml`
- Reproducible-build prerequisites: pinned versions, `dependenciesInfo` disabled (in `app/build.gradle.kts`)

Procedure:

1. First release is tagged: `v1.0.0` (commit `227d223dc0a24e238e16bcd2833f09ef787a4827`, versionName `1.0` / versionCode `9` in `app/build.gradle.kts`; `UpdateCheckMode: Tags ^v[0-9.]+$` ignores the `test-*` tags)
2. Create a free account on [gitlab.com](https://gitlab.com), then fork [gitlab.com/fdroid/fdroiddata](https://gitlab.com/fdroid/fdroiddata)
3. In the fork, add the file `metadata/dev.momro.fosspdf.yml` — the content is ready in `fdroid/metadata.yml` in this repo (tag commit hash already filled in)
4. Open a merge request against `fdroid/fdroiddata` and set the label "New App"
5. F-Droid builds the app from source and signs it with its own F-Droid key (our keystore is only for GitHub releases). After the merge, the app appears in the catalog after about 24–48 h; updates then run automatically via new `v*` tags

Local check: `pip install fdroidserver` → `fdroid lint metadata/dev.momro.fosspdf.yml` (the fdroiddata CI lints and builds it automatically on the MR as well).

## License

This project is licensed under **GPL-3.0** — see [LICENSE](LICENSE). The PDF rendering library PDFBox-Android is licensed under Apache-2.0.
