# Project progress

Only verified, completed work is recorded here.

## Status

Day 7 complete. Next milestone: Day 8, Kubernetes private API access.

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
| 6 | Default tailnet policy backed up as rollback baseline | 6f5c218 |
| 6 | Tags defined and tagged-host SSH rule | 2f6f248 |
| 6 | Least-privilege grants and policy tests replace allow-all | 1c9d754 |
| 6 | Zero-trust policy architecture documented | 5eb3490 |
| 6 | Day 6 log and progress update | 1e1ebce |
| 7 | Tablet segmented as a limited client (Kubernetes API only) | 86f1df3 |
| 7 | Correction of the key expiry claim in the Day 6 docs | b89732f |
| 7 | Device segmentation documented | 0ae7b65 |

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
- Zero-trust policy: lab-wsl and router-kind are tagged; only SSH (tcp 22) to lab-wsl and the Kubernetes API (tcp 6443) on the kind subnet are allowed. Verified from the phone: both allowed flows work, and lab-wsl:8080 and 172.19.0.2:80 time out.
- Segmentation: tab-galaxy (tag:viewer-client) reaches the Kubernetes API but times out on lab-wsl:22; phone-oneplus connects to lab-wsl:22.

## Known issues

- kubectl is not installed in WSL (needed from Day 8).
- WSL has 3.8 GiB RAM, which limits how much we can run at once.
- No direct path to the phone could be established. Cause (laptop side or carrier side) is untested.
- lab-wsl intermittently loses its control connection (open, see incidents/).
- Access is segmented per device class (phone full, tablet API-only). Per-user segmentation is not exercised because the tailnet has one user.
- The router needs a safe unattended login method (auth key kept outside the repo).
- Key expiry stays on for tagged devices (about 6 months on lab-wsl, router-kind, tab-galaxy). Tagged servers need an unattended re-auth method; expired-key behavior is to be tested in the failure-engineering days.
- Tailscale on the Windows side has not been checked yet.

## Upcoming milestones

See the milestone table in README.md. Next: Day 8, Kubernetes private API access.
