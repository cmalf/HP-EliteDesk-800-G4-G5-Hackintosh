<div align="center">

# HP EliteDesk 800 G4/G5 Hackintosh

> Unlock the macOS Experience on Your HP EliteDesk

An OpenCore EFI configuration for the **HP EliteDesk 800 G4/G5 DM (35W/65W)**,
adaptable to other EliteDesk 800 G4/G5 and SFF models with
**Coffee Lake** and **Coffee Lake Refresh** processors.

Detailed installation guide:
[The Perfect MacMini Hackintosh](https://cmalf.github.io/blog/the-perfect-macmini-hackintosh)

</div>

---

## Current Status

Tested on an EliteDesk 800 G4 DM 35W (Core i5-8500T, UHD Graphics 630,
16 GB RAM, MacMini8,1 SMBIOS):

| Component | Status |
| --- | --- |
| macOS | Tahoe 26.7.3 |
| OpenCore | 1.0.8 |
| Graphics | UHD 630, Metal 3 — `0000923E` platform-id recommended on Tahoe 26.7+ |
| Audio | SimpleHDA (native backend), CX20632 layout-id 20 — output and microphone working |
| Wi-Fi | Native Intel Wi-Fi via AirportItlwm, no root patch — AirDrop working |
| Bluetooth | Intel 9560, IntelBluetoothFirmware/IntelBTPatcher 2.5.4 |
| Ethernet | Intel I219LM |
| Sleep/Wake | Working |
| USB | Mapped via USBPorts.kext |
| DRM | Not working (UHD 630 limitation) |
| iPhone Mirroring | Not available (requires T2 / Apple Silicon attestation) |

> **OTA note:** on this machine, delta updates only succeed when the
> Bluetooth kexts are disabled first. Re-enable them after the update
> and do a full shutdown before booting again.

---

## Release History

| Release | Description |
| --- | --- |
| [OC 1.0.0 EFI R001](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Hackintosh) | Initial EFI release with OpenCore 1.0.0 |
| [RestrictEvents-1.1.4](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/RestrictEvents) | Experimental Sequoia Beta support |
| [OC 1.0.1 EFI R001](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/OC-1.0.1-EFI-R001) | EFI updated to OpenCore 1.0.1 |
| [OC 1.0.2 EFI R001](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/OC1.0.2-EFI-R001) | EFI updated to OpenCore 1.0.2 |
| [Sonoma 14.7.1 / Sequoia 15.1](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Sonoma14.7.1-Sequoia15.1) | Sonoma 14.7.1 available; upgradeable to Sequoia 15.1 |
| [Sequoia 15.1.1](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Sequoia-15.1.1) | Sequoia 15.1.1 update available |
| [OC 1.0.3 + GUI](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/OC1.0.3-EFI-GUI) | Updated to OC 1.0.3 with OpenCore GUI added |
| [Sequoia 15.2 + OC 1.0.3](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Sequoia-15.2) | Sequoia 15.2 available; bundled with OC 1.0.3 |
| [Sequoia 15.3.2 + OC 1.0.4](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Sequoia-15.3.2-OC-1.0.4) | Sequoia 15.3.2 available; updated to OC 1.0.4 |
| [Sequoia 15.5](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Sequoia-15.5) | Sequoia 15.5 (24F74) update available |
| [macOS Tahoe 26 & 26.0.1](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Tahoe26) | Upgrade available — macOS Tahoe 26.0 (25A354) |
| [macOS Tahoe 26.1 & 26.2](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Tahoe26.1) | Tahoe 26.1 (25B78) & Tahoe 26.2 (25C56) available |
| [Tahoe 26.4](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/Tahoe26.4) | Tahoe 26.4 with OC 1.0.7 (VoodooHDA audio at the time) |
| [HDAUniversal](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/HDAU-Mac26) | HDAUniversal audio recommendation for Tahoe |
| [SimpleHDA](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/SHDA-Mac26) | SimpleHDA replaces HDAUniversal — microphone fixed, no root patch |
| [Native Intel Wi-Fi on Tahoe](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases/tag/WIFI26) | AirportItlwm native Wi-Fi on Tahoe, no root patch — AirDrop working |

> Update notes are no longer maintained in this README.
> All updates are posted in the
> [Releases](https://github.com/cmalf/HP-EliteDesk-800-G4-G5-Hackintosh/releases)
> section.

---

## Credits

- **deeveedee** — [The Perfect MacMini8,1 Hackintosh](https://www.insanelymac.com/forum/topic/343937-guide-catalina-big-sur-monterey-ventura-sonoma-sequoia-on-hp-elitedesk-800-g4g5-mini-the-perfect-macmini81-hackintosh/)
  guide for the HP EliteDesk 800 G4/G5 Mini, the foundation of this project.
- **Acidanthera** — OpenCore and the Lilu plugin ecosystem.
- **laobamac** — SimpleHDA, and the native WCL work behind AirportItlwm on Tahoe.
- **minhnhan-tran** — AirportItlwm fork for Tahoe/Sequoia.
- **OpenIntelWireless** — itlwm and Intel Bluetooth stack.
- **lshbluesky** — maintained IntelBluetoothFirmware fork.
