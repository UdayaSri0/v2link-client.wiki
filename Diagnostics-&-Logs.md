# Diagnostics & Logs

## Where logs live
`~/.local/state/v2link-client/logs/`

Common files:
- `app.log` — application logs
- `xray_access.log` — Xray access log
- `xray_error.log` — Xray error log
- `xray_stdout.log` — captured stdout from xray process

## What to include in bug reports
- Desktop environment (GNOME/KDE/etc.)
- Distro + version
- `python --version`
- `xray version`
- The relevant log snippet around the failure

## Quick interpretation tips
- TLS/SNI mismatch often shows up as handshake failures or SSL EOF-like errors
- If the tunnel starts but browsing fails, check:
  - proxy ports
  - system proxy toggle
  - whether the remote server is reachable
