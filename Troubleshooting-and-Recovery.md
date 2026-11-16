# Troubleshooting and Recovery

## Is it working?

```sh
blockadsctl status
blockadsctl test doubleclick.net                       # should say blocked
sudo /usr/lib/blockads-linux/blockads-fw status        # firewall state (works without sudo, with less detail)
sudo /usr/lib/blockads-linux/blockads-fw doctor        # read-only checks of the whole setup
journalctl -u blockadsd.service -u blockads-update.service -b
```

The tray icon is green while protected, yellow when something needs attention (for example partial protection), grey while paused and red when protection is off.

## Diagnostics report

Advanced → *Save diagnostics…* in the GUI, or `blockadsctl diagnostics`. It writes a local JSON file with versions, status, the firewall state and recent errors (no query log). Nothing is sent anywhere; attach it to an issue if you want help. If you found a security problem, use the private [vulnerability report](https://github.com/MateusBMP/blockads-linux/security/advisories/new) instead of an issue (see [[Security]]).

## Common situations

| Symptom | Cause and fix |
|---|---|
| Status "partial", DoT warning | systemd-resolved uses `DNSOverTLS=yes`, so its queries bypass the filter. Turn DoT off in resolved, or use DNS over TLS in blockads-linux instead. |
| Browser bypass warning on Home | A browser contacted DNS-over-HTTPS servers. Turn on the DoH blocklist, or turn off "secure DNS" in the browser. |
| IPv6 "degraded" | `::1` missing, no ip6tables `nat`, or no listener on `[::1]:153`. IPv4 is still filtered; IPv6 DNS is not. |
| Service fails to start | Port 153 taken, an invalid `firewall.conf`, or the redirect could not be verified. See `journalctl -u blockadsd.service` and `blockads-fw doctor`. DNS still works unfiltered. |
| Containers not filtered | Turn on the bridge redirect (see [[Configuration#containers-and-vms-bridge-redirect]]). |
| Unit failed after repeated errors | Click *Retry* in the tray, or `sudo systemctl reset-failed blockadsd.service && sudo systemctl start blockadsd.service`. |

## Emergency recovery

If DNS does not work and you suspect blockads-linux, remove its firewall rules. Any one of these works:

```sh
sudo /usr/lib/blockads-linux/blockads-fw revert --all-backends
# without Python:
sudo sh /usr/lib/blockads-linux/blockads-fw-emergency.sh
# or stop the service (the stop hooks revert):
sudo systemctl stop blockadsd.service blockadsd.socket
```

Do not name `blockadsd-ipv6.socket` in a stop command: on a boot with `ipv6.disable=1` it is not loadable and systemd rejects the whole job. It stops together with `blockadsd.socket` anyway.

The rules are never saved, so a **reboot always clears them**. If you saved your firewall with `netfilter-persistent save` or similar while protection was on, remove the `BLOCKADS_` lines from `/etc/iptables/rules.v4`/`rules.v6` (or `iptables.rules`, `/etc/sysconfig/iptables`); uninstall warns about this.
