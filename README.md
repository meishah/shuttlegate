<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meishah/shuttlegate/main/a-shuttlegate-icon.png"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meishah/shuttlegate/main/shuttlegate-wordmark-dark.png"><img src="https://raw.githubusercontent.com/meishah/shuttlegate/main/shuttlegate-wordmark-dark.png" alt="ShuttleGate" width="160"></picture>
</p>

# ShuttleGate

A lightweight Android VPN client for OpenVPN, WireGuard, AmneziaWG and IKEv2.

## Features

- **OpenVPN** — import `.ovpn` files individually or from ZIP archives; save authentication credentials
- **WireGuard & AmneziaWG** — configure Amnezia-specific parameters, including QUIC/DNS/SIP mimic options and junk packets
- **IKEv2** — connect using your provider's server details, with server identity and CA certificate support (Android 11+)
- **Kill switch** and automatic tunnel behavior
- **Tunnel groups** — organize configurations with custom group names and ordering
- **Ping & sorting** — test server latency and sort configurations by ping
- **Per-app VPN** — select which apps use the VPN tunnel
- **Android integrations** — Quick Settings tiles and a home-screen widget
- **Backup & export** — export configurations as ZIP archives and edit configurations in the app
- **Connection logs** for troubleshooting
- **Appearance** — light, dark and system themes; English and Persian languages
- **APK variants** — universal, arm64-v8a (64-bit ARM) and armeabi-v7a (32-bit ARM)

## Download

Download APKs from [GitHub Releases](https://github.com/meishah/shuttlegate/releases). The project provides three ABI variants:

| Variant | Intended devices |
|---|---|
| `universal` | Android devices using the supported ARM architectures |
| `arm64-v8a` | 64-bit ARM devices |
| `armeabi-v7a` | 32-bit ARM devices |

## Screenshots

<p align="center">
  <img src="Screenshots/127807_17_skfk.jpg" alt="ShuttleGate home screen" width="31%"/>
  <img src="Screenshots/127810_18_py12.jpg" alt="ShuttleGate settings screen" width="31%"/>
  <img src="Screenshots/127813_19_4cg6.jpg" alt="ShuttleGate about screen" width="31%"/>
</p>
<p align="center">
  <sub>Home</sub>&nbsp;&nbsp;&nbsp;<sub>Settings</sub>&nbsp;&nbsp;&nbsp;<sub>About</sub>
</p>

## Usage

1. Install the APK and import VPN configurations using **+ → Import** (a single file or ZIP archive).
2. Use **Ping servers** to check latency, then tap a configuration to connect; tap it again to disconnect.
3. Tap the **⋮** menu beside a configuration to pin, share, edit, rename, move it to a group, ping it, view its log, or delete it.
4. Long-press a group chip to reorder, rename or delete the group.

### IKEv2 (Android 11+)

IKEv2 is available on Android 11 and later. To set up an IKEv2 connection, enter the server details provided by your VPN provider.

- If your provider requires a **server identity**, enter it exactly as provided — many providers require this for identity verification, and the connection will fail without it.
- If your provider gives you a **CA certificate**, add it to the IKEv2 configuration: either paste the certificate text or select the certificate file.
- If the connection fails, first check that the server identity and CA certificate (when your provider requires them) are set correctly.

## Build from source

```bash
./gradlew :app:assembleStandaloneRelease
```

Requires JDK 21 and Android SDK Platform 37 (extension level 2).

## Credits & licensing

ShuttleGate includes and builds upon open-source projects, including [WG Tunnel](https://github.com/wgtunnel/wgtunnel). WG Tunnel is licensed under the Apache License 2.0.

The bundled WireGuard, AmneziaWG, and OpenVPN components retain their respective upstream licenses. See the repository's [LICENSE](LICENSE) file and the upstream Shuttle/WG Tunnel code for the full license texts and attributions.
