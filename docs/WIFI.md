# Wi-Fi support — Radxa Cubie A5E

## Hardware and driver

The project uses the onboard AIC8800D80 Wi-Fi device connected over SDIO. The build configuration and final manifest showed these packages:

- `kmod-aic8800-sdio`
- `aic8800-sdio-firmware`
- `wpad-openssl`

The final manifest from the December 6, 2026 build listed:
- `aic8800-sdio-firmware - 2026.03.10~89f865b8-r5`
- `kmod-aic8800-sdio - 6.18.60.2026.03.10~89f865b8-r5`
- `wpad-openssl - 2026.08.07~831364bf-r7`

These are observed package versions from that build and may change with feed updates.

## Device-tree change

A board-specific patch was referenced during development:

```
target/linux/sunxi/patches-6.18/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch
```

The patch is intended to add/configure the Wi-Fi SDIO connection on MMC1. The actual patch file must be copied from the working checkout into this repository before this documentation can be considered a complete source record.

Do not infer GPIO polarity, regulator names, pin assignments or clock settings from the patch filename. Read and document the actual patch.

## Access point defaults

A Wi-Fi setup script was present in the final build root filesystem:

```
/etc/uci-defaults/99-wireless-ap
```

The source checkout also contained:

```
files/etc/uci-defaults/99-wireless-ap
```

Earlier project notes recorded the intended AP:
- SSID: `ImmortalWrt`
- Password: `12345678`

Confirm these values against the actual script before treating them as the final release defaults. The complete script must be committed from the source tree.

## Validation history

During troubleshooting, the developer initially reported that the SSID was not visible. The subsequent correction from the developer was explicit: the rebuilt firmware booted and Wi-Fi worked fine. Therefore the final reported state is **Wi-Fi working**.

The build manifest proves the packages were included; it does not prove the radio initialized. The developer's on-device confirmation is the evidence for working Wi-Fi.

## Debugging commands

Run these on the board's local shell or over SSH when available:

```sh
iw dev
wifi status
uci show wireless
ip link
dmesg | grep -Ei 'aic8800|aic|wlan|mmc|sdio|firmware'
lsmod | grep -Ei 'aic|cfg80211'
```

Useful checks:
1. Confirm the SDIO device is detected.
2. Confirm the AIC8800 driver loads.
3. Confirm firmware files are found.
4. Confirm a wireless PHY and interface are created.
5. Confirm the AP interface is enabled and hostapd/wpad starts.
6. Check regulatory domain and channel support.

## Required source files to publish

- Exact device-tree patch.
- Exact `99-wireless-ap` script.
- Relevant kernel config fragment.
- Relevant package selection config.
- Any firmware packaging or board-specific driver patches.

Do not substitute a generic AIC8800 configuration for the actual board patch.