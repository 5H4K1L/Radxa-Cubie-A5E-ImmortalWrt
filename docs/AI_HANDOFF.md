# AI agent handoff — Cubie A5E ImmortalWrt

## Mission

Maintain the ImmortalWrt project for the **Radxa Cubie A5E 1 GB** without regressing boot, DRAM initialization, Ethernet, SDIO Wi-Fi or storage layout.

## Read first

1. `README.md`
2. `docs/BUILD_PROVENANCE.md`
3. `docs/BUILD_GUIDE.md`
4. `docs/DRAM_TIMING.md`
5. `docs/WIFI.md`
6. `docs/STORAGE_EXPANSION.md`
7. `docs/DEVELOPMENT_HISTORY.md`

## Known build facts

- Target: `sunxi/cortexa53`
- Profile: `radxa_cubie-a5e`
- Main source commit: `73bc086a62f951d96e5d7404f04c4d73e141cad2`
- U-Boot observed: `2026.04`
- Kernel observed: `6.18.60`
- GCC observed: `14.4.0`
- Full build parallelism selected: `make -j4`, on a host with approximately 2 GB RAM
- Final version string: `r0-73bc086`

## Board-specific changes archived here

- `patches/uboot/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch`
- `patches/uboot/010-05-configs-radxa-cubie-a5e-enable-the-gmac1-controller.patch`
- `patches/uboot/011-02-arm64-dts-allwinner-a527-cubie-a5e-enable-second-ethernet.patch`
- `patches/linux/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch`
- `files/etc/uci-defaults/99-wireless-ap`
- `files/etc/init.d/rootfs-expand`
- `files/etc/rc.d/S99rootfs-expand` (symlink to `../init.d/rootfs-expand`)
- `configs/cubie-a5e-build.config`
- `configs/customfeeds.list`

These are preserved project files, but they do not make this repository a complete ImmortalWrt source checkout.

## Developer-reported hardware results

- The final image booted on the Cubie A5E 1 GB.
- Ethernet and Wi-Fi were confirmed working after the final rebuild.
- The four DRAM values below were reported boot-tested:
  - TPR6 = `0x3a000000`
  - TPR10 = `0x882f3333`
  - TPR11 = `0xe6e6e2e3`
  - TPR12 = `0x38383031`

Storage expansion was implemented in the image sources and the service was found in the built rootfs, but **actual partition/filesystem expansion has not been verified on the board**.

## Safety and change-control rules

1. Never guess DRAM values, GPIOs, pinmux, regulator polarity, SDIO timing or device-tree properties.
2. Inspect exact source and patch context before editing.
3. Preserve the four reported boot-tested DRAM values unless the developer explicitly authorizes a change and hardware testing is planned.
4. Do not infer hardware operation from package presence alone.
5. Do not claim storage expansion works until partition and filesystem sizes are verified on the actual board.
6. Keep upstream source, local patches, configuration, build artifacts and test evidence distinct.
7. Record each board-specific change, rationale, source path and test result.
8. Mark unknown feed revisions and missing logs as unknown; never invent them.
9. Avoid destructive SD-card commands unless the target device has been positively identified.

## Reproducibility status

The repository contains the full saved configuration, captured build metadata, project patches and custom scripts. It does not contain a full ImmortalWrt source mirror or the firmware binaries. No clean-room rebuild from this repository has been demonstrated. Consult [BUILD_PROVENANCE.md](BUILD_PROVENANCE.md) before attempting a reconstruction.
