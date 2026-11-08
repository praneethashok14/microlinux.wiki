# MicroLinux

A tiny, complete Linux for **x86_64 PCs** and **64-bit ARM**: a desktop,
Firefox, a Settings app, Wi-Fi and Bluetooth, an online package repository
and a disk installer, in an ISO of about 270 MB.

Source: [praneethashok14/microlinux](https://github.com/praneethashok14/microlinux) ·
Packages: [praneethashok14/microlinux-packagerepo](https://github.com/praneethashok14/microlinux-packagerepo)

## Start here

| | |
|---|---|
| [Installing](Installing) | write the USB stick, boot, install to a disk |
| [Secure Boot](Secure-Boot) | the blue "Verification failed" screen on first boot: **enroll the key once** |
| [Logins and sudo](Logins-and-sudo) | passwords, what `sudo` asks for |
| [Network and Wi-Fi](Network-and-Wi-Fi) | Ethernet, Wi-Fi, Bluetooth |
| [Packages](Packages) | installing software: the Software app, `mlpkg` |
| [Saving changes on the USB stick](Persistence) | `ml-persist` |
| [Troubleshooting](Troubleshooting) | black screen, no network, power menu, … |
| [Hardware](Hardware) | computers it has been tried on |

## Quick facts

- Live logins: **`user` / `live`**, **`root` / `microlinux`** (it logs in as
  `user` automatically).
- Menu: the **MicroLinux** button (bottom left), a right-click on the desktop,
  or the Super (Windows) key. **Settings**: menu → Settings, or Super+I.
- x86_64 boots from **BIOS and UEFI**, with **Secure Boot on** after the
  [one-time key enrollment](Secure-Boot).
