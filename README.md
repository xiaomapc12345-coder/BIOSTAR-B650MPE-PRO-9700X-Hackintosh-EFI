# BIOSTAR-B650MPE-PRO-9700X-Hackintosh-EFI
基于 AMD Ryzen 7 9700X 和 BIOSTAR B650MP-E PRO 主板的 Hackintosh EFI 配置。  本项目分享适用于相近硬件平台的 OpenCore EFI 配置。

# BIOSTAR B650MP-E PRO + AMD Ryzen 7 9700X Hackintosh EFI

OpenCore EFI configuration for the **BIOSTAR B650MP-E PRO** motherboard with an **AMD Ryzen 7 9700X** processor.

This repository shares my personal Hackintosh configuration and provides a reference for users with similar AMD AM5 hardware.

> **Disclaimer:** This EFI is provided for experimental and educational purposes. Hardware compatibility and macOS functionality may vary depending on your components, BIOS version, and macOS release.

## Hardware

| Component | Model |
| CPU | AMD Ryzen 7 9700X |

| Motherboard | BIOSTAR B650MP-E PRO |

| GPU | Gigabyte GeForce RTX 3070 Vision OC 8G |

| Memory | DDR5 6000MHz 16GB × 2 |

| Storage | Samsung PM9A1 1TB NVMe SSD |

| Wi-Fi / Bluetooth | Intel AX210 |

| Ethernet | Realtek 2.5GbE |

| Audio | Realtek ALC897 |

## Bootloader

- **Bootloader:** OpenCore
- **SMBIOS:** MacPro7,1
- **Platform:** AMD AM5
- **CPU Architecture:** AMD Zen 5

This EFI is based on AMD Ryzen systems and requires the corresponding AMD kernel patches.

## EFI Structure

```text
EFI
├── BOOT
│   └── BOOTx64.efi
└── OC
    ├── ACPI
    ├── Drivers
    ├── Kexts
    ├── Tools
    └── config.plist
```

## Included Kexts

The configuration includes:

- Lilu
- VirtualSMC
- AMDRyzenCPUPowerManagement
- SMCAMDProcessor
- WhateverGreen
- AppleALC
- LucyRTL8125Ethernet
- IntelBluetoothFirmware
- BlueToolFixup
- ForbiddenItlwm
- NVMeFix
- RestrictEvents
- AMFIPass
- USBToolBox

Check `OC/Kexts` and `config.plist` for the actual enabled components and load order.

## ACPI

The EFI includes:

- SSDT-SBUS-MCHC-AMD
- SSDT-CPUR
- SSDT-DTPG
- SSDT-EC-USBX-DESKTOP

These tables are intended for the AMD desktop platform.

## Important Notes

### 1. SMBIOS

The included SMBIOS information must not be reused by other users.

Before using this EFI:

1. Generate your own SMBIOS information.
2. Replace `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` in `config.plist`.
3. Verify the generated information before booting.

Do not reuse another person's SMBIOS identifiers.

### 2. AMD CPU Support

AMD Ryzen processors require specific kernel patches for macOS.

The included configuration contains AMD kernel patches. Do not blindly reuse these patches with a different CPU architecture or OpenCore version.

### 3. Graphics Compatibility

The installed graphics card is an NVIDIA GeForce RTX 3070.

**NVIDIA Ampere GPUs do not have native graphics acceleration support in modern macOS versions.** Do not assume that the RTX 3070 will provide Metal acceleration.

The Ryzen 7 9700X also includes an integrated GPU, but its macOS graphics support must be verified separately. A successful boot does not necessarily mean graphics acceleration is working.

### 4. Wi-Fi and Bluetooth

This system uses an Intel AX210 wireless card.

Wireless and Bluetooth functionality depends on the installed kexts, macOS version and configuration. Some Apple ecosystem features may not work exactly as they do on native Apple hardware.

### 5. USB Mapping

USBToolBox is included.

USB mapping is hardware-specific. Users with different USB controllers or motherboard revisions may need to create their own USB map.

## Installation

1. Download the EFI folder from this repository.
2. Mount your EFI System Partition (ESP).
3. Back up your existing EFI folder.
4. Copy the provided EFI folder to the ESP.
5. Generate and replace the SMBIOS information.
6. Review BIOS settings and OpenCore configuration before booting.

**Do not overwrite your existing EFI without making a backup.**

## Compatibility

This repository documents one specific hardware configuration.

Successful booting does not guarantee that every component or macOS feature will work. Different BIOS versions, macOS releases and hardware revisions may require additional configuration.

## Credits

Thanks to the developers and maintainers of:

- [OpenCore](https://github.com/acidanthera/OpenCorePkg)
- [Acidanthera](https://github.com/acidanthera)
- [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla)
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)

## License

Third-party kexts, drivers and tools retain their respective licenses. Refer to their original repositories for licensing information.

---

**Maintainer:** xiaomapc12345-coder

**Repository:** [BIOSTAR B650MP-E PRO 9700X Hackintosh EFI](https://github.com/xiaomapc12345-coder/BIOSTAR-B650MPE-PRO-9700X-Hackintosh-EFI)
