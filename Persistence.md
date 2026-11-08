# Saving changes on the USB stick

By default the live system keeps changes in RAM, so they're gone after a
reboot. To keep files, settings, Wi-Fi passwords and installed packages on the
stick:

1. Boot from the stick.
2. Settings → About → **Keep changes on USB…**, or in a terminal:

   ```sh
   sudo ml-persist              # all free space on the stick
   sudo ml-persist --size 4G    # or a fixed size
   ```

It creates a partition labelled `MLPERSIST` in the free space after the system
(the system part of the stick isn't changed) and copies what you've changed in
this session. From the next boot on, everything is kept automatically.

- Works on USB sticks and other writable disks, not on CDs/DVDs.
- Only a `MLPERSIST` partition **on the stick you booted from** is used.
- Start clean once: boot menu → Troubleshooting → **Live without saved changes**.
- Throw the changes away for good: delete the `MLPERSIST` partition, or write
  the ISO to the stick again.
