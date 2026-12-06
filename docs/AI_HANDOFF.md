# AI agent handoff — Cubie A5E ImmortalWrt

This file is intended for an AI coding agent or a new maintainer continuing the project.

## Mission

Maintain and improve the ImmortalWrt build for the **Radxa Cubie A5E 1 GB** without regressing its bootloader, DRAM initialization, SDIO Wi-Fi, Ethernet, or storage layout.

## Read first

1. `README.md`
2. `docs/BUILD_GUIDE.md`
3. `docs/DRAM_TIMING.md`
4. `docs/WIFI.md`
5. `docs/STORAGE_EXPANSION.md`
6. `docs/DEVELOPMENT_HISTORY.md`

## Known-good facts from developer testing

- Board: Radxa Cubie A5E, 1 GB RAM.
- Target: `sunxi/cortexa53`.
- Device profile: `radxa_cubie-a5e`.
- U-Boot source version observed: `2026.04`.
- Kernel package version observed: `6.18.60`.
- Full build parallelism selected by developer: `make -j4`, on a machine with about 2 GB RAM.
- Final reported DRAM values:
  - TPR6 = `0x3a000000`
  - TPR10 = `0x882f3333`
  - TPR11 = `0xe6e6e2e3`
  - TPR12 = `0x38383031`
- Wi-Fi packages in final manifest: `kmod-aic8800-sdio`, `aic8800-sdio-firmware`, `wpad-openssl`.
- Developer confirmed final firmware booted and Wi-Fi worked.
- Storage goal: 1024 MB initial EXT4 root partition with first-boot expansion.
- Final build checksum verification passed.

## Rules for safe changes

1. Never guess DRAM register values, GPIOs, pinmux, regulator polarity, SDIO timing, or device-tree properties.
2. Before editing, inspect the exact current source and patch context.
3. Preserve the four boot-tested DRAM values unless the developer explicitly authorizes a change and hardware testing is planned.
4. Do not claim a driver works merely because its package appears in the manifest. Check boot logs and actual radio operation.
5. Do not claim root expansion works merely because `parted` and `resize2fs` are installed. Verify partition and filesystem sizes on the board.
6. Keep build artifacts and source patches clearly separated.
7. Record every board-specific change with its rationale, exact file path, upstream base revision, test method and result.
8. Do not invent missing history. Mark unknowns as unknown and ask for the actual source or logs.
9. Use low parallelism appropriate to the host's memory. The user has requested `-j4` as the current full-build setting.
10. Avoid destructive SD-card commands unless the target device has been positively identified.

## Required repository files still to import from the WSL checkout

- Complete `.config`.
- U-Boot DRAM patch:
  `package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch`.
- Wi-Fi device-tree patch:
  `target/linux/sunxi/patches-6.18/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch`.
- AP setup:
  `files/etc/uci-defaults/99-wireless-ap`.
- Root expansion init script and startup symlink.
- Any other modified source files and patch series.
- Build manifest and checksums for each published release.
- Exact source/feed revisions and build logs.

## How to make the repository reproducible

A maintainer should be able to clone the exact ImmortalWrt base revision, apply the committed patch series, use the committed configuration, build with the documented commands, and compare the resulting device profile and package manifest.

Until the original modified source files and revision metadata are committed, this repository is a documentation record and not yet a complete standalone build tree.