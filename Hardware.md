# Hardware

## Tried on

| Computer | Image | Result |
|----------|-------|--------|
| Dell Inspiron 13 5379 (2018, Intel 8th gen, Intel Wireless-AC 3165/7265) | x86_64 | boots with **Secure Boot on** after the key enrollment; Intel graphics with power-saving firmware; Bluetooth firmware loads; **Wi-Fi works** (image of 8 Nov 2026 14:54 or later: firmware `iwlwifi-7265D`); runs from a USB SSD |
| QEMU (x86_64 q35, aarch64 virt) | both | full automated test suite passes (BIOS, UEFI, Secure Boot, USB, install, packages) |

Please add your computer: open an
[issue](https://github.com/praneethashok14/microlinux/issues) with the model and
what worked.

## Supported (drivers and firmware included)

**x86_64**

- Graphics: Intel (i915 + firmware), VMware, VirtualBox, QEMU; others (AMD,
  NVIDIA) on the firmware framebuffer.
- Wired network: Intel e1000/e1000e/igb/igc, Realtek r8169, Atheros, USB
  Ethernet (Realtek, ASIX, CDC).
- Wi-Fi: Intel 3160, 3165, 3168, 7260, 7265, 8260, 8265, 9xxx, AX200/201/210/211, BE200; Realtek rtw88/rtw89;
  MediaTek MT7921/7922; Qualcomm QCA9377/QCA6174; Atheros ath9k/ath10k.
- Bluetooth: Intel, Realtek, MediaTek, Qualcomm.
- Laptops: I2C touchpads and touchscreens (Intel 6th–14th gen), HDA sound
  (Realtek, Conexant, Cirrus, IDT, HDMI), Dell hotkeys, 2-in-1 tablet mode.

**ARM (aarch64)**: UEFI machines and VMs (QEMU, UTM, Parallels, VMware),
Raspberry Pi with UEFI firmware, Rockchip, Allwinner, Amlogic, Qualcomm boards.
