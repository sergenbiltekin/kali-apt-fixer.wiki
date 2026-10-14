# Corporate proxy and firewall

## What you may see

| `diagnose` status | What it means | Typical cause |
|---|---|---|
| `CONN_RESET` | TCP connects, then the TLS handshake is reset | SNI-based filtering of `http.kali.org` / `kali.download` |
| `PROXY_BLOCK` | HTTP 200 with an HTML page instead of a signed `InRelease` | Web filter category (e.g. "hacking") |
| `TLS_CERT` | Certificate rejected | A TLS-inspecting proxy re-signs traffic with a corporate CA |
| `DNS_FAIL` / `TCP_FAIL` / `TIMEOUT` | Name does not resolve / port blocked / no answer | DNS filtering, egress firewall |

## What the tool does

`fix` tests the configured mirrors in order and uses the first one that returns a valid,
PGP-signed `InRelease` **and** serves real package data. Mirrors that are blocked are skipped.

## When it is not enough

- **Every mirror is blocked:** ask for an internal mirror or an allow-list entry, then use
  `--mirror <url>` or set `MIRRORS`.
- **TLS inspection (`TLS_CERT`):** install the corporate root CA into the system trust
  store (`/usr/local/share/ca-certificates/` then `sudo update-ca-certificates`). The tool
  never uses `curl -k` and neither should you.
- **A proxy is required:** export `http_proxy` / `https_proxy` and keep them through sudo:

  ```bash
  sudo -E kali-apt-fixer fix
  ```

  For apt itself, put `Acquire::http::Proxy "http://proxy:3128";` in a file under
  `/etc/apt/apt.conf.d/`. The tool does not manage `Acquire::*` settings.
- **Authenticated proxy:** not handled; configure credentials yourself.
