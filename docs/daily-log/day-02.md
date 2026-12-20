# Day 2: Tailscale architecture and install in WSL2

## Decisions

- Installed from the official apt repository instead of curl | sh, so the install is explicit and reproducible.
- Authenticated interactively through the browser. No auth key was used, so no secret exists on disk or in the repo.
- Node named lab-wsl. SSH (--ssh) and subnet routes are deliberately not enabled yet.
- Node key expiry left enabled (default). The admin console offers "Disable key expiry", which confirms it is currently on.

## Observations

- tailscaled runs as a normal systemd service on WSL2, and /dev/net/tun is available, so Tailscale works inside WSL2 without workarounds.
- netcheck: UDP works, IPv6 is unavailable, and the NAT mapping varies by destination. Direct paths may be hard to establish, so relay (DERP) fallback is likely. Nearest DERP is Mumbai at 24 ms.

## Open items

- Add a second node (Day 3) to observe direct vs relayed paths.
- Check whether Tailscale is installed on the Windows side, since it would be a separate node.
