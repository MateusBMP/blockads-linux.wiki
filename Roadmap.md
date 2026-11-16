# Roadmap

| Milestone | Status |
|---|---|
| M0 Spikes: iptables, sockets, sandbox and harness checks on every target | done |
| M1 Filter engine: parser, rules, matcher, catalog, Go oracle parity | done |
| M2 Resolver: transports (UDP, TCP, DoT, DoH), upstream policy, cache | done |
| M3 Updater, query log, statistics, settings | done |
| M4 Root helper `blockads-fw` and emergency script | done |
| M5 System integration: units, socket activation, D-Bus, polkit, `blockadsctl`, bridge redirect | done |
| M6 GUI: all pages, tray, wizard, themes, charts, i18n | done |
| M7 Extras: trusted networks, notifications, bypass warnings, Android importer, diagnostics, pt_BR | done |
| **M8 Packaging**: Arch PKGBUILD, Debian/Ubuntu `.deb`, `make install/uninstall` with manifest and rollback | **next** |
| M9 Hardening and release: fuzzing, man pages, security review, release checklist | planned |
| M10 Optional: DoQ/DoH3 (aioquic), GeoIP destinations map from a user-provided database | planned |

Still open from earlier milestones: manual checks with a real desktop and polkit agent; `SetPreferredIp` and filter rollback in the D-Bus API and GUI; a DNS latency test; and VM checks for networkd-only hosts, pinned flows with pre-existing nat rules and over IPv6, a full-tunnel VPN on a trusted network, and per-link DNS over TLS in systemd-resolved.

## Not planned

| Feature | Why |
|---|---|
| HTTPS filtering, cosmetic rules, scriptlets | Need a trusted MITM root CA (insecure) |
| Telemetry, DNS leak test, remote catalog sync, pre-compiled lists | Send data to third parties |
| Per-app firewall and statistics | Linux has no stable per-app identity at the iptables level |
| TUN mode, WireGuard, proxies, Tailscale integration | Out of scope |
