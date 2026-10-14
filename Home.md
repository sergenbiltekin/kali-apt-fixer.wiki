# kali-apt-fixer wiki

Practical guides for the problems [kali-apt-fixer](https://github.com/sergenbiltekin/kali-apt-fixer)
detects and fixes. The README covers install and usage; these pages cover *why* things
break and what to do when the tool alone is not enough.

## Guides

- [[Corporate proxy and firewall]] - block pages, TLS resets, TLS inspection
- [[Cloudflare 403 on package downloads]] - the WAF case after the http.kali.org redirect
- [[Keyring recovery]] - empty keyring, "Missing key", manual verification
- [[Duplicate sources]] - "Target ... is configured multiple times"
- [[FAQ]]

## Quick start

```bash
sudo kali-apt-fixer diagnose
sudo kali-apt-fixer fix --dry-run
sudo kali-apt-fixer fix
```

Found something the tool does not detect? Open an
[issue](https://github.com/sergenbiltekin/kali-apt-fixer/issues/new/choose) with the
redacted `diagnose` output.
