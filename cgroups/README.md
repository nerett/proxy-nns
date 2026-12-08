# Per-App SOCKS5 Tunnel via cgroups v2 (`proxy-tun` & `proxy-cg`)

A lightweight, 3-file setup for routing specific Linux applications, Flatpak apps, and individual Steam games through a local SOCKS5 proxy using `cgroupv2`, `nftables`, and `tun2socks`.

## Why cgroups v2 instead of Network Namespaces (`proxy-nns`)?

While network namespaces (`proxy-nns`) isolate the entire network stack, they are often overkill for desktop apps and gaming:
- **Seamless Flatpak & Steam support:** `netns` breaks D-Bus, XDG portals, and Flatpak sandboxing without complex workarounds. `cgroupv2` tags processes natively without isolating their IPC or filesystem mounts.
- **No environment variable boilerplate:** You don't need to forward `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, or `PULSE_SERVER` / PipeWire sockets into a separate namespace.
- **Zero overhead for games:** Processes remain on the host network stack (preserving local LAN discovery and low overhead) while only their external traffic is marked and routed through `tun0`.

> Looking for full network namespace isolation instead? See [root `README.md`](../README.md) *(or the `proxy-nns` section)* for the `netns`-based script.

---

## Repository Files

- **`proxy-cgroup.service`** — User systemd unit that anchors `app-proxy.slice` with `Delegate=yes` and runs the join daemon.
- **`proxy-cg`** — Python helper acting as both the UNIX socket daemon and the CLI wrapper for native binaries, Flatpak apps, and Steam launch options.
- **`proxy-tun`** — Root script that sets up `tun0`, starts `tun2socks`, configures policy routing (`fwmark`), and applies `nftables` rules (including MTU/MSS clamping and IPv6 rejection).

---

## Installation

### Prerequisites
- Linux kernel with `cgroupv2` enabled
- `python3`, `iproute2`, `nftables`, `systemd`
- [`tun2socks`](https://github.com) installed at `/usr/local/bin/tun2socks`
- A local SOCKS5 proxy listening on `127.0.0.1:2080`

### Setup Steps

1. **Install `proxy-cg`:**
   ```bash
   sudo mkdir -p /opt/proxy
   sudo cp proxy-cg /opt/proxy/proxy-cg
   sudo chmod 755 /opt/proxy/proxy-cg
   sudo ln -s /opt/proxy/proxy-cg /usr/local/bin/proxy-cg
   ```

2. **Install `proxy-tun`:**
   ```bash
   sudo cp proxy-tun /usr/local/sbin/proxy-tun
   sudo chown root:root /usr/local/sbin/proxy-tun
   sudo chmod 755 /usr/local/sbin/proxy-tun
   # Symlink to /usr/sbin so sudo finds it even with strict secure_path (e.g., openSUSE)
   sudo ln -s /usr/local/sbin/proxy-tun /usr/sbin/proxy-tun
   ```

3. **Install and start `proxy-cgroup.service`:**
   ```bash
   sudo cp proxy-cgroup.service /etc/systemd/user/proxy-cgroup.service
   sudo systemctl --global enable proxy-cgroup.service

   # Start for the current user session (run without sudo!)
   systemctl --user daemon-reload
   systemctl --user start proxy-cgroup.service
   ```

4. **One-time Flatpak permission for Steam (optional):**
   If you use Flatpak Steam and want only specific games to use the proxy while Steam itself stays on your direct connection:
   ```bash
   sudo flatpak override com.valvesoftware.Steam \
     --filesystem=xdg-run/proxy-join \
     --filesystem=/opt/proxy:ro
   ```
   *(Use `flatpak override --user ...` without `sudo` if Steam was installed with `--user`.)*

---

## Usage

### 1. Start / Stop the Tunnel
```bash
sudo proxy-tun up      # Create tun0, start tun2socks, load nftables rules
sudo proxy-tun down    # Tear down rules, stop tun2socks, delete tun0
sudo proxy-tun restart # Restart the tunnel
```

### 2. Native Applications
Prefix any command with `proxy-cg`:
```bash
proxy-cg discord
proxy-cg curl -s https://ifconfig.me
```

### 3. Entire Flatpak Applications
Prefix `flatpak run` with `proxy-cg` (automatically injects required sandbox mounts and entrypoints):
```bash
proxy-cg flatpak run com.discordapp.Discord
```

### 4. Specific Steam Games (Flatpak Steam)
1. Right-click the game in Steam → **Properties** → **Launch Options**.
2. Set the launch option to:
   ```text
   /opt/proxy/proxy-cg %command%
   ```

---

## Verification & Debugging

Check that direct traffic and tunneled traffic resolve to different public IPs:
```bash
# Direct IP
curl -s https://ifconfig.me; echo

# Proxied IP (native)
proxy-cg curl -s https://ifconfig.me; echo

# Proxied IP (inside Flatpak sandbox)
proxy-cg flatpak run --command=curl com.valvesoftware.Steam -s https://ifconfig.me; echo
```

Inspect all processes currently routed through the proxy cgroup:
```bash
systemd-cgls --user-unit app-proxy.slice
```

Check `tun2socks` logs if connections fail:
```bash
cat /var/log/tun2socks-cgroup.log
```
