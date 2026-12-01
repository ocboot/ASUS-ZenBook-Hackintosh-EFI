# ASUS ZenBook — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS ZenBook** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS ZenBook UX303 UX305** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ZenBook-Hackintosh-EFI/releases/download/latest/ASUS-ZenBook-UX303-UX305-EFI.7z) · [Details](https://ocboot.com/asus-zenbook-ux303-ux305-efi/) |
| **ASUS ZenBook UX310 UX410 UX430** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ZenBook-Hackintosh-EFI/releases/download/latest/ASUS-ZenBook-UX310-UX410-UX430-EFI.7z) · [Details](https://ocboot.com/asus-zenbook-ux310-ux410-ux430-efi/) |

## Model Notes & BIOS Settings

### ASUS ZenBook UX303 UX305

ASUS UX305UAB

### ASUS ZenBook UX310 UX410 UX430

ASUS ZenBook UX430UQ (7th-gen) running macOS Ventura 13.4.1.

Vanilla single-boot installation.

Wi-Fi only (no Ethernet port).

7th-gen supports up to macOS Ventura, though 8GB RAM can feel sluggish; Monterey or Big Sur is recommended instead.

External display output has not been tested.

Everything else works well.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-ZenBook-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
