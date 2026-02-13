# Roadmap

This roadmap is intentionally practical: focus on reliability first, features second.

## Now (Beta hardening)
- Improve error messages (TLS/SNI/handshake failures)
- Better connectivity state detection (CONNECTING/ONLINE/DEGRADED/OFFLINE)
- Safer defaults and clearer “what to do next” guidance
- More automated diagnostics bundle (export logs + environment info)

## Next (Feature expansion)
- Support more link types:
  - `vmess://`
  - `trojan://`
  - `ss://` (Shadowsocks)
- Multiple profiles (save/select/rename)
- Better routing options (basic rules without overwhelming the UI)

## Later (Advanced)
- REALITY support (where possible)
- More XTLS options
- Advanced routing (domain/IP rulesets)
- Cross-desktop system proxy support beyond GNOME (KDE, etc.)
- Packaging:
  - AppImage (recommended)
  - .deb builds for Ubuntu/Debian

## Non-goals (for now)
- Becoming a full “mega client” with 500 toggles
- Supporting every exotic transport immediately
