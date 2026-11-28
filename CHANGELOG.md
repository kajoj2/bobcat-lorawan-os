<!-- SPDX-License-Identifier: MIT -->
# Changelog

## 1.0.0 (2026-11-28)

First stable release: install from the release page with the README's quick start.

- Panel: an "SSH keys" card to add and remove the public keys that may log in as root, so a gateway flashed from a
  release image (which has no key in it) can be reached over SSH; the setup wizard's last step points to it.
  Keys survive updates, are in backups, and a factory reset removes them.

- Docs: a quick start in the README, install steps on every release page, docs/troubleshooting.md, release file
  names and checksum checks in docs/flashing.md, and AGENTS.md for AI coding agents (installing a gateway, and
  working on the repository).

- Panel: updates straight from the project's GitHub releases (list, "newer" marker, download and install); a Backup
  card (ChirpStack's data and all settings in one file, restore with a restart); a Devices card with each device's
  last uplink and alerts for silent devices (MQTT, Home Assistant problem sensors, ntfy/webhook); Prometheus metrics
  at `/metrics` (and ChirpStack's at `/metrics/chirpstack`); remote access over WireGuard (docs/remote-access.md);
  BLE sensors to MQTT with Home Assistant discovery (BTHome, pvvx/ATC, MiBeacon, Ruuvi; docs/ble.md). ChirpStack's
  device profile repository is imported on the first boot, so devices can be added by vendor and model.

- System: GNU tools and bash instead of busybox; a firewall (nftables) that only lets in SSH, the panel,
  ChirpStack and mDNS (SECURITY.md); half the RAM as zstd compressed swap (zram); `noatime` and a weekly `fstrim`;
  no `pam` and `ext2` distro features. On the eMMC the system partition is read-only and the journal is kept on the
  data partition (survives restarts); the Wi-Fi network moved to `/var/lib/lorawan-wifi` (moved there by itself
  after an update), extra SSH keys go into `/var/lib/lorawan-ssh/authorized_keys` (docs/updates.md). CI checks
  the image's packages for known CVEs (sbom-cve-check) and releases carry the report.

- Home Assistant: the panel's "Home Assistant (MQTT)" card bridges ChirpStack's application events from the gateway's
  local Mosquitto to another broker (Home Assistant's Mosquitto add-on), with a topic prefix, optional TLS and
  optional downlinks back; the gateway's own broker stays on localhost (docs/home-assistant.md). Tested on a board
  with Home Assistant's Mosquitto add-on: a node's uplinks arrive there, a downlink published there reaches ChirpStack.

- Setup wizard from a phone: a gateway without a network (or with the button held 5 s) opens the open setup network
  `bobcat-setup-XXXX`; the wizard (`/setup`, a captive portal) sets Wi-Fi with a fall back when the join fails, the
  community networks and the eMMC install. The button held 15 s is a factory reset. The panel's Wi-Fi SSID and
  signal come from `iw` now. docs/setup.md.

- Fix: the first-boot registration of the gateway in the local ChirpStack (`lorawan-agent-register.service`) could not
  write ChirpStack's SQLite database under `ProtectSystem=strict` and retried forever; it now has
  `ReadWritePaths=/var/lib/chirpstack`. Checked on a board with a real node: join, uplinks, a downlink.

- System updates (A/B with RAUC): U-Boot chooses between `system_a` and `system_b` with a boot counter and falls back
  to the old slot; `lorawan-gateway-bundle` builds a signed update; the panel's "System update" card uploads and
  installs it (ChirpStack login). Keys per builder (`tools/rauc-keys.sh`). docs/updates.md.

- Community networks: `chirpstack-udp-forwarder` 4.3.1 forwards frames to The Things Network or any Semtech UDP
  server next to the local ChirpStack; servers chosen on the panel (card "Community networks", no login yet),
  off by default (docs/forwarding.md).

First version, written before the first board arrived. Builds; not booted yet.

- Machine `bobcat-g285` (Bobcat Miner 300, G285, RK3566) on meta-rockchip, Linux 6.18, U-Boot 2026.01.
- Mainline device tree `rk3566-bobcat-g285.dts`: power tree, eMMC, SD, Ethernet (RMII), SPI1 for the SX1302,
  Wi-Fi/Bluetooth, LEDs, RTC, USB gadget.
- `lorawan-os` distro and `lorawan-gateway-image`: ChirpStack 4.20 (SQLite), Concentratord 4.7.1 with a
  `bobcat_miner300_g285` model, MQTT Forwarder 4.6.1, Mosquitto, Redis.
- First-boot secret generation, key-only SSH, DHCP on Ethernet, hardware watchdog through systemd.
- `kas/qemuarm64.yml`: the image on QEMU with runtime tests (`testimage`) of the gateway stack, run after each
  build; `lorawan-test-access` (QEMU only) lets the test harness log in.
- Build fixes from the first full build: wrynose variable rename, linux-yocto `COMPATIBLE_MACHINE`, debug prefix
  map for C code vendored by crates (`buildpaths` QA), Yocto-side stripping of the MQTT Forwarder.
