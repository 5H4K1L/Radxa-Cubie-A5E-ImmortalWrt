# Root filesystem and storage expansion

## Intended behavior

The project requirement for the Cubie A5E image was:
- Initial root partition: 1024 MB.
- Filesystem: EXT4.
- Expand the root partition and filesystem to use the remaining SD-card capacity during first boot.
- Include the partition and filesystem utilities required by the service.

## Packages in the final manifest

The December 6, 2026 manifest included:
- `block-mount`
- `e2fsprogs`
- `libparted`
- `parted`
- `resize2fs`

The target manifest listed e2fsprogs `1.47.4-r1`, libparted `3.8-r1`, parted `3.8-r1`, and resize2fs as part of the e2fsprogs package set. Versions are build-time observations, not permanent requirements.

## Committed implementation

The repository contains:
- `files/etc/init.d/rootfs-expand`
- `files/etc/rc.d/S99rootfs-expand`

The startup entry is a Git symbolic link whose target is `../init.d/rootfs-expand`. The service is configured to run at start priority 99.

The service:
1. Avoids repeating work when its completion marker exists.
2. Uses the OpenWrt boot-device helpers to identify the boot disk and partition 2.
3. Checks that the mounted root filesystem is EXT4 and resolves to the expected root partition.
4. Expands partition 2 with `parted`.
5. Records a pending marker and reboots so the filesystem can be resized on the next boot.
6. Runs `resize2fs`, then records completion.

This describes the committed script's intended control flow; it is not proof that every device layout or boot path is handled correctly.

## Verification status

The script passed a shell syntax check with `sh -n`, and the service was found in the rebuilt root filesystem. The developer confirmed the firmware booted, but did not complete an on-device storage expansion test.

**Status: implementation included; hardware behavior unverified.**

Do not mark this feature complete until a test on the target board confirms:
- The service identifies the correct boot disk and root partition.
- The partition grows to the intended end of the SD card.
- EXT4 grows successfully after reboot.
- The resulting root filesystem reports the expected capacity.
- The completion marker prevents repeated resizing.

## Suggested on-device evidence

When the board is available, collect:

```sh
lsblk -f
cat /proc/partitions
df -hT
block info
logread | grep -iE 'rootfs-expand|resize2fs|parted'
```

If `lsblk` is unavailable, `cat /proc/partitions` remains a useful fallback. Preserve the SD-card capacity, partition table and complete relevant log output in the test record.

## Safety

Partition resizing can damage data if the wrong disk or partition is selected. Review the service against the actual board's partition layout before running it manually. Keep a backup of important SD-card data.
