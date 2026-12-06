# Wi-Fi support — Radxa Cubie A5E

## Hardware and driver

The project uses the onboard AIC8800D80 Wi-Fi device connected over SDIO/MMC1. The December 6, 2026 build manifest listed:

- `aic8800-sdio-firmware - 2026.03.10~89f865b8-r5`
- `kmod-aic8800-sdio - 6.18.60.2026.03.10~89f865b8-r5`
- `wpad-openssl - 2026.08.07~831364bf-r7`

These are observed package versions from that build and may change with feed updates.

## Device-tree patch

The patch is archived at:

```
patches/linux/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch
```

Its original local source-tree path was:

```
target/linux/sunxi/patches-6.18/701-Add-wifi-mmc1-to-Radxa-Cubie-A5E.patch
```

The patch adds the Wi-Fi regulator and MMC1 SDIO node, including the board-specific PL7 enable GPIO and a 35 MHz maximum SDIO frequency. Inspect the patch itself before changing hardware properties; do not infer compatibility with another board revision.

## Default access point

The setup script is archived at:

```
files/etc/uci-defaults/99-wireless-ap
```

It configures:
- SSID: `ImmortalWrt`
- WPA2-PSK encryption (`psk2`)
- Key: `12345678`
- Radio band: 2.4 GHz
- Channel: automatic
- HT mode: HT20

**Security note:** the committed script contains a simple default password. Change it before deploying the image in an environment where unauthorized access is a concern.

## Validation history

The developer initially reported an SSID visibility problem during troubleshooting, then explicitly corrected the report: the rebuilt firmware booted and Wi-Fi worked. The final reported state is therefore **Wi-Fi working on the tested board**.

Package presence alone is not proof of radio operation; the developer's on-device confirmation is the evidence recorded here.

## Debugging commands

Run on the board's local shell or over SSH:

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
5. Confirm the AP interface is enabled and clients can connect.
6. Check regulatory domain and channel support.
