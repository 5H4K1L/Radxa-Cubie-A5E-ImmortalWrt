# Root filesystem and storage expansion

## Intended layout

The project requirement for the Cubie A5E image was:
- Initial root filesystem partition: 1024 MB.
- Filesystem: EXT4.
- On first boot, expand the root partition/filesystem to use the remaining available SD-card space.
- Include tools needed for partition and filesystem resizing.

The automatic expansion behavior must be verified on the actual board and SD card. Inclusion of packages or an init script is not sufficient evidence that resizing succeeded.

## Packages confirmed in final manifest

The final firmware manifest included:

- `block-mount`
- `e2fsprogs`
- `libparted`
- `parted`
- `resize2fs`

Observed versions at build time:
- block-mount: `2026.11.07~5e371ecf-r1`
- e2fsprogs: `1.47.4-r1`
- libparted: `3.8-r1`
- parted: `3.8-r1`
- resize2fs: `1.47.0` was observed on the WSL host; the target package manifest listed `1.47.4-r1`.

## Expansion service

The service source was initially created in the top-level `files/` overlay. A build search did not find it in the expected rootfs path, so it was copied into the base-files package directory.

Final source paths:

```
package/base-files/files/etc/init.d/rootfs-expand
package/base-files/files/etc/rc.d/S99rootfs-expand
```

The startup link points to:

```
../init.d/rootfs-expand
```

The shell syntax check passed:

```sh
sh -n package/base-files/files/etc/init.d/rootfs-expand
```

The final rebuilt rootfs contained the service at:

```
build_dir/target-aarch64_cortex-a53_musl/root-sunxi/etc/init.d/rootfs-expand
build_dir/target-aarch64_cortex-a53_musl/linux-sunxi_cortexa53/base-files/ipkg-aarch64_cortex-a53/base-files/etc/init.d/rootfs-expand
build_dir/target-aarch64_cortex-a53_musl/linux-sunxi_cortexa53/base-files/.pkgdir/base-files/etc/init.d/rootfs-expand
```

The actual service script has not yet been committed to this GitHub repository. It must be copied verbatim from the working checkout.

## On-device verification

After boot, collect:

```sh
lsblk -f
cat /proc/partitions
df -hT
block info
logread | grep -iE 'rootfs-expand|resize|parted'
```

Compare the root partition size before and after expansion, and verify the filesystem reports the expected larger capacity. Preserve the exact SD-card capacity and partition table in the test record.

## Important caution

Partition resizing is destructive if the wrong disk or partition is selected. Review the actual service script carefully before running it manually. Keep a backup of important SD-card data.