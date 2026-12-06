# Build guide — Radxa Cubie A5E

This guide records the build environment and workflow observed during the project. Commands are intended for an Ubuntu/WSL shell.

## 1. Hardware target

- Board: Radxa Cubie A5E
- RAM variant: 1 GB
- Architecture: 64-bit ARM
- ImmortalWrt target: `sunxi/cortexa53`
- Device profile: `radxa_cubie-a5e`

Do not use instructions for a different Cubie board or RAM variant without checking its device tree, DRAM configuration and boot chain.

## 2. Build host observed

- Windows host with Ubuntu running under WSL
- Source directory: `~/immortalwrt-build/immortalwrt`
- AArch64 musl toolchain directory observed:
  `staging_dir/toolchain-aarch64_cortex-a53_gcc-14.4.0_musl/`
- GCC version observed: `14.4.0`
- U-Boot source version observed: `2026.04`
- Linux kernel version observed in package build: `6.18.60`

The exact Ubuntu release and complete host dependency list were not preserved in the available build notes. Record them from the actual build machine before claiming a clean-room reproduction.

## 3. Prepare the source tree

The developer's existing checkout was at:

```sh
cd ~/immortalwrt-build/immortalwrt
```

Before building, preserve the exact source revision and local modifications:

```sh
git rev-parse HEAD
git status --short
git diff --binary > ../cubie-a5e-local-changes.patch
```

Also record feed revisions:

```sh
./scripts/feeds list
```

Do not discard local changes or reset the tree during board-specific work.

## 4. Configure the target

The observed output directory was:

```
bin/targets/sunxi/cortexa53/
```

The generated device-specific artifacts included:

```
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-initramfs-kernel.bin
immortalwrt-sunxi-cortexa53-radxa_cubie-a5e.manifest
sha256sums
```

The exact complete `.config` must be committed to this repository from the working checkout. Do not regenerate it from memory.

## 5. Build

The developer chose a four-job build because the build machine has a 2 GB RAM constraint:

```sh
make -j4
```

This is the chosen command, not a guarantee that every package build will stay below 2 GB RAM. If the system starts swapping heavily or the compiler is killed, reduce parallelism (for example, `make -j2`).

A separate U-Boot package compile was observed to complete with:

```sh
make package/boot/uboot-sunxi/compile V=s -j2
```

## 6. Verify build artifacts

```sh
cd ~/immortalwrt-build/immortalwrt

ls -lh bin/targets/sunxi/cortexa53/

cd bin/targets/sunxi/cortexa53
sha256sum -c sha256sums
```

On the final December 6, 2026 rebuild, all entries in `sha256sums` reported `OK`.

The final image was approximately 36 MiB compressed; the initramfs kernel image approximately 25 MiB. File sizes are observations from that build, not fixed expected sizes.

## 7. Verify custom rootfs expansion service

The final build contained the service at these build paths:

```
build_dir/target-aarch64_cortex-a53_musl/root-sunxi/etc/init.d/rootfs-expand
build_dir/target-aarch64_cortex-a53_musl/linux-sunxi_cortexa53/base-files/ipkg-aarch64_cortex-a53/base-files/etc/init.d/rootfs-expand
build_dir/target-aarch64_cortex-a53_musl/linux-sunxi_cortexa53/base-files/.pkgdir/base-files/etc/init.d/rootfs-expand
```

The source was installed into:

```
package/base-files/files/etc/init.d/rootfs-expand
package/base-files/files/etc/rc.d/S99rootfs-expand
```

The startup symlink points to `../init.d/rootfs-expand`. Shell syntax was checked with `sh -n`.

The actual script must be committed from the source checkout. This guide intentionally does not invent its contents.

## 8. Flash and first boot

Use the generated `*-ext4-sdcard.img.gz` image for the SD-card installation workflow. Verify the checksum before flashing. Select the correct physical SD card carefully; writing an image destroys existing data on the selected card.

After boot, verify:
- Board boots reliably.
- Ethernet link and IP connectivity work.
- Wi-Fi access point is visible and clients can connect.
- Root filesystem size and partition layout are correct.
- Automatic root expansion actually occurred.

A successful boot and valid checksum do not by themselves prove every hardware feature works.

## 9. What must still be added for a clean-room build

- Exact upstream repository URL and commit SHA.
- Exact feeds and feed revisions.
- Complete `.config`.
- All custom U-Boot, kernel and device-tree patches.
- Actual Wi-Fi default configuration script.
- Actual rootfs expansion script.
- Exact package selection diff.
- Host dependency installation command and tested Ubuntu release.
- A fresh build log from a clean checkout.