![ShuttleGate](shuttlegate-github-banner-v301.png)

# ShuttleGate

A lightweight, open-source Android VPN client — bring your own configs, or connect with Aether.

Follow updates on our [Telegram channel](https://t.me/shuttlegate).

## Protocols

- **Aether** — MASQUE, WireGuard, Gool, Gool Classic and MASQUE×2 modes
- **sing-box** — VLESS (including REALITY), VMess, Trojan, Shadowsocks, Hysteria2, TUIC, AnyTLS, ShadowTLS, SOCKS and HTTP
- **WireGuard & AmneziaWG** — full Amnezia settings, including Mimic QUIC/DNS/SIP and junk packets
- **OpenVPN** — import `.ovpn` files and zip
- **IKEv2** — Android 11 and newer

ShuttleGate is a client, not a VPN provider. Apart from Aether, it connects using configs you add yourself.

## Features

- Import from file, ZIP, QR code, clipboard, link or subscription — or create a config from scratch
- Config groups with custom names and ordering, pinning, search and reorder
- Ping configs one by one, with live results sorted by latency
- Accurate sing-box ping — tests through the config itself, not just the server
- Update linked subscription groups, export and share configs and groups
- Kill switch, auto-connect, auto-reconnect and start on boot
- Per-app selection, custom DNS and split tunneling where the protocol supports it
- Live speed, data usage, connection time, exit IP and country, with a connection graph
- Quick Settings tile and home-screen widget
- Backup and restore, connection log
- Three designs — ShuttleGate, Orbit and Onyx — with light, dark and auto themes
- English and Persian
- Built for low battery use and a small app size, with no unnecessary permissions

> Note: XHTTP configs are not supported. In a mixed subscription they are skipped, and the rest still import.

## Download

Get ShuttleGate from [Releases](https://github.com/meishah/shuttlegate/releases).

ShuttleGate is available as universal, **arm64-v8a** and **armeabi-v7a** APKs. Most modern phones should use the `-arm64.apk` file; older 32-bit ARM phones use `-armv7.apk`, and the universal APK works on both.

Pre-release (beta) builds are marked as pre-releases; the latest stable release stays the recommended download.

## Usage

1. Install the APK.
2. Tap **+** to add a config — import a file, ZIP, QR code, clipboard, link or subscription, create one from scratch, or add an Aether mode.
3. Tap a config tile to connect. Tap **Ping** to measure latency first if you like.
4. Use the **⋮** menu beside a config to edit, pin, ping, save, share, rename, move or delete it.
5. Long-press a group to edit it, update its configs, export it or delete it.

## Build from source

```bash
./gradlew assembleStandaloneRelease
```

Requires JDK 21 and the Android SDK.

## Credits & license

ShuttleGate builds on [WG Tunnel](https://github.com/wgtunnel/android), [ics-openvpn](https://github.com/schwabe/ics-openvpn), [sing-box](https://github.com/SagerNet/sing-box) and [Aether](https://github.com/CluvexStudio/Aether), together with other open-source libraries. Their copyright notices and licence terms remain applicable to those components, and full attributions are also shown in the app under Settings → About → Open source licences.

The combined application is distributed under the **GNU Affero General Public License v3.0** — see [LICENSE](LICENSE). Exact-version source, including core patches, accompanies each release.

ShuttleGate is not affiliated with or endorsed by Cloudflare, the sing-box or Aether projects, or any VPN provider whose configs you import.
