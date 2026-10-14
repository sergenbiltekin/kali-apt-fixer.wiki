# Cloudflare 403 on package downloads

## Symptom

`apt update` may succeed, but `apt install` / `apt upgrade` fails on specific packages with
HTTP 403 from `kali.download`, and a page titled "High Security Alert".

`http.kali.org` answers with a 302 redirect to a mirror (often `kali.download`). Your
network or the CDN's WAF can allow the redirect and the index files while blocking
particular package downloads.

## How kali-apt-fixer detects it

After checking `InRelease`, the tool makes a real range request for a package file
(`kali-archive-keyring_*_all.deb`). A 403 whose body looks like a WAF page is reported as
`WAF_403`, and that mirror is **rejected** even though its `InRelease` is valid.

## What to do

- Run `sudo kali-apt-fixer fix`; it moves to the next mirror that really serves packages.
- Pin one with `--mirror <url>` if you know a good one.
- If the block is on your side, the same mirror will keep failing: ask for an exception.
