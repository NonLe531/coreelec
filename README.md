# CoreELEC for Phicomm N1

Unofficial CoreELEC build tree for the **Phicomm N1** (Amlogic S905D / GXL).

- CoreELEC branch: `n1-20.5`
- Base release: CoreELEC 20.5 (Nexus)
- Platform project: `Amlogic-ce`
- Device family: `Amlogic-ng`
- N1 target: `Phicomm_N1`
- Architecture: 32-bit ARM

> **Development status: work in progress.** The HDR and TrueHD changes in this branch are experimental. The current GitHub Actions patch-validation workflow is failing, and no firmware built with these changes has been verified. Do not treat the patches as confirmed fixes or as a stable release. A successful build and testing on the N1 are required before release.

## Device-specific work

This branch is intended for the Phicomm N1. The device configuration is located at:

`projects/Amlogic-ce/devices/Amlogic-ng/options`

Current work focuses on two playback problems reported on an N1 connected to a Toshiba display and an LG SL8YG soundbar:

1. **HDR / HDMI video recovery** — after HDR playback, the display can remain black even after playback stops and the output returns to 1080p SDR. A reboot is currently needed to recover.
2. **TrueHD audio recovery** — after TrueHD playback, switching to other audio formats can result in silence.

Experimental kernel patches are stored in:

`projects/Amlogic-ce/devices/Amlogic-ng/patches/linux/`

- `linux-20-fix-hdr-video-mute.patch` — work in progress for HDMI video-mute state handling across modesets.
- `linux-21-fix-truehd-fifo-reset.patch` — work in progress for the HDMI audio FIFO reset when leaving the MAT/MLP (TrueHD) path.

These patch descriptions state their intent only. They do **not** mean either issue is fixed. Patch application, kernel compilation, firmware generation, and real-device playback tests are still required. The existing N1 HDR policy patch is retained separately.

## Build

Build on a supported Linux environment using the CoreELEC build system. The N1 target configuration is 32-bit ARM.

From the repository root, the target build command is:

```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-ng ARCH=arm make image
```

The build system obtains and builds the required sources and packages. Allow substantial free disk space and build time. For general build-system requirements and troubleshooting, see the [CoreELEC project](https://github.com/CoreELEC/CoreELEC).

## GitHub Actions

The workflow [N1 kernel patch validation](.github/workflows/n1-patch-check.yml) is intended to:

1. Check that the two experimental patches apply to the pinned N1 kernel source.
2. Run the HDMI video-mute regression test.
3. Build the N1 image only after validation succeeds, then upload the build output as a workflow artifact.

A red workflow means validation or build failed; it does not produce a usable firmware. Check the [Actions runs](https://github.com/NonLe531/coreelec/actions) and their logs before using any output. Only a successful workflow with a downloadable image artifact confirms that the CI build completed.

## Upgrade

For a compatible update package named `CoreELEC-Amlogic-ng.arm-xxx.tar`:

1. Copy the update package to `/storage/.update/`.
2. Reboot the device.
3. Allow the update process to complete before interrupting power.

Back up the existing installation and configuration before updating. Do not install experimental builds on a production system unless you can recover the device.

## CoreELEC

CoreELEC is a 'Just enough OS' Linux distribution for running the award-winning [Kodi](https://kodi.tv) software on popular low-cost hardware. CoreELEC is a minor fork of [LibreELEC](https://libreelec.tv), it's built by the community for the community. [CoreELEC website](http://coreelec.org).

**Issues & Support**

Please report general CoreELEC issues via the CoreELEC [Forum](https://discourse.coreelec.org). For N1-specific issues in this fork, include the exact image version, reproduction steps, and a debug log.

**Donations**

At this moment we do not accept Donations. We are doing this for fun not for profit.

**License**

CoreELEC original code is released under [GPLv2](https://www.gnu.org/licenses/gpl-2.0.html).

**Copyright**

As CoreELEC includes code from many upstream projects it includes many copyright owners. CoreELEC makes NO claim of copyright on any upstream code. Patches to upstream code have the same license as the upstream project, unless specified otherwise. For a complete copyright list please checkout the source code to examine license headers. Unless expressly stated otherwise all code submitted to the CoreELEC project (in any form) is licensed under [GPLv2](https://www.gnu.org/licenses/gpl-2.0.html). You are absolutely free to retain copyright. To retain copyright simply add a copyright header to each submitted code page. If you submit code that is not your own work it is your responsibility to place a header stating the copyright.
