# Changelog

This changelog describes the launcher only. Changes to third-party apps are published by their own developers.

## 0.3.1 — 2026-12-04

- Make updater checks stable when releases match the installed version, preserve startup after feed failures, and bound persisted startup state.
- Refresh updates per app, stage updates until safe activation, and improve network failure diagnostics.

## 0.3.0 — 2026-11-11

- Update the launcher itself from the official GitHub releases: checksum-verified downloads over HTTPS, enabled by default, with the existing helper, first-frame health check and automatic rollback. A configured local signed feed keeps priority.

## 0.2.0 — 2026-11-11

- Discover and manage new public Storytold Craft repositories from a cached dynamic catalog, with safe package and application-entry selection.
- Restore unfinished queue tasks paused after restart, resume partial downloads where supported and show transfer estimates.
- Check and repair managed installations, inspect storage and remove selected unreferenced cache files or rollback versions.
- Add a quick-action palette and bounded local diagnostics for observable early launch failures.

- Add an update review with selectable apps, version comparisons, download totals and version-pin protection.
- Queue installations and package downloads with per-item progress, cancellation, failure isolation and retries.
- Open dropped project files in a selected Craft app and keep a clearable local recent-project history.
- Discover local Craft installations and new public products on the official GitHub account.
- Bundle official icons and screenshots for additional products and show release/platform availability in product details.

- Group tools into categories with shared catalog metadata, category filters and searchable category names.

- Add AniCraft, CADCraft, DeckCraft, FigCraft, GridCraft, SoundCraft and WordCraft to the app catalog and discipline filters.
- Follow the PrintCraft rename to PdfCraft for release downloads and executable detection while retaining existing local settings and installations.

## 0.1.0 — 2026-10-07

### Your creative workspace
- Native Rust desktop launcher for the ArtCraft application family, with search, filters, favorites and Light/Dark/System themes.
- Clear app selection, aligned download controls, automatic OS/CPU detection and a remembered save folder.
- Original CraftLauncher logo for the sidebar, native window, tray and desktop entry.
- Settings tabs for general preferences, launcher changes and project independence.
- Closing the window quits on Wayland, where hiding to the tray is unavailable; supported window backends retain the optional tray behavior.

### Installs and updates
- Verified package downloads, per-user installation, native launch, uninstall and previous-version rollback.
- Linux AppImages are extracted once and registered with a stable bin command and a desktop entry for KDE Plasma and GNOME.
- Global and per-app automatic-update options, version pins and deferred activation while an app runs.
- Signed local launcher updates with a separate helper, first-frame health checks and automatic recovery.

### Project
- Native build and test CI for Linux, Windows, macOS and FreeBSD; successful main builds publish all platform packages and checksums as GitHub Releases.
- Apache-2.0 source license, preserved third-party attributions, contribution and security guidance.
- CraftLauncher is developed independently by Eric Vogt and is not affiliated with the applications it manages.
