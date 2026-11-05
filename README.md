<div align="center">

<img src="snap/gui/zapfast.png" alt="ZapFast logo" width="128" />

# ZapFast

**Chat, share media and make calls with a native WhatsApp client.**

[![zapfast](https://snapcraft.io/zapfast/badge.svg)](https://snapcraft.io/zapfast)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [ZapFast](https://github.com/crmne/zapfast), a native WhatsApp client with messaging, attachments, voice messages, calls and an encrypted local chat archive.

</div>

---

## Getting Started

<a href="https://snapcraft.io/zapfast"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install zapfast
sudo snap connect zapfast:password-manager-service
zapfast
```

Unlock your desktop keyring, then open WhatsApp on your phone, choose **Linked devices**, and scan ZapFast's QR code.

## Configure

Use the application's settings for accounts, notifications, appearance and downloads. Settings stay inside `~/snap/zapfast/current`; the chat archive, session state and cached media stay inside `~/snap/zapfast/common`. Archive encryption keys are stored in your desktop keyring. There are no `snap set` options.

For voice messages and calls, video calls, or attachments on removable storage, connect the interfaces you need:

```bash
sudo snap connect zapfast:audio-record
sudo snap connect zapfast:camera
sudo snap connect zapfast:removable-media
```

Close the application completely with `zapfast quit`.

To pause another snapped music player during voice messages, connect `zapfast:mpris` to that player's MPRIS slot. For example, with the LiMusic snap installed:

```bash
sudo snap connect zapfast:mpris limusic:mpris
```

## Limitations

- ZapFast is an unofficial client, unaffiliated with WhatsApp or Meta. Follow upstream's [account safety guidance](https://zapfast.rocks/what-is-zapfast/#account-safety).
- A working Secret Service keyring and the `password-manager-service` connection are required before linking. The encrypted archive depends on its keyring key; copying the data directory alone is not a complete backup.
- Launch at login and automatic integration with host themes are unavailable. Notifications and the tray depend on desktop support. Pausing another music player is limited to connected MPRIS snaps.
- Top-level hidden home directories are not accessible through the `home` interface. Use accessible files or connected removable storage for attachments and exports.
- Updates come through `snap refresh zapfast`; the upstream updater recognizes Snap installations. Audio uses the desktop's PulseAudio service, including PipeWire's PulseAudio compatibility service.

## Build

```bash
git clone https://github.com/sidalit/zapfast-snap.git
cd zapfast-snap
sudo snap install snapcraft --classic
snapcraft pack
```

```bash
sudo snap install --dangerous ./zapfast_*.snap
sudo snap connect zapfast:password-manager-service
zapfast
```

The recipe builds the tagged Rust source natively on amd64 and arm64.

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/zapfast-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/crmne/zapfast/issues).

## License

Snap packaging: [MIT](LICENSE).
