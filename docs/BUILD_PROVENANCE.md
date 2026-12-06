# Build provenance — Radxa Cubie A5E ImmortalWrt

This record describes the local WSL checkout and build artifacts reported by the developer on 2026-12-06. It records observed values; it does not claim a clean-room rebuild has been performed.

## Main source

- Upstream repository: https://github.com/immortalwrt/immortalwrt.git
- Exact source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`
- Local checkout: `~/immortalwrt-build/immortalwrt`
- Target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`
- Kernel observed: `6.18.60`
- U-Boot observed: `2026.04`

## Feed configuration and revisions

The checkout's `feeds.conf.default` listed:

```
src-git packages https://github.com/immortalwrt/packages.git
src-git luci https://github.com/immortalwrt/luci.git
src-git routing https://github.com/openwrt/routing.git
src-git telephony https://github.com/openwrt/telephony.git
src-git video https://github.com/openwrt/video.git
```

The generated `feeds.buildinfo` recorded:

- packages: `7a34fbb3596b47fd6d6438263f2d3d578c8f5c7c`
- luci: `6839c87b4da0e8274ab6c0948e688c26447c1547`
- routing: configured, no resolved revision recorded
- telephony: configured, no resolved revision recorded
- video: configured, no resolved revision recorded

Only `feeds/packages` and `feeds/luci` were present as checked-out directories in the captured local listing. The other feed repositories were not present in that listing. Do not invent or assume their revisions.

## Custom APK repository

The local modified file `package/system/apk/files/customfeeds.list` contained the following additional repository:

```
https://downloads.immortalwrt.org/snapshots/packages/aarch64_cortex-a53/packages/packages.adb
```

The matching repository file is preserved at `configs/customfeeds.list`.

## Local modifications reported

At the time of the audit, `git status --short` reported:

- Modified: `package/system/apk/files/customfeeds.list`
- Untracked: `package/base-files/files/etc/init.d/rootfs-expand`
- Untracked: `package/base-files/files/etc/rc.d/`
- Untracked: `package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch`

The DRAM patch and root expansion script are preserved elsewhere in this repository under the documented `patches/` and `files/` paths. The startup symlink is represented in Git as a symbolic link at `files/etc/rc.d/S99rootfs-expand`, targeting `../init.d/rootfs-expand`.

## Build artifacts observed locally

Directory: `bin/targets/sunxi/cortexa53/`

- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz`
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-initramfs-kernel.bin`
- `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e.manifest`
- `sha256sums`
- `config.buildinfo`
- `feeds.buildinfo`
- `version.buildinfo`

The developer reported that `sha256sum -c sha256sums` passed for all listed artifacts. The compressed SD-card image was approximately 36 MiB and the initramfs kernel approximately 25 MiB in that build. These are observed sizes, not fixed specifications.

The image was flashed and booted; Ethernet and Wi-Fi were confirmed working by the developer. Automatic root filesystem expansion still requires explicit on-device verification.

## Reproducibility limitations

- The complete ImmortalWrt source tree is not mirrored in this project repository.
- The main source commit and two feed revisions are known, but routing, telephony and video feed revisions were not captured as resolved revisions.
- The local working tree had uncommitted changes at audit time.
- A clean-room build from this repository has not been demonstrated.
- Firmware binaries and build metadata are not yet archived in this repository.

Use the recorded upstream commit, feed revisions, committed configuration and board-specific patches when reconstructing the build. Verify all unknown feed state rather than guessing.
