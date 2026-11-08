# Logins and sudo

## Live system (USB stick)

| User | Password |
|---|---|
| `user` | `live` |
| `root` | `microlinux` |

It logs in as `user` and starts the desktop automatically. **`sudo` doesn't
ask for a password** on the live system.

## Installed system

`ml-install` asks you to set **new** passwords for `root` and `user`
(`ml-install -y` keeps the defaults above; change them with `passwd`).

- **`sudo` asks for *your own* password** (the one of `user`), not root's.
- Power off, reboot and `shutdown` need no password, also from the menu.
- Change your password: Settings → Users, or `passwd`.

## Forgot the password of an installed system

1. Boot the live USB stick.
2. Find the installed system: `lsblk -f` (the partition labelled `MLROOT`).
3. Set a new password (replace `/dev/sda2` with the MLROOT partition):

   ```sh
   sudo mount /dev/sda2 /mnt
   sudo chroot /mnt passwd user
   sudo umount /mnt
   ```

## A password "doesn't work"

The system starts with a **US keyboard layout**. Check the layout (for
example by typing the password where you can see it), then set yours in
Settings → Keyboard.
