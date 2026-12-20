# Project progress

Only verified, completed work is recorded here.

## Status

Day 2 complete. Next milestone: Day 3, tailnet topology, naming, tags and MagicDNS.

## Completed checkpoints

| Day | Checkpoint | Commit |
|---|---|---|
| 1 | Project directory structure | 2ffd307 |
| 1 | Gitignore for secrets and local state | 6c91ead |
| 1 | README with objectives, scope, milestone plan | 21db17f |
| 1 | Verified environment baseline | e2817b2 |
| 1 | kind network subnet recorded | 20e43fb |
| 1 | Progress tracker and Day 1 log | 6a57b30 |
| 2 | Tailscale installed, node authenticated, architecture documented | 64a9d30 |

## Verification results

- WSL2: Ubuntu 24.04.4, systemd enabled, NAT networking, /dev/net/tun present.
- Docker: engine 29.10.1 reachable from WSL after the Docker Desktop engine was started.
- kind: one cluster (homelab, single node), API server bound to 127.0.0.1.
- Repository: initialized at the project root, branch main, 6 commits, pushed to github.com/AkZcH/zero-trust-homelab.
- Tailscale 1.106.6 installed from the official apt repo, tailscaled enabled and active, node lab-wsl authenticated and shown as connected in the admin console.
- Network path: UDP works, NAT mapping varies by destination, nearest DERP is Mumbai (24 ms).

## Known issues

- kubectl is not installed in WSL (needed from Day 8).
- WSL has 3.8 GiB RAM, which limits how much we can run at once.
- Only one node is on the tailnet, so direct vs relayed paths are untested.
- Tailscale on the Windows side has not been checked yet.

## Upcoming milestones

See the milestone table in README.md. Next: Day 2, Tailscale architecture and install in WSL2.
