# zero-trust-homelab

A hands-on study of building, securing, breaking, and automating a private overlay network with Tailscale. It runs inside a single-machine homelab (Windows + WSL2 Ubuntu 24.04 + Docker Desktop + kind).

## Objectives

- Private mesh networking on WireGuard, and how NAT traversal and DERP relays behave in practice
- Subnet routing and network segmentation
- Zero-trust access control with Tailscale grants (policy as code, default-deny)
- Identity-based remote administration with Tailscale SSH
- Private access to a kind Kubernetes cluster, with no public exposure
- Failure injection, root-cause analysis, and incident reports
- Automation with Python and Bash: inventory, health checks, route validation, reporting

## Honest scope

Everything runs on one physical machine. Nodes on the same host are simulated distribution, not real distribution, and kind is a single-host simulation, not a production multi-node cluster. Each experiment states which parts are simulated.

## Technology stack

Tailscale (WireGuard), Ubuntu 24.04 on WSL2, Docker Desktop, kind, Python, Bash, Git.

## Architecture

To be documented as it is built. See docs/architecture/.

## Repository layout

| Path | Purpose |
|---|---|
| docs/architecture/ | Architecture decisions and diagrams |
| docs/runbooks/ | Troubleshooting runbooks |
| docs/daily-log/ | Engineering log |
| config/ | Configuration files |
| policies/ | Tailscale access policies (grants) |
| scripts/ | Python and Bash automation |
| experiments/ | Network experiments with evidence |
| failure-simulations/ | Planned failure experiments |
| incidents/ | Incident reports |

## Milestones

| Day | Milestone | Status |
|---|---|---|
| 1 | Environment discovery and project scaffold | Complete |
| 2 | Tailscale architecture and install in WSL2 | Complete |
| 3 | Tailnet topology, naming, MagicDNS | Complete |
| 4 | Subnet routing | Complete |
| 5 | Tailscale SSH | Complete |
| 6 | Zero-trust baseline, tags, policy as code | Complete |
| 7 | Segmentation scenarios | Complete |
| 8 | Kubernetes private API access | Planned |
| 9 | Kubernetes private services and DNS | Planned |
| 10 | Failure engineering I | Planned |
| 11 | Failure engineering II | Planned |
| 12 | Automation I | Planned |
| 13 | Automation II | Planned |
| 14 | Final documentation | Planned |

Progress is tracked in docs/PROJECT_PROGRESS.md and only records verified work.
