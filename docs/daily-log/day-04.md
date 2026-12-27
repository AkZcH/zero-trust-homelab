# Day 4: subnet routing

## Decisions

- The subnet router is a container attached to the Docker kind network, defined in config/subnet-router/compose.yaml. It runs in userspace mode, so it needs no extra Linux capabilities.
- No auth key is used. Login is interactive and the state lives in a Docker volume.
- The tablet was renamed to tab-galaxy to follow the naming convention.
- The intermittent lab-wsl control-connection stalls are tracked as an open issue instead of blocking the milestone, because they do not affect the router.

## Observations

- Docker Desktop's networks live in a separate network namespace from Ubuntu, so lab-wsl could not reach the kind subnet. Always verify reachability from the router before advertising a route.
- Advertised routes need manual approval in the admin console.
- Android clients accept advertised routes automatically. Linux nodes only use them with --accept-routes, so the health warning about it is expected.
- lab-wsl's control connection stalls in bursts. MTU, DNS and basic connectivity were ruled out.

## Open items

- Root cause of the lab-wsl control-connection stalls (monitor planned for Day 12).
- Every tailnet device can currently reach the whole kind subnet. Grants on Days 6 and 7 restrict this.
- A safe way to start the router unattended (one-time auth key kept outside the repo).
