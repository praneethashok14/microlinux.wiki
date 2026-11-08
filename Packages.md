# Packages

The online repository has about 90 applications (plus the libraries they need)
for x86_64 and ARM: Python 3, Perl, Ruby, PHP, Lua, git, gdb, valgrind, vim,
tmux, Midnight Commander, ripgrep, nmap, tcpdump, WireGuard, OpenVPN, Tor,
nginx, an SSH server, **Chromium**, mpv, MuPDF, ImageMagick, Dillo, games, disk tools, …
It needs the internet.

## Software (graphical)

Install it once: Settings → Packages → **Software…** (it offers to install
itself), or `sudo mlpkg install ml-software`. Then: menu → Software.

Categories on the left, search at the top, **Install / Remove / Update** on
each package, **Update all** for updates. Double-click a package for details;
**Details** (bottom right) shows what `mlpkg` is doing.

## Chromium

Firefox comes with MicroLinux; **Chromium** is in the repository:
`sudo mlpkg install chromium` (or Software → Internet & network). It's
[ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium)
(Chromium without Google services, so no Google sync), about 130–150 MB, with
its libraries (NSS, NSPR, CUPS) installed automatically. Start it from the menu
(All applications → Chromium) or with `chromium`.

## Terminal: mlpkg

```sh
sudo mlpkg update              # download the package lists
mlpkg list                     # applications (mlpkg list -a: also libraries)
mlpkg search editor
mlpkg info vim
sudo mlpkg install python3 git # dependencies are installed automatically
sudo mlpkg remove git
sudo mlpkg autoremove          # remove dependencies nothing needs any more
sudo mlpkg upgrade             # update installed packages
mlpkg list -i                  # installed
```

## Safety

- The online package list is **signed**: `mlpkg` refuses a list whose
  signature doesn't match the key built into MicroLinux, and checks every
  package against the SHA-256 in that list.
- A package can't overwrite files of the system or of another package.
- Servers (nginx, dropbear, tor, …) are never started automatically.

## Notes

- On the live system packages are installed into RAM and gone after a
  reboot, unless you [save changes on the stick](Persistence).
- Your own repository: `sudo mlpkg repo add https://host/path`, or
  `sudo mlpkg repo add URL unsigned` for one without a signature.
