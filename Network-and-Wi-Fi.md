# Network and Wi-Fi

## Ethernet

Plugged-in cables work automatically (DHCP). Check: Settings → Network, or
`netcfg status` and `netcfg test`.

## Wi-Fi

Settings → Network → **Scan** → select the network → **Connect** → password.
It's saved and reconnects at every boot.

Terminal: `sudo netcfg wifi-scan`, then `sudo netcfg wifi "Network name" "password"`.

Supported chips (x86_64): Intel 3160/3165/3168/7260/7265/8260/8265, 9xxx, AX200/201/210/211, BE200; Realtek
rtw88/rtw89; MediaTek MT7921/7922; Qualcomm QCA9377/QCA6174; Atheros
ath9k/ath10k. ARM also: Broadcom (Raspberry Pi).

### "no Wi-Fi interface found"

1. The stick must be written from an image of **8 Nov 2026, 13:03 or later**;
   earlier images didn't load hardware drivers at boot.
2. Airplane mode: `rfkill list`; unblock with `sudo rfkill unblock all` or the
   airplane-mode key (Fn + PrtScr on many Dells).
3. Still nothing: run this and post the output in an
   [issue](https://github.com/praneethashok14/microlinux/issues):

   ```sh
   lspci -nnk | grep -A3 -i -E "network|wireless"; lsusb; ip -br link; rfkill list
   sudo dmesg | grep -i -E "firmware|iwl|rtw|mt7|ath|brcm" | tail -20
   ```

   It shows the exact chip and whether its driver or firmware is missing.

## Bluetooth

Settings → Bluetooth: turn it on, **Scan**, select the device (in pairing
mode), **Pair**. Terminal: `bluetoothctl`.

## Other

- Static address: `sudo netcfg static eth0 192.168.1.50/24 192.168.1.1 1.1.1.1`
- SSH client: `ssh user@host`. An SSH server (`dropbear`) is in the [packages](Packages).
