# Build guide — Radxa Cubie A5E

This guide records the December 6, 2026 build workflow and the information preserved in this repository. Commands are for the Ubuntu/WSL shell used by the developer.

## 1. Target and build host

- Board: Radxa Cubie A5E, 1 GB RAM
- Target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`
- Source directory used: `~/immortalwrt-build/immortalwrt`
- Main source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`
- Kernel observed: `6.18.60`
- U-Boot source version observed: `2026.04`
- Toolchain observed: AArch64 musl GCC `14.4.0`
- Host: Windows with Ubuntu under WSL; approximately 2 GB RAM

The exact Ubuntu release and complete host dependency list were not recorded. Do not claim a clean-room reproduction until those are documented and a fresh build is performed.

## 2. Repository contents

This GitHub repository archives the project configuration and known board-specific source changes. It is not a complete ImmortalWrt source mirror.

- Complete saved configuration: `configs/cubie-a5e-build.config`
- Custom APK repository list: `configs/customfeeds.list`
- U-Boot patches: `patches/uboot/`
- Linux Wi-Fi device-tree patch: `patches/linux/`
- AP setup: `files/etc/uci-defaults/99-wireless-ap`
- Root expansion service: `files/etc/init.d/rootfs-expand`
- Startup symlink: `files/etc/rc.d/S99rootfs-expand`

The local source-tree paths from which these files were taken are documented in [BUILD_PROVENANCE.md](BUILD_PROVENANCE.md).

## 3. Source and feeds

The recorded main source is `https://github.com/immortalwrt/immortalwrt.git` at:

```
73bc086a62f951d96e5d7404f04c4d73e141cad2
```

The captured feed metadata records exact revisions for:
- packages: `7a34fbb3596b47fd6d6438263f2d3d578c8f5c7c`
- luci: `6839c87b4da0e8274ab6c0948e688c26447c1547`

Routing, telephony and video were listed in `feeds.conf.default`, but their resolved revisions were not captured. The captured checkout listing showed only `feeds/packages` and `feeds/luci` directories. Do not assume the other feeds were checked out or used.

## 4. Configure and build

Use the archived configuration as the reference configuration. A build environment should check out the exact source commit, initialize feeds at the recorded revisions where possible, restore the configuration and apply the archived board-specific changes. Feed initialization and patch application must be validated against the exact source tree; this repository does not provide an automated build wrapper yet.

The developer selected four parallel jobs for the full build:

```sh
make -j4
```

A U-Boot package compile was also observed to complete with:

```sh
make package/boot/uboot-sunxi/compile V=s -j2
```

On a host with approximately 2 GB RAM, reduce parallelism if memory pressure or compiler termination occurs. The selected `-j4` setting is a recorded choice, not a guarantee of safe memory use in every environment.

## 5. Expected output and checksum verification

Observed output directory:

```
bin/targets/sunxi/cortexa53/
```

Key artifacts:

```
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-initramfs-kernel.bin
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e.manifest
sha256sums
config.buildinfo
feeds.buildinfo
version.buildinfo
```

Verify locally:

```sh
cd ~/immortalwrt-build/immortalwrt/bin/targets/sunxi/cortexa53
sha256sum -c sha256sums
```

The developer reported that all entries passed for the December 6 build. The corresponding image binaries are not archived in this GitHub repository, so the stored checksum list cannot be independently checked against those binaries here.

## 6. First-boot validation

After flashing the correct SD-card image, verify separately:
- Board boots reliably.
- Ethernet interfaces link and pass traffic.
- Wi-Fi radio initializes and the AP is usable by a client.
- Root partition and filesystem sizes match expectations.
- Automatic root expansion actually completes.

Boot success and package presence do not prove all of these behaviors. Root expansion remains unverified on the physical board.

## 7. Reproducibility status and remaining work

Already archived:
- Complete saved `.config`
- Main source commit and captured feed revisions
- Board-specific U-Boot and Linux patches
- AP and root-expansion scripts plus startup symlink
- Manifest, checksums and build metadata

Still needed for a demonstrated reproducible build:
- Exact resolved revisions for any additional feeds actually used
- Exact host OS release and dependency list
- A clean-checkout build procedure/script
- A fresh build log and artifact comparison
- On-device storage expansion test record

Do not fill missing provenance with estimates or reconstructed source.
