# Day 3: tailnet topology, naming and MagicDNS

## Decisions

- The phone was chosen as the second node because it sits on a different network, which makes it a real test of NAT traversal.
- Naming convention is role-device (lab-wsl, phone-oneplus), set in the admin console.
- ACL tags moved to Day 6, because tags need tagOwners in the policy file.
- The test web server was bound to the tailnet address only, never 0.0.0.0.

## Observations

- Every packet to the phone went through the Mumbai relay. No direct path was established after 10 pings.
- MagicDNS resolves short names from WSL without extra configuration.
- Renaming a machine only takes effect after Edit machine name is used and saved in the console.
- A failed first web test was caused by a mistyped address, not a network fault.

## Open items

- Find out which side blocks the direct path (laptop network or mobile carrier). Planned for the DERP experiments.
- The Windows host was not added as a node.
