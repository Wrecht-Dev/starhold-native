# Starhold Native

[![CI](https://github.com/Wrecht-Dev/starhold-native/actions/workflows/ci.yml/badge.svg)](https://github.com/Wrecht-Dev/starhold-native/actions/workflows/ci.yml)
[![Release](https://github.com/Wrecht-Dev/starhold-native/actions/workflows/release.yml/badge.svg)](https://github.com/Wrecht-Dev/starhold-native/actions/workflows/release.yml)

Native client applications for [Starhold](https://github.com/Wrecht-Dev/starhold-server),
built with Kotlin Multiplatform and Compose Multiplatform: one shared UI and
one shared API client, with thin platform entry points and player engines.

| Target | Artifact | Player engine |
|---|---|---|
| Android phones/tablets | APK / AAB | AndroidX Media3 (ExoPlayer) |
| Android TV | Same APK, leanback launcher | AndroidX Media3 (ExoPlayer) |
| iOS / iPadOS | Xcode app embedding `StarholdApp.framework` | AVPlayer |
| macOS | `.dmg` (JVM desktop) | External mpv, JSON IPC |
| Windows | `.msi` (JVM desktop) | External mpv (no IPC on Windows) |
| Linux | `.deb` / `.rpm` (JVM desktop) | External mpv, JSON IPC |

This repository is independent: it does not modify, vendor or link the Go
server, the web app, the admin console or the Flutter client. It is a
separate client that speaks the same HTTP APIs.

## Download

Prebuilt binaries are attached to
[GitHub Releases](https://github.com/Wrecht-Dev/starhold-native/releases):

| Platform | Asset |
|---|---|
| Android phone/tablet + Android TV | `Starhold-<version>.apk` |
| Google Play upload | `Starhold-<version>.aab` |
| Debian/Ubuntu | `starhold_<version>_amd64.deb` |
| Fedora/RHEL | `starhold-<version>-1.x86_64.rpm` |
| macOS | `Starhold-<version>.dmg` |
| Windows | `Starhold-<version>.msi` |
| iOS Simulator (unsigned) | `Starhold-<version>-ios-simulator.zip` |

The APK is universal (one file for phones, tablets and TV) and signed with
this repository's release key, so releases install over each other. iOS
device builds require your own Apple team; see
[docs/GITHUB-RELEASES.md](docs/GITHUB-RELEASES.md).

## What works

A native implementation of the web client's flow, against the same
endpoints:

- **Auth** — server discovery/health check, password login, TOTP challenge,
  invite signup, session restore, 401 handling.
- **Shell** — navigation position from server-synced preferences, compact
  density, back stack, global search.
- **Home** — backdrop hero, Continue watching, Recently added, a rail per
  library.
- **Browse** — poster grid, sort by name/added/year, genre filters, paged
  infinite scroll.
- **Detail** — backdrop, poster, metadata, genres, plot, resume-aware Play,
  favourite, watched, seasons/episodes for series, tracks for albums,
  similar titles, reader entry for books/comics.
- **Player** — server-side direct/remux decision with capability
  negotiation, audio/subtitle track menus, Compose-rendered WebVTT
  subtitles, playback speed, progress sync, Up Next, live channel mode.
- **Readers** — EPUB chapters rendered as native text (themes, font sizes,
  chapter navigation, saved position); comic/PDF page viewer with zoom and
  page slider.
- **Live TV** — channels, groups, favourites, now/next EPG, playback.
- **Settings** — account, appearance, playback, TOTP MFA, recovery codes,
  app passwords, companion devices, error-reporting toggle, session
  revocation.
- **Android TV** — leanback launcher and TV-sized targets.

Known omissions are tracked in
[docs/06-PARITY-MATRIX.md](docs/06-PARITY-MATRIX.md). The main ones:
downloads, a full EPG time grid, an A–Z index, music tabs and book/comic
grouping, inline EPUB images, a PiP button and a pairing-code UI.

## Repository layout

```text
starhold-native/
  docs/                    Recon, UI spec, API contract, architecture, platforms, build, parity
  core/                    KMP library: models, HTTP client, session/preferences, formatting,
                           WebVTT parser, HTML-to-text; unit tests; no Compose
  composeApp/              Compose Multiplatform UI and platform entry points
    src/commonMain/        Theme, icons, navigation, all screens, player abstraction
    src/androidMain/       MainActivity, Media3 engine, TV support, manifest/icons/banner
    src/desktopMain/       main(), mpv IPC engine, preferences store, packaging icon
    src/iosMain/           MainViewController, AVPlayer engine, NSUserDefaults store
  iosApp/                  Xcode project embedding the StarholdApp framework
  tools/                   Icon/banner source SVG and generated masters
```

## Building

Requirements: JDK 21; Android SDK with platform 36 for Android builds;
macOS with Xcode 16 for iOS; Windows with WiX for the MSI.

```bash
export JAVA_HOME=$HOME/.jdks/temurin-21

./gradlew :core:desktopTest                 # core unit tests
./gradlew :composeApp:assembleDebug         # APK
./gradlew :composeApp:run                   # desktop (needs a display)
./gradlew :composeApp:packageDeb            # Linux .deb (needs dpkg)
./gradlew :composeApp:packageRpm            # Linux .rpm (needs rpmbuild)
./gradlew :composeApp:linkDebugFrameworkIosSimulatorArm64   # iOS framework (macOS)
```

The APK is written to
`composeApp/build/outputs/apk/debug/composeApp-debug.apk`.

For iOS, open `iosApp/Starhold.xcodeproj`; its build phase runs
`:composeApp:embedAndSignAppleFrameworkForXcode`.

On first launch the app asks for the server URL (for example
`https://media.example.com` or `http://192.168.1.10:8080`), then a username
and password, then a TOTP code if one is enabled. If the address has no
scheme, `http://` is assumed; redirects to the canonical origin are
followed, including on the login request, and the final origin is
remembered.

Phones and phone-sized windows use a bottom navigation bar; tablets,
desktop and TV honour the navigation position chosen in Settings. The
video player is edge-to-edge; other screens respect system insets.

## Server compatibility

The app uses the server's native `/api/v1` surface, plus the Jellyfin
endpoints the web client relies on (resume, latest, seasons/episodes, image
URLs, playback info). Requests authenticate with
`Authorization: Bearer <token>`; media URLs carry the same header rather
than a token query parameter. The contract is documented in
[docs/02-API-CONTRACT.md](docs/02-API-CONTRACT.md).

## Status

Releases are built by GitHub Actions on `v*` tags for Android, Linux,
macOS and Windows, plus an unsigned iOS simulator build. Feature parity
with the web client is tracked in
[docs/06-PARITY-MATRIX.md](docs/06-PARITY-MATRIX.md).

## Licence

No licence has been chosen for this repository yet. The Starhold server and
web client remain separate works under their own terms; nothing from the
GPL-2.0 Flutter fork is copied into this codebase.
