# Tailscale architecture and first node

## How it works

| Concept | Summary |
|---|---|
| Control plane | Tailscale's coordination server. It authenticates devices, distributes public keys, endpoints, access policy and DNS settings. It does not carry your traffic. |
| Data plane | Encrypted WireGuard tunnels between devices. Traffic flows peer to peer when possible. |
| WireGuard | The tunnel protocol. Each node has a keypair. The public key is shared via the control plane, and the private key never leaves the node. tailscaled runs WireGuard in userspace and exchanges packets with the tailscale0 virtual interface. |
| NAT traversal | Nodes discover their public endpoints and try to open a direct path through their NATs (hole punching). |
| DERP | Tailscale's relay servers. If no direct path works, encrypted WireGuard packets are relayed over HTTPS. Relays cannot read the traffic. Traffic can later upgrade to a direct path. |
| Device identity | A device is identified by its node key and tied to the user who authenticated it (or to tags, covered later). |
| Authentication | Browser login through an identity provider. Node keys expire (180 days by default) and must be renewed. |
| Tailnet | The private network of all your devices. Addresses come from 100.64.0.0/10 (IPv4) and fd7a:115c:a1e0::/48 (IPv6). |

## What we built on Day 2

- Added the official Tailscale apt repository and installed version 1.106.6.
- tailscaled is enabled and active under systemd.
- The node is named lab-wsl and has a tailnet IPv4 address in 100.64.0.0/10.
- The virtual interface tailscale0 is up.

## Network path findings (tailscale netcheck)

| Result | Value | Meaning |
|---|---|---|
| UDP | works | Direct WireGuard paths are possible |
| IPv4 | yes | Public IPv4 endpoint available |
| IPv6 | no | No IPv6 connectivity |
| MappingVariesByDestIP | true | The NAT picks a different public port per destination, so hole punching is harder and relay fallback is likely |
| Nearest DERP | Mumbai, 24 ms | Relay latency if a direct path is not possible |

## WSL2 considerations

- WSL2 sits behind its own NAT on top of the normal home or ISP NAT. This makes direct connections harder.
- /dev/net/tun and systemd are available, so tailscaled runs normally.

## Not yet verified

- Whether peers connect directly or through DERP. This needs a second node (Day 3).
