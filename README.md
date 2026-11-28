# Hackintosh: Lenovo IdeaPad 130-14IKB on macOS Big Sur

EFI folder and documentation for running **macOS Big Sur** on the **Lenovo IdeaPad 130-14IKB**. The existing README already includes a system screenshot (`SS.png`); this PR normalizes the structure.

## Target Hardware

- Laptop: Lenovo IdeaPad 130-14IKB
- macOS version: Big Sur

## What's Included

- Bootloader EFI configuration for this machine
- Screenshot of the working installation

## Installation Steps

1. Back up your data first
2. Prepare a macOS Big Sur install USB and mount its EFI partition
3. Copy the EFI folder from this repository onto the USB EFI partition
4. Adjust BIOS settings: AHCI mode, VT-x enabled, secure boot disabled
5. Follow the OpenCore/Clover install guide for post install steps (USB mapping, kext/ACPI patches for your exact hardware revision)

## Warnings

- Hackintosh configurations are hardware specific and unsupported by Apple
- Always keep a full backup before attempting an install

## License

No license declared.

---

*Note: the existing README already documents this; this PR only normalizes the structure.*
