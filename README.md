# Radxa Cubie A5E — ImmortalWrt

A hardware-focused ImmortalWrt build project for the **Radxa Cubie A5E (1 GB RAM)**.

The purpose of this repository is to preserve the board bring-up work, explain every board-specific change, and make the build understandable and reproducible by humans and AI coding agents.

> **Documentation status:** This repository is being populated from the development history and verified build notes. The documentation records confirmed results separately from items that still need source-level verification. It is not yet a complete mirror of the local ImmortalWrt source checkout.

## Project status

The developer has successfully built and booted a custom ImmortalWrt image on the Radxa Cubie A5E 1 GB board. Ethernet and the onboard Wi-Fi access point were subsequently confirmed working on the final rebuilt image.

Known build target:
- OpenWrt/ImmortalWrt target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`
- Kernel build observed: Linux `6.18.60`
- U-Boot source version observed: `2026.04`
- Build host: Ubuntu under WSL
- Local build directory used: `~/immortalwrt-build/immortalwrt`
- AArch64 musl toolchain observed: GCC `14.4.0`

## Documentation map

| Document | Purpose |
|---|---|
| [Build guide](docs/BUILD_GUIDE.md) | Environment, configuration, build and verification |
| [DRAM timing fix](docs/DRAM_TIMING.md) | Boot-tested 1 GB DRAM timing values and U-Boot patch location |
| [Wi-Fi](docs/WIFI.md) | AIC8800D80 SDIO driver, firmware, device tree and AP |
| [Storage expansion](docs/STORAGE_EXPANSION.md) | 1 GB EXT4 root partition and automatic expansion work |
| [Development history](docs/DEVELOPMENT_HISTORY.md) | Chronological work record and known outcomes |
| [AI handoff](docs/AI_HANDOFF.md) | Instructions for an AI agent continuing this project |

## Important final DRAM values

The four final DRAM timing values supplied by the developer and reported boot-tested on this board are:

- TPR6 = `0x3a000000`
- TPR10 = `0x882f3333`
- TPR11 = `0xe6e6e2e3`
- TPR12 = `0x38383031`

See [DRAM_TIMING.md](docs/DRAM_TIMING.md) for the exact patch path and related configuration notes.

## Build output

The final image observed in the successful December 6, 2026 build was:

`bin/targets/sunxi/cortexa53/immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz`

The corresponding initramfs image and manifest were also generated. SHA-256 verification using the generated `sha256sums` file passed for all listed artifacts.

The image was flashed and booted. The developer confirmed Ethernet and Wi-Fi operation. Automatic storage expansion still requires explicit on-device verification; inclusion of the service and utilities alone is not proof that expansion completed correctly.

## Reproducibility and source completeness

The original local source checkout contains board-specific patches and configuration. Those complete source files are not available to this GitHub publishing session. Therefore this first documentation commit does **not** claim to contain every source-code change or the complete ImmortalWrt source tree.

To make this repository fully reproducible, publish the actual modified source files and patches from the WSL checkout. Do not replace missing source with guessed or reconstructed code. See [AI_HANDOFF.md](docs/AI_HANDOFF.md).

## License

ImmortalWrt and upstream components retain their respective licenses. Add a project-level license only after deciding the license for original project documentation and modifications.