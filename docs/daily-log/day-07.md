# Day 7: segmentation scenarios

Date: 2026-12-29

## Objective
Different access for different devices, proven with live allowed and denied tests.

## Done
- Pre-check: all devices fine; `router-kind` absent from `lab-wsl` peer list, explained
  by least-privilege policy and confirmed by a working kind API request.
- Declared `tag:viewer-client`, added its grant and tests, saved.
- Tagged `tab-galaxy`; tablet limited to the Kubernetes API.
- Live tests: tablet API allowed, tablet port 22 timeout, phone port 22 succeeds.
- Corrected the Day 6 docs claim about key expiry on tagged devices.

## Issues and learnings
- Chrome refuses port 22, so the first denied test was invalid; redone with `nc`.
- See docs/architecture/06-segmentation.md.

## Commits
- 86f1df3 segmentation policy
- b89732f key expiry docs correction

## Open items
- Unattended login method for the router.
- lab-wsl control stalls unexplained.
- kubectl not installed in WSL (needed Day 8).
