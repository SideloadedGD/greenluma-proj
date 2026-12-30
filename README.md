# Greenluma

<img src="media/icon.svg" alt="Greenluma icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ⚡ **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Greenluma is packaged as a portable Windows x64 build with isolated config directories and a minimal dependency footprint. Runtime options live next to the executable.

The project layout keeps media assets, profiles and logs in separate folders under the install root. Hot-reload config and local profile stores are enabled by default. Optional GPU backends can be selected from the active profile when the host provides suitable drivers. SHA-256 checksums are published next to each release asset.

**Direct download:** [https://riftex.cc/r/greenluma](https://riftex.cc/r/greenluma)

- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Release page with ZIP builds

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🖥️ Desktop Integration
- Runs from an isolated portable directory.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- High-contrast panel theme is available from global settings.
### ⌨️ Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Keyboard-only navigation covers the main grid and search results.
### 🔄 Updates
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Release notes list breaking config changes when they occur.
- Side-by-side version folders are supported by design.
### 🌐 Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.
- Font scale can be adjusted without restarting the process.
## Default Configuration Profile

```json
{
  "package": "greenluma-portable",
  "target": "Greenluma",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Screen-reader friendly labels are included for primary actions.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Verification
- SHA-256 values are published next to each release asset.
- Local checksum helpers can re-hash the portable folder after copy.
- VC++ runtime fragments ship in the archive when the host does not provide them.
- Side-by-side version folders make rollback a rename away.

## Profile Isolation
- Each extracted copy keeps its own `profiles/` tree next to the binary.
- Switching machines is a folder copy; no registry keys are required.
- Broken profiles are renamed with a `.bad` suffix instead of crashing startup.
- Export helpers can pack a single profile for sharing between installs.

## Startup Path
- Cold start loads only the modules referenced by the active profile.
- Warm start reuses the local cache when the install drive is fast enough.
- Optional GPU paths fail soft and fall back without aborting the process.
- A short status line in the log marks which backend was selected.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`steam-library` · `greenluma-portable` · `pc-steam-tools` · `windows-utility-2026` · `developer-tools` · `steam-toolkit` · `local-profiles` · `setup-greenluma` · `steam-helper` · `install-greenluma` · `portable-x64` · `game-library-tools` · `windows-x64` · `utility` · `steam-family` · `steam-tools-2026` · `software-engineering` · `greenluma-setup` · `portable-app` · `open-source`

### Topics
`2026-release` · `steam-tools-2026` · `portable-x64` · `windows-x64` · `steam-toolkit` · `greenluma-setup`
