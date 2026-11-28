# EFI for Lenovo IdeaPad 130-14IKB on macOS Big Sur

OpenCore EFI configuration for running **macOS Big Sur** on the **Lenovo IdeaPad 130-14IKB** laptop.

## Supported Hardware

- Lenovo IdeaPad 130-14IKB (Intel UHD 620 graphics)

## Installation

1. Back up all data before starting
2. Create a macOS Big Sur install USB
3. Mount the USB EFI partition and copy the EFI folder from this repository onto it
4. In BIOS: enable AHCI, enable VT-x, disable secure boot
5. Boot from the USB and install macOS Big Sur
6. After the install completes, copy the EFI folder to the disk EFI partition
7. Follow the OpenCore post install guide for USB mapping and ACPI patches matching your hardware revision

## Notes

- Hackintosh configurations are hardware specific and unsupported by Apple
- Kext and ACPI requirements vary per laptop revision; verify compatibility first

## License

No license declared.
