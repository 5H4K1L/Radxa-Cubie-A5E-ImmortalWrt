# Radxa Cubie A5E — ImmortalWrt

A hardware-focused ImmortalWrt build project for the **Radxa Cubie A5E (1 GB RAM)**. This repository preserves the board-specific patches, configuration, build records and development notes for the December 6, 2026 build.

> **Scope:** This is a project record and patch/configuration archive, not a complete mirror of the ImmortalWrt source tree. A clean-room rebuild from this repository has not yet been demonstrated.

## Project status

The developer built and booted a custom image on the Radxa Cubie A5E 1 GB board and confirmed Ethernet and onboard Wi-Fi operation.

- Target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`
- Main source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`
- Kernel observed: `6.18.60`
- U-Boot source version observed: `2026.04`
- AArch64 musl GCC observed: `14.4.0`
- Build host: Ubuntu under WSL; approximately 2 GB RAM
- Full build command selected: `make -j4`

## Repository contents

- `configs/cubie-a5e-build.config` — complete saved build configuration (`.config`)
- `configs/customfeeds.list` — custom APK repository entry
- `patches/uboot/` — 1 GB DRAM, GMAC1 and second-Ethernet U-Boot patches
- `patches/linux/` — AIC8800D80 Wi-Fi SDIO device-tree patch
- `files/etc/uci-defaults/99-wireless-ap` — default Wi-Fi AP setup
- `files/etc/init.d/rootfs-expand` and `files/etc/rc.d/S99rootfs-expand` — root expansion service and startup symlink
- `build/2026-12-06/` — manifest, checksums and generated build metadata
- `docs/` — build, hardware, provenance and handoff documentation

## Important DRAM values

The developer reported these values as boot-tested on the 1 GB board:

- TPR6 = `0x3a000000`
- TPR10 = `0x882f3333`
- TPR11 = `0xe6e6e2e3`
- TPR12 = `0x38383031`

See [DRAM timing](docs/DRAM_TIMING.md). Do not apply them to other board or RAM variants without testing.

## December 6, 2026 build

Version string: `r0-73bc086`.

The SD-card image, initramfs image, manifest, build configuration, feed metadata, version and SHA-256 list were generated. The developer reported that `sha256sum -c sha256sums` passed locally. The image was booted and Ethernet/Wi-Fi were confirmed working.

The image binaries themselves are not stored in this repository. The checksum list is preserved as build metadata; without the binaries, GitHub cannot independently re-check those image hashes.

Automatic root filesystem expansion is included in the build sources, but **has not been verified on the physical board**.

## Documentation

- [Build guide](docs/BUILD_GUIDE.md)
- [Build provenance](docs/BUILD_PROVENANCE.md)
- [DRAM timing](docs/DRAM_TIMING.md)
- [Wi-Fi](docs/WIFI.md)
- [Storage expansion](docs/STORAGE_EXPANSION.md)
- [Development history](docs/DEVELOPMENT_HISTORY.md)
- [AI handoff](docs/AI_HANDOFF.md)

## License

ImmortalWrt and upstream components retain their respective licenses. A project-level license for original documentation and modifications has not yet been selected.
