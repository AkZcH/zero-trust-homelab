# 05. Zero-trust policy: tags, grants and tests

## Goal
Replace the default allow-everything tailnet policy with least-privilege rules,
managed as a file in this repo (`policies/`) and checked by built-in tests.

## Concepts
- **Tag**: a role label on a machine (for example `tag:lab-host`) instead of an owner.
  Rules written against roles keep working when IPs or devices change.
- **Two steps to use a tag**: declare it in `tagOwners` (policy), then attach it to a
  machine (console: Edit ACL tags).
- **Grant**: allows a source to reach a destination on given ports. Anything not
  granted is denied.
- **Policy tests**: assertions in the policy file. The console refuses to save a
  policy that fails its own tests.

## Tags
| Tag | Applied to | Meaning |
|---|---|---|
| `tag:lab-host` | `lab-wsl` | server that accepts Tailscale SSH |
| `tag:subnet-router` | `router-kind` | subnet router for the kind network |

The phone and tablet are personal devices acting as the user, so they stay
user-owned and are matched by `autogroup:member`.

## Rules in force (`policies/02-least-privilege.hujson`)
| Source | Destination | Allowed |
|---|---|---|
| members | `tag:lab-host` | tcp 22 (Tailscale SSH, check mode, non-root users) |
| members | `172.19.0.0/16` (kind network via `router-kind`) | tcp 6443 (Kubernetes API) |
| anything else | anything | denied |

Tagged servers initiate nothing: `lab-wsl` and `router-kind` have no outbound grants.

## Verification (2026-12-28)
| Test | Expected | Result |
|---|---|---|
| phone SSH to `lab-wsl` | allowed | passed (hostname and user printed) |
| phone to kind API `172.19.0.2:6443` | allowed | passed (Kubernetes v1.34 JSON, exit 0) |
| phone to `lab-wsl:8080` | denied | timeout, curl exit 28 |
| phone to `172.19.0.2:80` | denied | timeout, curl exit 28 |

A timeout (exit 28) means the policy dropped the packet. A refused connection
(exit 7) would mean the packet reached the machine.

## Change order that avoided a lockout
1. Back up the default policy (`00-default-policy.hujson`).
2. Declare tags and add an SSH rule for `tag:lab-host` before tagging anything
   (`01-tags-baseline.hujson`), because tagging removes user ownership and the old
   `autogroup:self` SSH rule would stop matching `lab-wsl`.
3. Tag `router-kind`, check the route stays approved, then tag `lab-wsl`, and check SSH.
4. Replace allow-all with grants and tests (`02-least-privilege.hujson`).

## Rollback
Paste `policies/01-tags-baseline.hujson` (allow-all kept, tags defined) or
`policies/00-default-policy.hujson` (original default) into the console JSON editor
and save. Tags can stay attached; they are inert under allow-all.

## Trade-offs and notes
- Tagged devices lose user ownership. Key expiry was expected to switch off when
  tagging, but in the console lab-wsl, router-kind and tab-galaxy all kept an expiry
  date about 6 months out after tagging (checked 2026-12-29). Expiry stays on, so
  tagged servers will need an unattended re-auth method before their keys expire.
- `lab-wsl` showed a stale view of its own tags until `tailscaled` was restarted.
  This matches the open control-stall incident (`incidents/2026-12-22-...`).
- Policy tests use device IPs as sources to keep personal emails out of the repo.
- `autoApprovers` is not used; the subnet route was approved by hand earlier.
