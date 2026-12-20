# Environment baseline

Verified on 2026-12-20 from the actual machine. Nothing here is assumed.

## Host and WSL2

| Item | Value |
|---|---|
| WSL version | 3.0.5.0 (kernel 6.18.58.1-microsoft-standard-WSL2) |
| Distro | Ubuntu 24.04.4 LTS |
| Init | systemd (PID 1), enabled in /etc/wsl.conf |
| Networking mode | NAT |
| WSL eth0 | 172.25.223.28/20, gateway 172.25.208.1 (dynamic, can change on reboot) |
| /dev/net/tun | present |
| CPU / RAM / swap | 12 CPUs / 3.8 GiB / 1 GiB |
| Disk | 946 GB available |

## Docker and Kubernetes

| Item | Value |
|---|---|
| Docker Desktop | engine 29.10.1, WSL integration enabled for Ubuntu |
| Docker CLI in WSL | /usr/bin/docker |
| kind cluster | homelab, one node (homelab-control-plane), kindest/node v1.34.0 |
| kind API server | bound to 127.0.0.1 only |
| kubectl in WSL | not installed |

## Observations

- The first Docker check failed because the Docker Desktop engine was not running. After it was started, docker and kind worked from WSL.
- Other workloads already run in Docker. They are out of scope and must not be disturbed.
- Existing Docker network subnets are still to be recorded before planning subnet routing.

## Constraints that shape the design

- One physical machine: any second node on this host is simulated distribution.
- WSL2 NAT means the WSL subnet is not stable and must never be hardcoded.
- RAM is limited (3.8 GiB), so extra containers and clusters need care.
