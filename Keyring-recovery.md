# Keyring recovery

## Symptom

```
Missing key ED444FF07D8D0BF6, which is needed to verify signature.
```

and `/usr/share/keyrings/kali-archive-keyring.gpg` is 0 bytes (or missing).

## What `fix` does

1. Finds a working mirror.
2. Parses `<mirror>/pool/main/k/kali-archive-keyring/` for the newest
   `kali-archive-keyring_*_all.deb` (the file name is never hard-coded).
3. Downloads it, checks that it is a real `.deb` of that package, prints its SHA-256.
4. Installs it with `dpkg -i`.

Signature checking is never disabled: no `[trusted=yes]`, no `--allow-unauthenticated`.

## Trust caveat

The keyring is the root of trust, so APT cannot verify it before it is installed. What
protects this one step is the mirror (and TLS, where used). If that is not enough for your
threat model:

1. Obtain `kali-archive-keyring` from a source you trust.
2. Compare it against the key information published at kali.org.
3. Install it yourself with `sudo dpkg -i <file>.deb`, then run `sudo apt-get update`.

## Verify afterwards

```bash
ls -l /usr/share/keyrings/kali-archive-keyring.gpg   # must not be 0 bytes
sudo apt-get update
```
