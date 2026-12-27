<p align="center"><img src="assets/icons/valhalla_icon.png" alt="Valhalla app icon" width="96"></p>

# Valhalla — server management client

[简体中文](README.md) · [Project docs](docs/README.md) · [Releases](https://github.com/NornsInteractive/valhalla/releases) · [Issues](https://github.com/NornsInteractive/valhalla/issues)

Flutter remote server management for primarily Windows and Android. [Website](https://norns.cc.cd) · [Microsoft Store](https://apps.microsoft.com/store/detail/9MZ8ML12WH8R?cid=DevShareMCLPCS) · [APKPure](https://apkpure.com/p/com.norns.valhalla) · [distribution](https://ygg.norns.cc.cd/d/com.norns.valhalla).

## Features

SSH host profiles and host-key validation with secure credential storage; independent terminal tabs, explicit history restoration, optional tmux/Mosh; SFTP browse/edit/upload/download; CPU, RAM, disk, load, uptime, processes and systemd service operations; Docker CLI container logs and terminal; remote ACP agents with permission confirmation and independent CLI sessions (Codex/OpenCode/Claude); NAS SFTP, WebDAV/HTTP(S), SMB, Jellyfin/Emby browsing and playback, downloads, favorites and playlists. System/light/dark/AMOLED themes and 17 interface languages. Windows brings an existing instance forward rather than creating another.

## Install and first connection

The verified GitHub [v1.0.43 release](https://github.com/NornsInteractive/valhalla/releases/tag/v1.0.43) lists signed Android arm64-v8a / armeabi-v7a / x86_64 APKs, an AAB, Linux x64 archive and checksum files. Windows Store and older standalone builds have separate versions. Choose your platform; source archives are not installers.

- Windows: Windows 10/11 x64, build 19041 or later. Store installation is preferred; older EXE and ZIP are listed in the Chinese README. Extract ZIP completely with DLLs and data. Standalone EXE is unsigned; a Partner Center unsigned MSIX is not a user installer.
- Android: select matching ABI and signing identity. For migration from `com.antigravity.valhalla.valhalla` to `com.norns.valhalla`, export old configuration and import into the new app before uninstalling anything; backup excludes secrets, terminal history, chat text, downloads and NAS index.
- Linux: extract full Debian 12 x64-targeted archive; run `./valhalla`, retaining `lib`, `data`, notices and build info. Requires graphical session, GTK 3, libsecret and libmpv.so.2; Linux desktop runtime acceptance is not established by packaging.

1. Add an SSH server you own or are explicitly authorized to administer, such as host `server.example.com`, port `22`, user `operator`. Provide your actual approved credentials only in the app.
2. Match the fingerprint through a trusted channel. If changed, stop and confirm rather than bypassing verification.
3. On connection, run a read-only `pwd`, `ls` or `uptime` to verify the machine; test SFTP using a disposable file before editing live data.
4. Docker, systemd, Mosh, tmux and agents require appropriate remote tools and account permissions. Confirm destructive commands separately; use the relevant authorized NAS source and test a small file first.

Troubleshooting: confirm DNS/port/reachability and server credentials if SSH fails; confirm account and server tool privileges for Docker/systemd, and TLS/host keys for remote media. Do not turn off verification to resolve errors.

## Develop

Flutter 3.38.1 / Dart 3.10.0; install target-native build tools and use the lockfile.

```bash
git clone https://github.com/NornsInteractive/valhalla.git
cd valhalla
flutter pub get --enforce-lockfile
flutter gen-l10n
flutter run
flutter analyze --no-pub
flutter test --no-pub
```

`lib/core` configuration/services; `lib/data` storage; `lib/features` terminal/files/agents/NAS; `lib/infrastructure` protocol integrations; `lib/l10n` localization; `packages/` native/local dependencies (xterm MIT); `test/`, `integration_test/`, `tool/` checks/builds. [Architecture](docs/02-architecture/01-system-architecture.md) · [NAS architecture](docs/02-architecture/04-nas-streaming-architecture.md) · [Build environments](docs/04-testing-and-deployment/02-deployment-and-environment-guide.md) · [Android signing](docs/04-testing-and-deployment/05-android-release-signing.md).

Report version, OS and reproduction steps; redact credentials/tokens/private keys. [Privacy (EN)](PRIVACY.en.md) · [Privacy (中文)](PRIVACY.md). PolyForm Noncommercial License 1.0.0: [LICENSE](LICENSE), [NOTICE](NOTICE), [licensing](docs/licensing.md); third-party components retain their licenses. Commercial inquiries: norns.soft@gmail.com. No fresh runtime acceptance was performed for this documentation update.
