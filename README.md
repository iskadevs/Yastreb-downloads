# CloakDesk Downloads

Official **Linux binary distribution** for CloakDesk. The application source repository remains private; this repository contains only public downloadable packages and release information.

## Downloads

Open **[Latest release](https://github.com/sender-dev/CloakDesk-downloads/releases/latest)** and select the package matching your distribution:

- **AppImage** — portable application bundle. On Linux it still requires the WebKitGTK 4.1 runtime provided by the host OS.
- **DEB** — Ubuntu, Debian, Linux Mint and derivatives. Installing through the package manager resolves declared native dependencies.
- **RPM** — Fedora and compatible RPM distributions. Installing through DNF resolves declared native dependencies.
- **SHA256SUMS.txt** — SHA-256 checksums for all packages in the release.

## First launch

Bun, Node.js, Rust and Cargo are build-time tools only and are not needed on end-user machines. On supported Linux x86_64 systems, CloakDesk automatically downloads the compatible CloakBrowser engine on first launch, verifies its SHA-256 checksum, and installs it per user. Internet access is needed for this initial download.

## Install

For DEB, open the package installer or run:

~~~bash
sudo apt install ./cloakdesk_*.deb
~~~

For RPM, open the package installer or run:

~~~bash
sudo dnf install ./cloakdesk-*.rpm
~~~

For AppImage:

~~~bash
chmod +x ./CloakDesk_*.AppImage
./CloakDesk_*.AppImage
~~~

The AppImage cannot install system libraries on the user's behalf. If WebKitGTK is missing on Ubuntu/Debian, install it with **sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0 libayatana-appindicator3-1**.

## Security and integrity

Verify the downloaded package against the SHA-256 hash in SHA256SUMS.txt before installing. Engine downloads are checked independently by the application before activation.

## License

Proprietary software. All rights reserved.
