# Installing

## 1. Write the USB stick

Any stick of 512 MB or more works (the image is about 270 MB). **Everything on
the stick is erased.**

**macOS**

```sh
diskutil list                          # find the stick, e.g. /dev/disk4 - check the size!
diskutil unmountDisk /dev/disk4
sudo dd if=microlinux-x86_64.iso of=/dev/rdisk4 bs=4m
diskutil eject /dev/disk4
```

**Linux**: `sudo dd if=microlinux-x86_64.iso of=/dev/sdX bs=4M conv=fsync`
(check with `lsblk` first). **Windows**: Rufus or balenaEtcher (DD image mode).

Writing takes about 10 seconds; that's normal.

### Check the download (optional)

```sh
gpg --import microlinux-release.asc
gpg --verify SHA256SUMS-x86_64.asc SHA256SUMS-x86_64
shasum -a 256 -c SHA256SUMS-x86_64
```

The release key fingerprint is `631C AB88 0479 90B7 59C8 3CA7 B586 637D 51F2 DF89`.

## 2. Boot from the stick

1. Plug in the stick and open the boot menu while the computer starts:
   **F12** on Dell; otherwise F11, F8, F9 or Esc.
2. Choose the USB stick (UEFI or legacy both work).
3. **First time with Secure Boot on:** a blue *"Verification failed"* screen
   appears. Enroll the MicroLinux key once: see [Secure Boot](Secure-Boot).
4. The boot menu appears; **MicroLinux (live desktop)** starts after 5 seconds.

The live system runs from the stick and doesn't touch the computer's disk.
Changes are lost at shutdown unless you [save them on the stick](Persistence).

## 3. Install to the disk (optional)

Menu → **Settings** → About → **Install to disk…**, or `sudo ml-install` in a terminal.

- ⚠️ **The whole disk is erased**, including Windows or anything else on it.
- It asks for the disk (e.g. `/dev/nvme0n1` or `/dev/sda`), then for `YES`,
  then for new passwords for `root` and `user`.
- Needs at least 2 GB. The disk boots on **UEFI (with Secure Boot) and BIOS**.
- Packages installed in the live session aren't copied: install them again.

**Dual boot with Windows** isn't supported yet: the installer always uses the
whole disk. Use a second disk, or the live stick.

## Boot menu

| Entry | |
|---|---|
| MicroLinux (live desktop) | default |
| copy system to RAM | the stick can be removed after boot |
| safe graphics | try this if the screen stays black |
| text mode | no desktop |
| Troubleshooting → Recovery / Emergency / Verbose | repair and diagnosis |
| Troubleshooting → Live without saved changes | ignore the [persistence](Persistence) partition once |
