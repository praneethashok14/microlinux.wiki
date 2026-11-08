# Secure Boot

MicroLinux (x86_64) boots with **Secure Boot on**. Microsoft signs only the
small first-stage loader (*shim*); MicroLinux's own boot loader and kernel are
signed with the MicroLinux key, which every computer has to learn **once**.
After that it boots normally, from the USB stick and after installing to disk.

Nothing has to be switched off and no password is needed.

## First boot: enroll the MicroLinux key (once per computer)

Everything here is done with the keyboard: arrow keys to move, **Enter** to select.

1. **Blue screen: "Verification failed: (0x1A) Security Violation"** with an
   **OK** button. This is expected: shim (signed by Microsoft) started, but it
   doesn't know the MicroLinux key yet. Press **Enter**.
2. **"Press any key to perform MOK management"** with a 10-second countdown:
   press **any key** before it runs out. (If you miss it, the computer
   restarts and you see step 1 again; just repeat.)
3. **"Perform MOK management"** menu:

   ```
   Continue boot
   Enroll key from disk      <- choose this
   Enroll hash from disk
   ```

   Choose **Enroll key from disk**. ⚠️ *Not* "Enroll MOK": that one is for
   keys queued with `mokutil` from a running Linux and asks for a password set
   there; MicroLinux doesn't use it.
4. A list of drives appears: choose the **USB stick** (usually the first
   entry; shown as `MLEFI` or as a long path containing `USB(...)`).
5. Choose the file **`ENROLL_THIS_KEY_IN_MOK_MANAGER.cer`**.
6. **[Enroll MOK]**: optionally **View key 0** (it must say *"MicroLinux
   Secure Boot Signing Key"*), then choose **Continue**.
7. **"Enroll the key(s)?"**: choose **Yes**.
8. Choose **Reboot**.

The MicroLinux boot menu and desktop come up, and from now on it boots with
Secure Boot on without asking again.

## If something doesn't match

| You see | Do this |
|---------|---------|
| The countdown ran out and the computer restarted | Normal: blue screen again; Enter, then any key quickly. |
| Only "Continue boot" in the menu | Choose it, wait for the blue screen again, press a key sooner in step 2. |
| It asks you to **type a password** | You chose **Enroll MOK**: go back (Esc) and choose **Enroll key from disk**. |
| The `.cer` file isn't listed | Wrong drive: go back and pick another entry (the stick's EFI volume is small, a few MB). |
| After **Reboot** the laptop starts something else (Dell: **SupportAssist** "system scan", or Windows) | The enrollment worked: the restart just used the normal boot order, without the stick. Press **F12** (Dell) at the logo and choose the stick's **UEFI** entry. Dell: to stop SupportAssist starting by itself, F2 → SupportAssist System Resolution → Auto OS Recovery Threshold → OFF. |
| You wrote the stick again after enrolling | Nothing to do: the key is stored in the computer, not on the stick. |
| "Verification failed" again **after** enrolling | The stick was written from an image older than 8 Nov 2026 13:29 (no Secure Boot support yet): write the current ISO. |

## Booting without enrolling (Secure Boot off)

- **Dell**: F2 at the Dell logo → **Secure Boot** → **Secure Boot Enable** →
  untick → **Apply** → **Exit**.
- Other brands: the firmware setup key is usually F2, Del, F10 or Esc.

MicroLinux then boots without the blue screen. You can enroll the key and turn
Secure Boot back on at any time.

## Removing the key

From any Linux with `mokutil`: `sudo mokutil --delete ENROLL_THIS_KEY_IN_MOK_MANAGER.cer`
and reboot (MOK Manager asks to confirm), or **Delete key** in MOK Manager.

## How it works

```
UEFI firmware (Microsoft keys)
  └─ BOOTX64.EFI     shim 16.1, signed by Microsoft (Debian's build)
       └─ grubx64.efi   GRUB 2.12, signed with the MicroLinux key (SBAT grub,5)
            └─ vmlinuz     Linux, signed with the MicroLinux key
```

Developer details: [docs/SECUREBOOT.md](https://github.com/praneethashok14/microlinux/blob/main/docs/SECUREBOOT.md).
ARM (aarch64) images aren't Secure-Boot signed.
