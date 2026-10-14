# FAQ

**Does it send data anywhere?**
Only requests to the mirrors being tested (and redirect targets they send curl to).

**Does it ever disable signature checks?**
No. It never writes `trusted=yes` and never uses `--allow-unauthenticated`. It removes
those options from Kali entries if it finds them.

**Is running it twice safe?**
Yes. A second `fix` finds nothing to change and creates no new backup.

**How do I undo it?**
`sudo kali-apt-fixer restore` restores the first (original) backup. The original is never
overwritten; later runs add timestamped snapshots.

**Can I use my own mirrors?**
Yes: `MIRRORS="url url"` in the environment or in `/etc/kali-apt-fixer.conf`, or
`--mirror <url>`. Each one is validated before use.

**After `upgrade`, zsh prints `failed to load module zsh/complist`.**
Expected after a big upgrade in a session that was already open. Open a new terminal or
SSH session (or run `exec zsh`).

**Why does `diagnose` exit with 1?**
It found problems; that makes it usable in scripts.
