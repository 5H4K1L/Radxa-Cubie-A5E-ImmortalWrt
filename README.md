<div align="center">

# Radxa Cubie A5E — ImmortalWrt

**All-in-one ImmortalWrt firmware for the Radxa Cubie A5E (1 GB)**
*Main router + 5 GHz Wi-Fi · LuCI + Vantage · Tailscale · AdGuard Home · SQM/cake*

[![Latest release](https://img.shields.io/github/v/release/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt?style=flat-square&color=C8EC2E&labelColor=1a1a1a)](https://github.com/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt/build.yml?style=flat-square&color=C8EC2E&labelColor=1a1a1a&label=build)](https://github.com/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt/actions)
[![Target](https://img.shields.io/badge/target-sunxi%2Fcortexa53-C8EC2E?style=flat-square&labelColor=1a1a1a)](#hardware)
[![RAM](https://img.shields.io/badge/RAM-1%20GB-C8EC2E?style=flat-square&labelColor=1a1a1a)](#the-1-gb-dram-timing)
[![Wi-Fi](https://img.shields.io/badge/Wi--Fi-5%20GHz%20VHT80-C8EC2E?style=flat-square&labelColor=1a1a1a)](#wi-fi)

[**⬇ Download the latest image**](https://github.com/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt/releases/latest)

</div>

---

## Overview

Custom [ImmortalWrt](https://immortalwrt.org) builds for the
**Radxa Cubie A5E** single-board computer, based on the `sunxi/cortexa53`
target and the `radxa_cubie-a5e` device profile.

ImmortalWrt ships the **AIC8800 Wi-Fi driver natively**, so unlike the
wired-only [OpenWrt sibling build](https://github.com/5H4K1L/Radxa-Cubie-A5E-OpenWrt),
this image runs the board as a **complete main router**: it dials PPPoE,
broadcasts its own 5 GHz Wi-Fi, filters DNS, shapes traffic and stays
reachable over Tailscale. Everything is baked into the image — flash it,
restore your config backup, set a Wi-Fi password, and it is ready.
No post-flash package hunting.

> **Status:** the `v2026.12.18-tailscale` release was flashed and
> boot-tested on real hardware, with working 5 GHz Wi-Fi. A new
> all-features build (everything below) is being prepared; it has not
> been hardware-tested yet.

## Highlights

| | |
|---|---|
| 📶 **Wi-Fi included** | Onboard AIC8800, 5 GHz, VHT80, AP on by default — SSID `ImmortalWrt` |
| 🖥️ **LuCI + Vantage** | Dark, modern admin UI ([luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage), GPL-3.0) with its signed update feed included |
| 🔐 **Tailscale** | Reach the router from anywhere, even behind CGNAT — device-based firewall zone preconfigured |
| 🛡️ **AdGuard Home** | Network-wide ad/tracker blocking on DNS port 53, one click from LuCI *Services* |
| 🚦 **SQM / cake** | Bufferbloat control pre-enabled (83/84 Mbps), kernel modules baked in |
| ☁️ **Cloudflare Tunnel** | `cloudflared` + LuCI app ready for your own token |
| 📊 **Monitoring** | vnStat + nlbwmon bandwidth accounting, collectd statistics graphs, watchcat auto-recovery |
| 🧠 **zram** | 256 MB compressed swap in RAM — kind to the 1 GB board and the SD card |
| 🧰 **Tools included** | tcpdump, iperf3, speedtest-go, dig, mtr, tmux, TCP BBR, htop/btop, rsync, SFTP |

## Hardware

| | Radxa Cubie A5E (this build) |
|---|---|
| SoC | Allwinner A527, octa-core Cortex-A55 |
| RAM | **1 GB** (custom DRAM timing, see below) |
| Storage | microSD — ext4 + squashfs images, 512 MB rootfs partition |
| Ethernet | 2 × Gigabit (`eth0` LAN, `eth1` WAN) |
| Wi-Fi | AIC8800 — 5 GHz only, VHT80 (80 MHz max, no 160 MHz) |

## Wi-Fi

The onboard radio comes up on first boot as an access point:

| Setting | Default |
|---|---|
| SSID | `ImmortalWrt` |
| Band / width | 5 GHz, VHT80 (channel 149) |
| Password | **None — set one immediately** in LuCI → *Network → Wireless* |

Known limits of this chip/driver: **80 MHz is the maximum channel width**
(no 160 MHz), only the 5 GHz radio works, and multiple SSIDs (VAP) on it
do not. One SSID, done well.

> Build note: current ImmortalWrt master mac80211 (backports 7.2, subsys
> patch 606) changed the cfg80211 key API, so the build injects
> `patches/aic8800/091-fix-key-type-enum.patch` into the in-tree aic8800
> package. Without it the driver fails to compile.

## Download, flash & update

Two images are built (sunxi has no separate `*-sysupgrade` file — the
sdcard image itself is what sysupgrade flashes):

| Image | Use |
|---|---|
| `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-ext4-sdcard.img.gz` | **First install / recovery** — write to microSD |
| `immortalwrt-sunxi-cortexa53-radxa_cubie-a5e-squashfs-sdcard.img.gz` | **Update** — LuCI *System → Backup / Flash Firmware*, keep settings |

**First install**

1. Grab the ext4 image from the
   [**latest release**](https://github.com/5H4K1L/Radxa-Cubie-A5E-ImmortalWrt/releases/latest)
   and verify it against the published SHA256.
2. Write it to a microSD card (e.g. with balenaEtcher, Rufus or `dd`).
3. Boot the board, then restore your config backup — personal settings
   (PPPoE credentials, root/Wi-Fi passwords, Tailscale identity, tunnel token) are **never** baked into the image.
4. Optional on ext4: resize the rootfs partition to fill the card
   (`parted` + `resize2fs` are included).

**Updating (sysupgrade)**

Once running, update without removing the SD card: download the
**squashfs** image from a newer release and flash it in LuCI
*System → Backup / Flash Firmware* with **Keep settings** checked
(or `sysupgrade <image>` over SSH). Settings survive; packages you
installed yourself afterwards do not — everything in the table above
is baked in, so normally nothing needs reinstalling.

**Switching from ext4 to squashfs (one time)**

Back up your config first (LuCI *System → Backup / Flash Firmware →
Generate archive*). Then either write the squashfs image to the SD
card once and restore the backup, or sysupgrade to it with
Keep settings. After that one switch, every update is a plain
sysupgrade. Squashfs also gives you a working factory reset; the
512 MB rootfs partition holds the system plus a writable overlay,
so no rootfs resizing is needed.

## Network defaults

First boot configures the board as a main router:

| Interface | Port | Default |
|---|---|---|
| WAN | `eth1` | DHCP client (switch to PPPoE in LuCI if your ISP needs it) |
| LAN | `eth0` (`br-lan`) | `192.168.11.1/24`, DHCP with gateway/DNS = router |
| Wi-Fi | `radio0` | AP on `br-lan`, SSID `ImmortalWrt`, 5 GHz VHT80 ch 149 |
| DNS | — | AdGuard Home pre-configured on `53` (plain upstream `1.1.1.1`/`8.8.8.8`), dnsmasq on `5353`, DHCP fallback DNS `1.1.1.1`/`8.8.8.8` |
| IPv6 | LAN | RA/DHCPv6 off by default |
| Tailscale | `tailscale0` | Device-based firewall zone, ready after `tailscale up` |

> **DNS works out of the box:** AdGuard Home ships pre-configured
> (DNS on `53`, plain upstream `1.1.1.1` / `8.8.8.8`, dnsmasq on
> `5353` for DHCP/`.lan`) — no setup wizard on first boot, so a second
> router or LAN client gets working internet as soon as PPPoE/WAN is
> up. DHCP also hands out `1.1.1.1` / `8.8.8.8` as fallback DNS, so
> name resolution still works if AdGuard is stopped (some clients may
> use the fallback directly and bypass filtering). No AdGuard admin
> user is baked in — open `http://192.168.11.1:1234` after flashing
> and set an admin username/password right away.

> ⚠️ **First-boot checklist:** set a root password, set a Wi-Fi password,
> and review the WAN-side SSH/LuCI allow rules
> (`Allow-SSH-from-WAN` / `Allow-LuCI-from-WAN`) before plugging `eth1`
> into an untrusted network or the open internet.

## What's baked in

Everything below is in the image; no package install needed after
flashing. Kernel modules are baked in on purpose — a custom build has
no matching kmod feed, so they cannot be installed later.

<details>
<summary><b>Full package list</b></summary>

- **Admin UI:** LuCI (SSL), Vantage theme + app, firewall, package manager,
  statistics, ttyd terminal, Cloudflare Tunnel and SQM apps,
  AdGuard Home shortcut under *Services*
- **Wi-Fi:** `kmod-aic8800-sdio` + firmware, `wpad-openssl`, `iw`/`iwinfo`
- **Core network:** dnsmasq, firewall4, PPPoE (`ppp-mod-pppoe`)
- **VPN / tunnel / DNS:** Tailscale + `kmod-tun`, AdGuard Home, cloudflared
- **QoS:** SQM scripts, `kmod-sched-cake`, `kmod-ifb`
- **Accounting & recovery:** vnstat2, nlbwmon, watchcat
- **Monitoring:** collectd (cpu/interface/load/memory/network) + rrdtool
- **Network tools:** tcpdump, iperf3, speedtest-go, ethtool, curl,
  wget-ssl, rsync, OpenSSH SFTP server, bind-dig, mtr, tmux, `kmod-tcp-bbr`
- **Utilities:** nano, htop, btop, openssl-util, usbutils
- **Storage:** block-mount, e2fsprogs, resize2fs, parted, losetup
- **Memory:** `kmod-zram` + `zram-swap` (256 MB), RAM tmpfs tuning
  (`/tmp` capped at 256 MB, `/var/log` 64 MB)

First-boot defaults are baked in too (`files/etc/uci-defaults/`):
Wi-Fi AP on, SQM enabled, AdGuard/dnsmasq port split, DHCP gateway/DNS
options, IPv6 RA off, LuCI AdGuard shortcut and tmpfs tuning — so a
reflash does not mean redoing the setup by hand.

</details>

> **Note:** do not run a full package upgrade on this custom build —
> kernel/base packages will not match the public feed. Install individual
> userland packages instead.

## The 1 GB DRAM timing

The 1 GB variant needs board-specific DRAM timing in U-Boot, boot-tested
on the 1 GB board:

```text
TPR6  = 0x3a000000
TPR10 = 0x882f3333
TPR11 = 0xe6e6e2e3
TPR12 = 0x38383031
```

The build injects these values and **verifies all four** in the built
U-Boot before publishing a release. Do not apply them to other RAM
variants without testing.

## Building it yourself

Builds run on GitHub Actions — fork the repo and run the workflow, or
trigger it manually from the *Actions* tab:

| Workflow | What it does |
|---|---|
| [`build.yml`](.github/workflows/build.yml) | Clones ImmortalWrt, injects the DRAM timing, applies [`configs/cubie-a5e.config`](configs/cubie-a5e.config) and the [`files/`](files) overlay, builds the ext4 + squashfs images and publishes a release |

```text
configs/            package selection (cubie-a5e.config)
files/              rootfs overlay — first-boot defaults, SQM config,
                    AdGuard shortcut, Vantage feed key, tmpfs tuning
patches/uboot/      1 GB DRAM timing patch
.github/workflows/  build workflow
FEATURES.md         feature checklist for the all-features build
```

## Related projects

- [**Radxa-Cubie-A5E-OpenWrt**](https://github.com/5H4K1L/Radxa-Cubie-A5E-OpenWrt)
  — wired-only OpenWrt SNAPSHOT build for the same board
- [**Kali-Cubie-A5E**](https://github.com/5H4K1L/Kali-Cubie-A5E)
  — headless Kali Linux CLI (arm64) SD-card image for the Cubie A5E

## Credits & license

- [ImmortalWrt](https://immortalwrt.org) / [OpenWrt](https://openwrt.org),
  U-Boot and TF-A retain their respective licenses.
- LuCI Vantage theme/app by
  [anothaDev](https://github.com/anothaDev/luci-theme-vantage) (GPL-3.0).

Use at your own risk — this is a personal build for one specific board
variant, shared as-is.

<div align="center">


</div>
