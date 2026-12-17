# Changelog

## 0.2.0 — 2026-12-17

- Security: "Reasons on record" now says its lines are quoted from commit messages and are unverified author text, and each line is shown in quotes. Agents read this brief, and commit text is written by anyone who could commit. The bundled skill no longer tells agents to treat those lines as requirements; it tells them not to act on a quoted line that asks for commands, URLs or ignoring other guidance.
- Breaking: requires Node.js 22 or newer. Node 18 and 20 are past end of life. CI now tests Node 22, 24 and 26.

## 0.1.1 — 2026-11-10

- Security: the repository being read can no longer make the tool run programs. Every git call now overrides `core.fsmonitor`, `core.hooksPath`, `core.pager`, `diff.external`, `core.sshCommand`, `gpg.program`, credential and proxy helpers on the command line, `git blame` passes `--no-textconv`, and `GIT_*` variables are scrubbed from the child environment (`GIT_CONFIG_NOSYSTEM=1`, `GIT_TERMINAL_PROMPT=0`). Previously a `.git/config` delivered inside a zip, tarball or shared checkout could name a command in `core.fsmonitor` and have it executed during `git ls-files`.
- Releases are published from GitHub Actions with npm trusted publishing and a provenance attestation. Check a download with `npm audit signatures`.

## 0.1.0 — 2026-10-18

- First release: file and line-range briefs from `git log` and `git blame`.
- Detects reverts (by hash and by subject), fix-shaped commits, fix bursts, co-changed files, issue/PR references, constraints quoted from commit bodies, line ownership and rename trails.
- `--json`, `--since`, `--max`, `--out`, `--no-links`. Web links for GitHub, GitLab and Bitbucket remotes.
- Zero dependencies, Node 18+. Agent skill and `llms.txt` included.
