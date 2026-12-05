# CoreELEC for Phicomm N1

This repository contains the community CoreELEC build for the Phicomm N1 (Amlogic S905D).

## Install an update

1. Download the **Phicomm N1 / Amlogic-ng ARM** `.tar` update package from the successful GitHub Actions build artifact.
2. Copy the `.tar` file to `/storage/.update/` on the running CoreELEC device.
3. Reboot the device and allow the update to complete.

Do not extract the update archive. Keep a backup of important settings before updating.

## Build

The N1 target is configured as:

- Project: `Amlogic-ce`
- Device platform: `Amlogic-ng`
- Board: `Phicomm_N1`
- Architecture: 32-bit ARM userspace with the Amlogic 4.9 kernel

A GitHub Actions workflow is provided at **Actions → Phicomm N1 build**. It can be started manually with **Run workflow** or automatically when commits are pushed to an `automation/**` branch. The workflow builds the release update archive using:

```sh
PROJECT=Amlogic-ce DEVICE=Amlogic-ng ARCH=arm ./scripts/image release
```

The resulting `.tar` update package and SHA-256 checksum are uploaded as a workflow artifact. A successful workflow run is required before an artifact should be treated as installable.

## Upstream

CoreELEC is a "Just enough OS" Linux distribution for running Kodi on supported hardware. It is a community fork of [LibreELEC](https://libreelec.tv).

- [CoreELEC website](https://coreelec.org)
- [CoreELEC forum](https://discourse.coreelec.org)
- [Kodi](https://kodi.tv)

## License and copyright

CoreELEC original code is released under [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html). This repository includes code from upstream projects under their respective licenses. Refer to individual source-file headers and license files for details.
