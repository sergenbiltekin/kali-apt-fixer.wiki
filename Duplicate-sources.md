# Duplicate sources

## Symptom

```
W: Target Packages (main/binary-amd64/Packages) is configured multiple times in
   /etc/apt/sources.list:2 and /etc/apt/sources.list.d/kali.sources:1
```

## Cause

The same repository is defined in two places, for example the legacy
`/etc/apt/sources.list` and the deb822 `/etc/apt/sources.list.d/kali.sources`.

## What `fix` does

- Keeps one definition (`kali.sources` if present) and rewrites it for the chosen mirror.
- Disables the others instead of deleting them: legacy lines are commented out with a
  `# kali-apt-fixer disabled (duplicate):` marker, deb822 stanzas get `Enabled: no`.
- Merges repeated lines for the same type and suite, keeping all components.
- Leaves non-Kali entries alone.

Everything is backed up first under `/etc/apt/kali-apt-fixer-backup/`. Undo with:

```bash
sudo kali-apt-fixer restore
```
