# Day 5: Tailscale SSH

## Decisions

- Tailscale SSH is used instead of a normal sshd, so there are no keys, no passwords and no listening port.
- The phone (Termux) is the SSH client, because it matches the goal of reaching the lab from a phone.

## Observations

- The server log records the connecting device, the Tailscale account, the local user and an audit line for each login.
- The first connection included an extra identity check (check mode), which delayed the session until it was approved.
- Termux needed two fixes: switching away from an out-of-sync mirror, and a full package upgrade to fix a library mismatch.
- A harmless input/output error line appears in the log whenever a session closes.

## Open items

- Restrict SSH to the intended devices and users with policy rules (Days 6 and 7). Today any of my devices can connect.
