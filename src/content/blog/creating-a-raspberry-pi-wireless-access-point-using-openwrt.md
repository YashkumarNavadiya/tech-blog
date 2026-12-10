---
title: Creating A Raspberry Pi Wireless Access Point Using Openwrt
description: Before flashing an image, verify your hardware compatibility. The Raspberry
  Pi 3 Model B and later have functional onboard WiFi (BCM43455A1). However, Open
pubDate: '2026-12-09'
author: Yash
tags:
- creating
- raspberry
- wireless
- access
slug: creating-a-raspberry-pi-wireless-access-point-using-openwrt
---

### Hardware Reality Check

Before flashing an image, verify your hardware compatibility. The Raspberry Pi 3 Model B and later have functional onboard WiFi (BCM43455A1). However, OpenWrt support for this chip is inconsistent across releases. For production use, a USB WiFi adapter with `kmod-brcmfmac` or `rtl88x2bu` drivers is often more stable than the Pi 4/5 onboard chip on older kernels.

If using a Pi 4 or 5, ensure you have a high-quality power supply (3A+). The onboard WiFi controller draws significant current; undervoltage resets the radio and drops clients immediately. Do not rely on a generic USB-C charger from an e-commerce site unless it is rated for Raspberry Pi Power Delivery specs.

### Image Selection and Flashing

Do not use the official Raspberry Pi OS image. Use `openwrt-armv7-emulated` or `openwrt-arm64-generic` depending on your Pi model (Pi 3/Zero = armv7, Pi 4/5 = arm64). Download the `.img.gz` from the OpenWrt downloads page.

1.  **Flash**: Use `balenaEtcher` or `Raspberry Pi Imager`.
2.  **Boot**: Connect via HDMI and USB keyboard/mouse for initial setup, OR connect via serial console if you plan to headless deploy. Serial is mandatory for production.

### First Boot Configuration

Upon first boot, the default OpenWrt image often sets up a router mode (WAN + LAN). For an Access Point only, we need to disable WAN functionality and bridge the Ethernet port to the WiFi interface.

