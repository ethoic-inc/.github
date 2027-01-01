# Notes for AI assistants (Claude Code and Codex)

- This repo only holds the public organization profile: `profile/README.md` is what github.com/ethoic-inc shows.
- Use wording that already appears on ethoic.com. Do not invent facts, customers, numbers or claims.
- The public contact address is hello@ethoic.com. Do not add personal addresses or private company details.
- Work on a branch (`claude/<topic>` or `codex/<topic>`) and merge by pull request.

## Release (autonomous release rule)
Merging to main deploys: yes. GitHub shows `profile/README.md` on github.com/ethoic-inc as soon as it reaches `main`; other files publish nothing.
- **Before:** record `git rev-parse origin/main`.
- **Deploy:** merge the PR to `main`.
- **Health check:** `curl -fsS -m 10 https://github.com/ethoic-inc | grep -F 'Useful intelligence. Human control.' >/dev/null` exits 0.
- **Rollback:** open and merge a revert PR on `main`.
