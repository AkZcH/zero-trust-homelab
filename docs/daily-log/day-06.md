# Day 6: zero-trust baseline, tags and policy as code

Date: 2026-12-28

## Objective
Replace the default allow-all tailnet policy with least-privilege rules kept in the repo.

## Done
- Backed up the default policy as the rollback point.
- Declared `tag:lab-host` and `tag:subnet-router`; tagged `lab-wsl` and `router-kind`.
- Added a tagged-host SSH rule before tagging, to avoid losing SSH to `lab-wsl`.
- Replaced allow-all with two grants (members to SSH on lab host, members to kind API on 6443) plus built-in policy tests.
- Verified two allowed flows and two denied flows from `phone-oneplus`.

## Verification
- SSH phone to `lab-wsl`: works after tagging and after least-privilege.
- Kubernetes API via `router-kind` (172.19.0.2:6443): works.
- `lab-wsl:8080` and `172.19.0.2:80`: time out (curl exit 28), so dropped by policy.

## Issues and learnings
- `lab-wsl` kept showing the old owner until `tailscaled` was restarted. Likely the
  open control-stall incident (stale view of control updates).
- `router-kind` updated its tag display within minutes; `lab-wsl` took longer.
- Tagged devices lose user ownership. I expected key expiry to switch off on tagging;
  it did not (checked on Day 7: lab-wsl and router-kind kept a ~6 month expiry).

## Commits
- 6f5c218 back up default policy
- 2f6f248 tags and tagged-host SSH rule
- 1c9d754 least-privilege grants and tests
- 5eb3490 policy architecture doc

## Open items
- Router needs an unattended login method (auth key or OAuth client), now that it is tagged.
- lab-wsl control stalls remain unexplained.
- kubectl not yet installed in WSL (needed Day 8).
