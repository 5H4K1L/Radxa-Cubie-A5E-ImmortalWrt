# All-features ImmortalWrt build (Cubie A5E 1GB)

OpenWrt build-এর সব feature ImmortalWrt-তে, Wi-Fi সহ:

- LuCI + Vantage theme/app, firewall/package-manager/statistics/ttyd
- Tailscale (+kmod-tun, device-based firewall zone), AdGuard Home
  (port 53, dnsmasq 5353, LuCI shortcut), cloudflared + LuCI app
- SQM/cake 83/84 enabled, zram 256MB, RAM tmpfs tuning
- vnstat2 + nlbwmon, watchcat, bind-dig/mtr/tmux, kmod-tcp-bbr
- tcpdump/iperf3/speedtest-go/ethtool/curl/wget/rsync/sftp
- nano/htop/btop, collectd statistics, storage tools, rootfs 512MB
- Network: LAN 192.168.11.1/24, WAN eth1, DHCP gateway/DNS
  192.168.11.1, IPv6 RA/DHCPv6 off
- Wi-Fi: AIC8800 native driver, 5GHz, VHT80 (80MHz max, no 160MHz),
  SSID ImmortalWrt on by default — password বসাতে হবে first boot-এ
- ext4 sdcard image only; 1GB DRAM timing U-Boot patch (TPR verified)

Build: GitHub Actions `.github/workflows/build.yml`, seed config
`configs/cubie-a5e.config`. Hardware flash/boot test বাকি।
