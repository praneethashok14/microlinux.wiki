# Troubleshooting

| Problem | What to do |
|---------|------------|
| Blue **"Verification failed: (0x1A) Security Violation"** at boot | Expected the first time with Secure Boot on: [enroll the key](Secure-Boot). |
| Dell starts **SupportAssist** ("system scan") instead of MicroLinux | The boot order doesn't include the stick: press **F12** at the logo and choose its **UEFI** entry. Optional: F2 → SupportAssist System Resolution → Auto OS Recovery Threshold → OFF. |
| Screen stays **black** after the boot menu | Boot menu → **safe graphics**. AMD/NVIDIA graphics run on the basic firmware framebuffer. |
| **No network / "no Wi-Fi interface found"** | Use an image from 8 Nov 2026 13:03 or later; see [Network and Wi-Fi](Network-and-Wi-Fi). |
| **`sudo` asks for a password** | Normal on an installed system: type *your* password (`user`'s), not root's. See [Logins and sudo](Logins-and-sudo). |
| Menu **Power off / Reboot does nothing** (installed with an image before 8 Nov 2026) | Run: `sudo sh -c 'echo "%users ALL=(root) NOPASSWD: /usr/sbin/poweroff, /usr/sbin/reboot, /usr/sbin/halt, /usr/sbin/shutdown" > /etc/sudoers.d/90-power; [ -f /etc/sudoers.d/wheel ] && mv /etc/sudoers.d/wheel /etc/sudoers.d/10-wheel; chmod 0440 /etc/sudoers.d/*'` |
| **`shutdown`: command not found** (old images) | Use `sudo poweroff` / `sudo reboot`. |
| "Desktop manager is not active" | Older images showed PCManFM's Desktop Preferences, which doesn't apply here; use Settings → Appearance for the wallpaper. |
| Packages can't be downloaded (HTTP 5xx) | GitHub sometimes times out; `mlpkg` retries and falls back to GitHub's API. Try again a little later. |
| "INDEX signature missing or invalid" | The repository isn't the official one or was changed. For your own unsigned repo: `sudo mlpkg repo add URL unsigned`. |

## Useful commands

```sh
sudo ml-hwinfo        # hardware, drivers, firmware
ml-sysinfo            # system overview
sudo ml-log -f        # system log (also: Settings → About → System log)
dmesg | tail -50      # kernel messages
lspci -nnk; lsusb     # devices and their drivers
```

## Reporting a problem

Open an [issue](https://github.com/praneethashok14/microlinux/issues) with the
computer model, what you did, what you saw (a photo is fine) and the output of
`sudo ml-hwinfo`.
