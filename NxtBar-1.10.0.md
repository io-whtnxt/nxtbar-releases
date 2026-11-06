# NxtBar 1.10.0

## Tunnels section

- New per-host **Tunnels** dropdown (Settings → host → Popover): every SSH forward and Cloudflare tunnel on that host with live health — collapsed `N up / total` header, down-first rows, Docker-style green **running** / red **down** chips, probe detail on hover. Renders only where the host reports tunnels.
- The Pro reports its systemd tunnels plus a dial of each forward's local port; the Studio script discovers launchd forwards at runtime; a Mac running the app reports its own tunnels the same way. Disabled or absent tunnels are omitted, never shown down.

## Inference Speed honesty

- The Inference Speed row no longer repeats lifetime averages (`PP … avg`) while idle — live numbers only, and the row hides when nothing is working.
