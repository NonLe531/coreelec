# CoreELEC for Phicomm N1

Unofficial CoreELEC build tree for the **Phicomm N1** (Amlogic S905D / GXL).

- CoreELEC branch: `n1-20.5`
- Base release: CoreELEC 20.5 (Nexus)
- Platform project: `Amlogic-ce`
- Device family: `Amlogic-ng`
- N1 target: `Phicomm_N1`
- Architecture: 32-bit ARM

> **Development status: experimental.** The HDR and TrueHD kernel changes are under development. CI has verified that both patches apply to the pinned N1 kernel source and that the HDMI mute regression checks pass. The full firmware build is a separate step and must finish successfully before an image is available. Neither playback issue is considered fixed until the resulting image has also been tested on physical N1 hardware.

## Device-specific work

This branch targets the Phicomm N1. Its device configuration is:

`projects/Amlogic-ce/devices/Amlogic-ng/options`

Current work addresses two playback problems reported on an N1 connected to a Toshiba display and an LG SL8YG soundbar:

1. **HDR / HDMI video recovery** — after HDR playback, the display can remain black even after playback stops and the output returns to 1080p SDR. A reboot has been needed to recover.
2. **TrueHD audio recovery** — after TrueHD playback, switching to other audio formats can result in silence.

Experimental kernel patches are stored in:

`projects/Amlogic-ce/devices/Amlogic-ng/patches/linux/`

- `linux-20-fix-hdr-video-mute.patch` — experimental HDMI video-mute state handling across modesets.
- `linux-21-fix-truehd-fifo-reset.patch` — experimental HDMI audio FIFO reset when leaving the MAT/MLP (TrueHD) path.

These patch names describe their intended purpose, not a confirmed fix. The existing N1 HDR policy patch is retained separately. Successful patch checks do not prove runtime behavior; kernel compilation, firmware generation, and real-device playback tests are still required.

## Build

The N1 target uses 32-bit ARM. From the repository root, build with:

```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-ng ARCH=arm make image
```

The CoreELEC build system downloads and builds the required sources and packages. A supported Linux environment, substantial free disk space, and considerable build time are required. See the [CoreELEC project](https://github.com/CoreELEC/CoreELEC) for general build-system information.

## GitHub Actions

The [N1 kernel patch validation workflow](.github/workflows/n1-patch-check.yml):

1. Checks that both experimental patches apply to the pinned N1 kernel source.
2. Runs the HDMI video-mute regression test, including negative controls.
3. Builds the N1 image only after validation succeeds.
4. Uploads the generated target files as the `CoreELEC-N1-20.5-image` artifact.

The latest run is [run #28](https://github.com/NonLe531/coreelec/actions/runs/47458605027). Its patch-validation job passed; the full image-build job was still running at the time this README was updated. Check the [Actions page](https://github.com/NonLe531/coreelec/actions) for the current status. Only a completed successful build with the downloadable image artifact confirms that CI produced firmware.

## Upgrade

For a compatible update package named `CoreELEC-Amlogic-ng.arm-xxx.tar`:

1. Copy the update package to `/storage/.update/`.
2. Reboot the device.
3. Allow the update process to complete before interrupting power.

Back up the existing installation and configuration before updating. Do not install experimental builds on a production system unless you can recover the device. An image that has only passed CI must still be tested on the N1 before being treated as a fix.

## CoreELEC

CoreELEC is a 'Just enough OS' Linux distribution for running the [Kodi](https://kodi.tv) software on popular low-cost hardware. CoreELEC is a community fork of [LibreELEC](https://libreelec.tv). Visit the [CoreELEC website](https://coreelec.org).

**Issues & Support**

For general CoreELEC issues, use the [CoreELEC Forum](https://discourse.coreelec.org). For N1-specific issues in this fork, include the exact image version, reproduction steps, and a debug log.

**Donations**

At this moment we do not accept donations. This project is maintained for fun, not profit.

**License**

CoreELEC original code is released under [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).

**Copyright**

CoreELEC includes code from many upstream projects and makes no claim of copyright over upstream code. Patches to upstream code retain the applicable upstream license unless otherwise specified. See source-file headers for copyright information.
