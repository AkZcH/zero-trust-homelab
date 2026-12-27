# Subnet routing: the kind network

## Goal

Make the kind Docker network reachable from tailnet devices that are not on it.

## Final design

| Item | Value |
|---|---|
| Router | router-kind, a Tailscale container (official image, userspace mode) attached to the Docker kind network |
| Definition | config/subnet-router/compose.yaml (no secrets in the file) |
| Advertised route | the kind network subnet (172.19.0.0/16), approved manually in the admin console |
| Clients | Android devices accept advertised routes automatically. Linux nodes need --accept-routes, which lab-wsl does not use |
| Identity | Interactive login. State is kept in a Docker volume |

## Failed first attempt: lab-wsl as the router

- We advertised the kind subnet from lab-wsl and approved it.
- Before testing from a client, we checked reachability from lab-wsl itself. The route to the kind node went out through the default gateway (via the Windows NAT), and an HTTPS request to the kind API server timed out.
- Cause: Docker Desktop runs its engine in a separate WSL distro with its own network namespace. The kind network does not exist from Ubuntu's point of view, so lab-wsl had no path into it.
- Impact: the route would have attracted traffic from clients and then dropped it.
- Fix: the advertisement was withdrawn (AdvertiseRoutes set to empty and confirmed null), and the router was moved into the kind network as a container.
- Lesson: before advertising a subnet, verify from the router itself that the subnet is reachable.

## Verification

- From the tablet (tab-galaxy), browsing to the kind node on port 6443 at the /version path returned Kubernetes version JSON (v1.34.0).
- This used the read-only version endpoint, which needs no credentials.

## Security notes

- Every device on the tailnet can currently reach the whole advertised subnet. This is tightened with grants on Days 6 and 7.
- The container uses userspace mode, so it needs no extra Linux capabilities and no /dev/net/tun.
- No auth key is stored anywhere.

## Known issues

- Without an auth key, the router restarted repeatedly until login was completed. See incidents/.
- lab-wsl shows intermittent control-connection stalls. See incidents/.
