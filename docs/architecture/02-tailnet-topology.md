# Tailnet topology and naming

## Nodes

| Name | Role | OS | Network |
|---|---|---|---|
| lab-wsl | Lab host (WSL2 on the laptop) | Linux | Home network, behind WSL NAT and a router NAT |
| phone-oneplus | Remote client | Android | Mobile data |
| tab-galaxy | Remote client | Android | Varies |
| router-kind | Subnet router for the kind network | Linux (container) | Docker Desktop, kind network |

## Naming convention

Names follow `<role>-<device>` (for example lab-wsl, phone-oneplus). Names are set in the admin console so the device cannot rename itself.

## MagicDNS

- MagicDNS is enabled tailnet-wide. Short names resolve from WSL (getent hosts phone-oneplus works).
- Full names have the form `<name>.<tailnet>.ts.net`. The tailnet name is intentionally not recorded in this repo.

## Connection path test

Test: tailscale ping from lab-wsl to the phone, with the phone on mobile data.

| Result | Value |
|---|---|
| Path | Every reply via DERP relay (Mumbai) |
| Direct connection | Not established after 10 pings |
| Latency | 92 to 260 ms (variable) |

This matches the netcheck result (NAT mapping varies by destination). Traffic is still end-to-end encrypted over the relay.

Open question: which side prevents the direct path, the laptop's network or the phone's mobile carrier network? Not yet tested.

## Data plane test

- Served a test page from lab-wsl with python http.server, bound to the tailnet address only (not 0.0.0.0).
- Fetched it from the phone over the tailnet and got HTTP 200.
- The server saw the phone's tailnet address as the request source, which is the basis for identity-based policy.
- A first attempt failed because of a mistyped address (10.x instead of 100.x), not a network fault.

## Decisions and deferrals

- ACL tags are deferred to Day 6. Tags require tagOwners in the policy file, so they belong with the policy work.
- The Windows host was not added as a node. It remains an option for later.
- Current tailnet policy is the permissive default. It is tightened on Day 6.
