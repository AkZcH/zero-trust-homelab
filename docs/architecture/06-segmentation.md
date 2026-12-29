# 06. Device segmentation

## Goal
Give different client devices different access, and prove each boundary with a live
allowed test and a live denied test.

## Design (`policies/03-segmentation.hujson`)
| Device | Identity | Can reach |
|---|---|---|
| `phone-oneplus` | user-owned, matched by `autogroup:member` | SSH (tcp 22) to `lab-wsl`; Kubernetes API (tcp 6443) on `172.19.0.0/16` |
| `tab-galaxy` | tagged `tag:viewer-client` | Kubernetes API (tcp 6443) only |
| `lab-wsl`, `router-kind` | tagged servers | nothing outbound |

A tagged device is no longer an `autogroup:member`, so tagging the tablet removed
its member grants and left only the grant written for its tag.

## Change order
1. Declare `tag:viewer-client` and its grant, with tests, and save (tablet still a member).
2. Then tag the tablet in the console. Tagging could only narrow access, not lock it out.

## Verification (2026-12-29)
| Test | Expected | Result |
|---|---|---|
| tablet to kind API `https://172.19.0.2:6443/version` | allowed | version JSON returned |
| tablet to `lab-wsl:22` (`nc -vz -w 8`) | denied | timeout |
| phone to `lab-wsl:22` (`nc -vz -w 8`) | allowed | connection succeeded |
| phone to kind API | allowed | version JSON, exit 0 |

The phone result is the control: the port is open, and only the tablet is blocked.

## Rollback
Remove the tag from `tab-galaxy` (console, Edit ACL tags) and paste
`policies/02-least-privilege.hujson` into the JSON editor.

## Lessons
- A browser test of port 22 is invalid: Chrome blocks port 22 locally
  (`ERR_UNSAFE_PORT`), so it proved nothing. Use `nc` from Termux instead.
- Under least privilege, `tailscale status` on `lab-wsl` no longer lists `router-kind`
  (no rule connects them). Absence from the peer list is not an outage. Verify with a
  real flow (kind API request from the phone).
- Policy tests with an IP source resolve to the device's current tags, so tests for a
  not-yet-tagged device must use the tag as the source.
- Wrong earlier claim corrected (commit b89732f): tagging did not disable key expiry on
  `lab-wsl`, `router-kind` or `tab-galaxy`.
