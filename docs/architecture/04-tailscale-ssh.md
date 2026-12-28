# Tailscale SSH

## How it works

With Tailscale SSH enabled, tailscaled on the target answers SSH connections that arrive on its tailnet address. Authentication uses the device identity of the connecting node, not SSH keys or passwords. The tailnet policy (the ssh rules) decides who may connect as which local user.

## Setup on lab-wsl

- Enabled with: sudo tailscale set --ssh
- Confirmed in the node preferences (RunSSH is true).
- No sshd is involved. Nothing listens on port 22 in WSL (checked with ss before and after enabling).

## Client setup on phone-oneplus (Termux)

1. Install Termux from F-Droid or GitHub releases (the Play Store build is outdated).
2. pkg update failed because the default mirror was out of sync (the files it served had unexpected sizes). Fixed by running termux-change-repo and choosing the single default (official Cloudflare-cached) mirror.
3. openssh then failed to run because it needed a newer libcrypto than the installed one. Cause: a partial install on an outdated base. Fixed with pkg upgrade -y.
4. Connect with: ssh akshat@lab-wsl

## Verification

- Connected from phone-oneplus to lab-wsl and ran whoami and hostname. No key or password was requested.
- The first connection showed an extra identity check (the policy default is check mode), which delayed the session by about 45 seconds until it was approved.
- Server log evidence (account, addresses and tailnet name redacted):

        handling conn: <phone address>:<port> -> akshat@<lab-wsl address>:22
        access granted to <account> as ssh-user "akshat"
        audit: SSH login: user=akshat uid=1000 from=<phone address> ts_user=<account> node=phone-oneplus.<tailnet>.ts.net.

- A harmless "input/output error" line appears when a session ends. It is the terminal closing.

## Security notes

- No SSH keys, no passwords, no exposed port.
- Access is limited to devices on the tailnet that match an ssh rule.
- Current policy is the permissive default: any of my own devices can SSH to any other as a normal user. Anyone holding an unlocked, logged-in phone has the same access. Restricting this is part of Days 6 and 7.
- Node key expiry and the periodic identity re-check limit the damage of a stale session.
