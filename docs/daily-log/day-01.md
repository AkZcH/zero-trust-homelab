# Day 1: environment discovery and project scaffold

## Decisions

- The repo is named zero-trust-homelab. Descriptive names were preferred over fancy ones.
- Only this project folder is a git repo. The parent lab folder is a plain directory and stays out of version control.
- The lab folder was renamed to fix a typo before any git history existed.

## Observations

- The first Docker check failed because the Docker Desktop engine was not running. WSL integration was already enabled.
- The kind cluster has a single node and its API server listens on 127.0.0.1 only, so it is not reachable from other machines.
- WSL uses NAT networking, so its subnet is dynamic and must not be hardcoded.
- The kind Docker network is 172.19.0.0/16, a candidate for subnet routing on Day 4.

## Open items

- Install kubectl in WSL before Day 8.
- Create the GitHub repository and push.
