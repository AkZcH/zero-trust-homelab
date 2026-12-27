# Incident: lab-wsl intermittently loses its control connection

Status: open (not root-caused)
First observed: 2026-12-22, after moving to a different Wi-Fi network

## Expected behavior

lab-wsl stays connected to the Tailscale coordination server and shows as online.

## Symptoms

- tailscale status showed lab-wsl as offline, with a health warning that it could not reach the coordination server.
- The journal repeated "map response long-poll timed out" and "lite map update error after 2m0s".
- IPv6 "network is unreachable" lines also appeared. They are harmless, since the network has no IPv6.

## Evidence

| Check | Result |
|---|---|
| DNS and ping to 1.1.1.1 | Working |
| HTTPS request to the control plane | HTTP 302 in 0.7 s |
| tailscale netcheck | UDP works, nearest relay Mumbai (84.6 ms) |
| WSL eth0 MTU | 1400; packets up to 1400 bytes pass, so not an MTU problem |
| Restarting tailscaled | Restored the node immediately |
| 6-minute poll after restart | Online the whole time |
| Journal since the restart | Clean for about an hour, then timeouts in bursts (07:49-08:04, 09:25-09:28, 12:28-12:42 UTC), each ending on its own |
| router-kind container on the same machine | Looked healthy in the one check we did |

## Root cause

Unknown. Ruled out: MTU, basic DNS and connectivity, UDP. Untested hypotheses: WSL's NAT layer, the Wi-Fi network, laptop sleep and wake.

## Workaround

sudo systemctl restart tailscaled

## Follow-up

- Build a monitor in the Day 12 automation that logs node state and control-plane reachability over time, then compare it with the burst times.
- Consider testing WSL mirrored networking as an experiment (it changes the WSL network architecture, so it needs a rollback plan).
