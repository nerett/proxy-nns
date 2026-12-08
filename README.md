# proxy-nns

Create an isolated Linux network namespace (`netns`) for a standalone application and route all of its traffic through a local SOCKS5 proxy via a virtual `tun` interface.

> **Note for Gaming & Flatpak users:** Because `netns` completely isolates the network stack, it does not play well with Flatpak sandboxing/portals and requires forwarding desktop environment variables (`DISPLAY`, `WAYLAND_DISPLAY`, `PULSE_SERVER`, etc.). For games, Steam, and Flatpak apps, use the **`cgroups v2` setup (`proxy-tun` + `proxy-cg`)** in this repository instead. Use `proxy-nns` when you want strict network-level isolation for standalone CLI tools or native desktop apps.

## Requirements
- `tun2socks`
- Local SOCKS5 proxy server (e.g., `127.0.0.1:2080`)
- `iproute2` (`ip netns`)
- `firewalld` *(script currently configures masquerading/forwarding rules for `firewalld`, as used in openSUSE; adapt firewall rules manually if using `ufw` or raw `nftables`/`iptables`)*

## Installation & Usage

1. Edit `proxy-nns` to set your local SOCKS5 server address/port and `tun2socks` binary path.
2. Make it executable and place it in your `PATH` (e.g., `/usr/local/bin/proxy-nns`):
   ```bash
   sudo cp proxy-nns /usr/local/bin/proxy-nns
   sudo chmod 755 /usr/local/bin/proxy-nns
   ```
3. Run any command inside the isolated proxy namespace:
   ```bash
   proxy-nns <command>
   ```
