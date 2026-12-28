# Project progress

Only verified, completed work is recorded here.

## Status

Day 5 complete. Next milestone: Day 6, zero-trust baseline, tags and policy as code.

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
| 3 | Second node added, naming set, MagicDNS and path behavior documented | 40514e6 |
| 4 | Containerized subnet router for the kind network | 72c852f |
| 4 | Subnet routing design documented | 962d630 |
| 4 | Incident reports for the router restart loop and control stalls | fa3c369 |
| 5 | Tailscale SSH enabled, phone client set up, verified and documented | 5863f5e |

## Verification results

- WSL2: Ubuntu 24.04.4, systemd enabled, NAT networking, /dev/net/tun present.
- Docker: engine 29.10.1 reachable from WSL after the Docker Desktop engine was started.
- kind: one cluster (homelab, single node), API server bound to 127.0.0.1.
- Repository: initialized at the project root, branch main, pushed to github.com/AkZcH/zero-trust-homelab.
- Tailscale 1.106.6 installed from the official apt repo, tailscaled enabled and active, node lab-wsl authenticated and shown as connected in the admin console.
- Network path: UDP works, NAT mapping varies by destination, nearest DERP is Mumbai (24 ms).
- Phone node phone-oneplus joined. A page served from lab-wsl on its tailnet address was fetched from the phone (HTTP 200), relayed via DERP Mumbai. MagicDNS resolves short names from WSL.
- Subnet routing: router-kind (a container on the kind Docker network) advertises the kind subnet, and tab-galaxy reached the kind API server version endpoint through it (Kubernetes v1.34.0). Advertising from lab-wsl was tried first, found unreachable from Ubuntu, and withdrawn.
- Tailscale SSH: enabled on lab-wsl. phone-oneplus connected with ssh akshat@lab-wsl without a key or password. The server log shows access granted to the Tailscale account and an audit line. Nothing listens on port 22 in WSL.

## Known issues

- kubectl is not installed in WSL (needed from Day 8).
- WSL has 3.8 GiB RAM, which limits how much we can run at once.
- No direct path to the phone could be established. Cause (laptop side or carrier side) is untested.
- lab-wsl intermittently loses its control connection (open, see incidents/).
- Every tailnet device can reach the whole kind subnet until grants are applied (Days 6 and 7).
- The router needs a safe unattended login method (auth key kept outside the repo).
- Any of my devices can SSH to lab-wsl as a normal user until policy rules restrict it (Days 6 and 7).
- Tailscale on the Windows side has not been checked yet.

## Upcoming milestones

See the milestone table in README.md. Next: Day 2, Tailscale architecture and install in WSL2.