Log in via SSH:
```bash
ssh root@<your-pi-ip>
```
(If you haven't set a password, it defaults to `root` with no password on many images, or use your custom setup).

### Network Architecture

We will configure the Pi as a transparent bridge. The Ethernet port (`eth0`) becomes the LAN interface for client devices. The WiFi radio creates the wireless network. We do not need NAT if this is strictly an AP extending an existing subnet. If you want isolation, keep the default firewall zones but ensure the WAN zone is unused or blocked.

Edit `/etc/config/network` to define `lan` and `wan`. For a pure AP, we often merge these into one logical interface or use `bridge` commands. However, OpenWrt's UCI system handles this cleanly.

To set up the WiFi radio as an Access Point:

```bash
uci show wireless
```

This will show existing interfaces. We need to create a new `wifi-iface` section in `/etc/config/wireless`.

Execute the following commands to configure the AP mode, SSID, and security:

```bash
# Create the WiFi interface configuration
uci add wireless wifi-iface
uci set wireless.@wifi-iface[0].device=radio0
uci set wireless.@wifi-iface[0].mode=ap
uci set wireless.@wifi-iface[0].ssid="MyAP"
uci set wireless.@wifi-iface[0].encryption=psk2
uci set wireless.@wifi-iface[0].key='YourSecurePassword123!'
uci set wireless.@wifi-iface[0].network='lan'
uci commit wireless

# If you have a second radio (e.g., Pi 4/5 with dual-band), configure it similarly:
uci add wireless wifi-iface
uci set wireless.@wifi-iface[1].device=radio1
uci set wireless.@wifi-iface[1].mode=ap
uci set wireless.@wifi-iface[1].ssid="MyAP"
uci set wireless.@wifi-iface[1].encryption=psk2
uci set wireless.@wifi-iface[1].key='YourSecurePassword123!'
uci commit wireless

# Ensure the LAN interface is correctly bridged to eth0
uci show network
```

If `eth0` is missing from the network config, add it:
```bash
uci delete network.lan
uci add network lan
uci set network.lan.proto=static
uci set network.lan.ipaddr='<your-lan-ip>'
uci set network.lan.netmask='255.255.255.0'
uci commit network
```

### DHCP and DNS

OpenWrt uses `dnsmasq` for DHCP and DNS. Ensure it is listening on the LAN interface.

Edit `/etc/config/dhcp`:
```bash
uci show dhcp
```

Ensure the `dhcp` section has:
*   `start` (e.g., 100)
*   `limit` (e.g., 500)
*   `domain` (your domain name)

Set up DNS forwarding if you want to resolve local hosts or use a custom resolver:
```bash
uci set dhcp.@dnsmasq[0].servers='<192.168.1.1,8.8.8.8>'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

### Firewall Configuration

The default OpenWrt firewall (`iptables`) separates `lan` and `wan`. For a pure AP, you likely want to allow all traffic on the LAN zone but block WAN access if no internet is needed.

Check `/etc/config/firewall`:
```bash
uci show firewall
```

If using NAT for internet access from clients:
1.  Ensure `zone` `lan` has `input` and `output` set to `ACCEPT`.
2.  Ensure `zone` `wan` is configured correctly if you are routing traffic through the Pi (which we are avoiding).
3.  If using a router upstream, disable NAT on the Pi by setting `nat` in `/etc/config/firewall` to `0` for the LAN zone.

### Failure Modes and Debugging

**1. WiFi Interface Not Detected**
If `iw dev` shows no interfaces after boot:
*   **Onboard WiFi (Pi 4/5):** The BCM43455A1 sometimes fails to load on older kernels. Check `/var/log/messages`. If you see "firmware failed", flash a newer OpenWrt release or use the `kmod-brcmfmac` module.
*   **USB Adapter:** Ensure the adapter is in USB 2.0 mode (black plastic connector) rather than USB 3.0 (blue), as some drivers perform poorly on USB 3.0 power rails. Check `/sys/class/usbfs/` to confirm device enumeration.

**2. High CPU Usage and Packet Loss**
OpenWrt's `kmod-ath10k` or `kmod-brcmfmac` offload is critical for performance. If you see high CPU usage on the Pi:
*   Check if hardware acceleration is disabled in `/etc/config/wireless`.
*   Ensure `hostapd` is configured to use the correct driver (`nl80211`).
*   **Critical:** If using a Pi 4 or 5, disable unused USB ports in `/boot/config.txt` if they are causing power draw instability. Add `dtoverlay=disable-bt` if not needed, and `dtoverlay=dwc2` for specific USB quirks.

**3. DHCP Leases Not Renewing**
If clients lose connectivity after reboot:
*   Verify `/etc/config/dhcp` has `option domain_name_servers`.
*   Check `dnsmasq` logs at `/var/log/messages` for "DHCPv4 lease denied".
*   Ensure the Pi's IP address (`eth0`) is static and does not conflict with the upstream router.

**4. Firmware Updates**
Do not use `opkg update` to upgrade the kernel blindly. It can break WiFi drivers. Instead, flash new images from the downloads page or use `luci-app-firmware-updater` to manage firmware updates safely.

### Optimization Notes

*   **Disable Logging:** For production APs, reduce log verbosity to save I/O. Edit `/etc/config/syslog` and set `facility` to `local0..7` for specific services only.
*   **WPA3 vs WPA2:** If you need WPA3, ensure your OpenWrt version supports it (`kmod-crypto-wpa`). Many older Pi WiFi chips do not support WPA3 Enterprise. Stick to WPA2-PSK for maximum compatibility.
*   **Client Isolation:** If you want to isolate IoT devices from laptops, set `option isolation 1` in the `wifi-iface` section of `/etc/config/wireless`. This prevents clients from seeing each other.

### Final Verification

Reboot the device and verify connectivity:
```bash
ip link show
iw dev wlan0 scan
cat /proc/net/route
```

If you are deploying multiple APs, ensure they have unique MAC addresses or use `macaddr` settings in `/etc/config/wireless` if cloning images. This is a common oversight when setting up clusters.
