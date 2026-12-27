# Incident: router-kind restarted repeatedly before login

Status: resolved (cause of the restarts not fully confirmed)

## Expected behavior

The subnet router container logs in once and then stays running.

## Symptoms

- The node showed as offline in the tailnet.
- The container had 73 restarts in about 95 minutes (roughly one every 80 seconds).
- Every restart generated a new node key and a new login link, so links expired before they could be used.

## Evidence

- RestartCount was 73.
- The container was not OOM-killed, and the exit code after a manual stop was 0.
- One registration attempt failed with "unexpected EOF" (see the lab-wsl control connection incident).
- After login was completed quickly, restarts stayed at 0 and the node stayed online.

## Resolution

1. Stopped the container so it stopped creating new login links.
2. Started it and opened the fresh login link immediately.
3. Verified the node online, then verified routing from the tablet.

## Root cause

Not confirmed. The loop stopped only after login completed. The reason for the exits before login was not captured in the logs.

## Follow-up

- For unattended starts, use a one-time auth key supplied from outside the repository, never committed.
- Capture the container exit reason if it recurs.
