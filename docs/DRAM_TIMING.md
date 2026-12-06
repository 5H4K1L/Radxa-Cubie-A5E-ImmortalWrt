# Radxa Cubie A5E — 1 GB DRAM timing fix

## Purpose

This document preserves the final DRAM timing values supplied by the developer for the Radxa Cubie A5E 1 GB board. The developer explicitly reported that these four timing values had booted the board during testing and requested that the A5E DRAM timing patch be updated to use them.

## Final boot-tested values

| Parameter | Value |
|---|---:|
| TPR6 | `0x3a000000` |
| TPR10 | `0x882f3333` |
| TPR11 | `0xe6e6e2e3` |
| TPR12 | `0x38383031` |

These values are board-specific project data. Do not assume they are suitable for other RAM capacities, memory chips, board revisions or Cubie models.

## Patch location

The patch edited during the work was:

```
package/boot/uboot-sunxi/patches/010-06-configs-radxa-cubie-a5e-use-1gb-dram.patch
```

The developer reported removing the old TPR2 entry and replacing the previous TPR6, TPR10, TPR11 and TPR12 values with the four values above.

**Important:** This repository currently records the patch path and final values, but does not yet contain the actual patch file. Copy the exact patch from the working source checkout into this repository. Do not recreate the patch by guessing surrounding U-Boot context.

## Other U-Boot configuration details observed

The board configuration was reported to enable:

- `CONFIG_MACH_SUN55I_A523`
- `CONFIG_MMC_SUNXI_SLOT_EXTRA=2`
- `CONFIG_R_I2C_ENABLE=y`

Additional values observed in the patch discussion:

- TPR0 = `0x80808080`
- TPR1 = `0x06060606`
- ODT = `0x84848484`

The exact meaning and hardware relationship of each register value should be checked against the relevant U-Boot DRAM initialization source before changing them.

## Build evidence recorded

A U-Boot package build completed successfully:

```sh
make package/boot/uboot-sunxi/compile V=s -j2
```

Observed build artifacts included:
- `u-boot-sunxi-with-spl.bin`
- `u-boot-sunxi-with-spl.fit.itb`
- `u-boot.bin`
- SPL binary

The final December 6 work notes recorded successful U-Boot compilation and confirmed the four values in the generated U-Boot `.config`. Artifact sizes varied between build runs, so they are not treated as fixed requirements.

## Reproduction checklist

1. Obtain the exact project U-Boot patch from the source checkout.
2. Confirm it applies cleanly to the recorded U-Boot source revision.
3. Inspect the resulting board configuration and generated DRAM configuration.
4. Build the U-Boot package.
5. Verify the generated configuration contains all four final values.
6. Test boot on the actual 1 GB Cubie A5E hardware.
7. Record serial console output, board revision and memory test results.

## Safety

Incorrect DRAM timings can prevent a board from booting or cause unstable memory operation. Keep a known-good bootloader and recovery method. Never copy these values blindly to a different RAM configuration.