# Lenovo MIIX — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo MIIX** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Miix 520-12IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-MIIX-Hackintosh-EFI/releases/download/latest/Lenovo-Miix-520-12IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-miix-520-12ikb-efi/) |
| **Lenovo Miix 720-12IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-MIIX-Hackintosh-EFI/releases/download/latest/Lenovo-Miix-720-12IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-miix-720-12ikb-efi/) |

## Model Notes & BIOS Settings

### Lenovo Miix 520-12IKB

Touchscreen functionality could not be verified on the test unit due to a damaged display flex cable; all other basic hardware works properly. Test touchscreen functionality on your own device.

### Lenovo Miix 720-12IKB

2-in-1 detachable tablet laptop. Known Issues: battery icon does not display; card reader does not work; touchscreen does not work in the bootloader picker, so an external keyboard or mouse is required.

Known Issues:

1. Battery icon does not display.

2. The Bluetooth keyboard's trackpad may work, but the touchscreen does not.

3. Card reader does not work.

4. Touchscreen does not work on the bootloader screen; use a keyboard or mouse to select.

5. Wi-Fi and Bluetooth work properly.

If the screen has been replaced, it must be an OEM panel—or at least match the exact resolution and display cable. For this 2K high-res display, DVMT must be modified before installation.

Instructions for modifying DVMT are included in the EFI package.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-MIIX-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
