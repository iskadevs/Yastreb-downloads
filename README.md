# Yastreb Downloads

Official distribution packages for **Yastreb** — an anti-detect desktop browser
profile manager. The application's **source code is private**; this public
repository contains only the downloadable installer packages and their
checksums for every supported platform.

## Supported platforms

| Platform | Format | Filename |
|----------|--------|----------|
| Windows x64 | Installer | `Yastreb_<ver>_x64-setup.exe` |
| Windows x64 | MSI | `Yastreb_<ver>_x64_en-US.msi` |
| macOS x64 | Disk image | `Yastreb_<ver>_x64.dmg` |
| macOS arm64 | Disk image | `Yastreb_<ver>_aarch64.dmg` |
| Linux x64 | AppImage | `Yastreb_<ver>_amd64.AppImage` |
| Linux x64 | DEB | `Yastreb_<ver>_amd64.deb` |
| Linux x64 | RPM | `Yastreb_<ver>-1.x86_64.rpm` |

## Downloads

Open the **[Latest release](https://github.com/iskadevs/Yastreb-downloads/releases/latest)**
and download the package for your operating system. Every release ships with the
SHA-256 checksums of all of its packages.

### Linux

- **AppImage** — portable application bundle. It bundles the GTK/WebKitGTK
  libraries that Tauri's packager can collect; the host still needs a compatible
  glibc and desktop graphics stack.
- **DEB** — Ubuntu, Debian, Linux Mint and derivatives. Installing through the
  package manager resolves declared native dependencies.
- **RPM** — Fedora and compatible RPM distributions. Installing through DNF
  resolves declared native dependencies.

### macOS

- **DMG** for Apple Silicon (`aarch64`) and Intel (`x64`). Unsigned build: use
  Right-click → Open or `xattr -dr com.apple.quarantine` on first launch.

### Windows

- **NSIS installer (.exe)** — the recommended way to install on Windows x64.
- **MSI** — for managed deployment. Requires the WebView2 runtime.

## Install

### Linux DEB

~~~bash
sudo apt install ./Yastreb_*.deb
~~~

### Linux RPM

~~~bash
sudo dnf install ./Yastreb-*.rpm
~~~

### Linux AppImage

~~~bash
chmod +x ./Yastreb_*.AppImage
./Yastreb_*.AppImage
~~~

If AppImage cannot mount because FUSE compatibility is missing, install the
distribution's FUSE compatibility package or use the DEB/RPM package instead.

## First launch

Bun, Node.js, Rust and Cargo are build-time tools only and are not needed on
end-user machines. On supported systems, Yastreb automatically downloads the
compatible browser engine on first launch, verifies its SHA-256 checksum, and
installs it per user. Internet access is needed for this initial download.

## Security and integrity

Verify the downloaded package against the SHA-256 hash in the release's
checksum file before installing. Engine downloads are checked independently by
the application before activation.

## License

Proprietary software. All rights reserved.