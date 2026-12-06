# Radxa Cubie A5E — 1 GB DRAM timing

## Purpose and reported test status

This document records the final DRAM timing values supplied by the developer for the Radxa Cubie A5E 1 GB board. The developer reported that these values booted the board during testing.

## Final reported boot-tested values

| Parameter | Value |
|---|---:|
| TPR6 | `0x3a000000` |
| TPR10 | `0x882f3333` |
| TPR11 | `0xe6e6e2e3` |
| TPR12 | `0x38383031` |

These values are board-specific project data. Do not assume they are suitable for another RAM capacity, memory chip, board revision or Cubie model.

## Archived patch

The exact patch is committed at:

```
patches/uboot/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch
```

Its original local source-tree path was:

```
package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch
```

The patch changes the four TPR values in `configs/radxa-cubie-a5e_defconfig`. It also preserves the surrounding values shown in the patch, including TPR0, TPR1, ODT and board configuration options.

## Other U-Boot changes in this repository

- `patches/uboot/010-05-configs-radxa-cubie-a5e-enable-the-gmac1-controller.patch`
- `patches/uboot/011-02-arm64-dts-allwinner-a527-cubie-a5e-enable-second-ethernet.patch`

See [BUILD_PROVENANCE.md](BUILD_PROVENANCE.md) for the source commit and build context.

## Build evidence

The developer reported that:
- The generated U-Boot configuration contained the four final values.
- `make package/boot/uboot-sunxi/compile V=s -j2` completed.
- The final firmware booted on the target board.

The report of successful board boot is not equivalent to a full DRAM stress or memory-integrity test. No complete memory-test report is archived here.

## Safe reproduction checklist

1. Check out the recorded ImmortalWrt source revision.
2. Confirm the U-Boot patch applies cleanly to that source.
3. Inspect the resulting board defconfig and generated configuration.
4. Build the U-Boot package.
5. Verify all four values in the generated configuration.
6. Test on the actual 1 GB Cubie A5E and retain serial logs.
7. If possible, run a memory test and record its method and result.

Incorrect DRAM timings can prevent boot or cause unstable memory operation. Keep a known-good bootloader and recovery method. Never apply these values blindly to a different hardware variant.
