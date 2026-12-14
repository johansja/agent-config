---
description: "Verify this repo's artifacts against the installed agents (pi, opencode, Claude Code); report drift; bump the README sync marker when done."
argument-hint: "[agent to focus on (default: all)]"
---

Sync audit — run when an agent updates, or on request. The repo is the source of truth for pi / opencode / Claude Code artifacts; find it by resolving a deployed symlink, e.g. `readlink ~/.claude/commands/sync-audit.md`. Work from that directory.

1. **Versions** — `pi --version`, `opencode --version`, `claude --version`. Compare against the "Verified working against …" line in README.md. All equal → nothing to do; stop.
2. **Extension tests** — `node --test pi/*.test.mjs`; must stay green.
3. **pi CHANGELOG since the marked version** — `~/.pi/agent/install/releases/$(cat ~/.pi/agent/install/current-version)/node_modules/@earendil-works/pi-coding-agent/CHANGELOG.md`. For each new extension event, tool API, or default-behavior change: adopt (like the notify-* adoption of `ui_prompt_start/end`), or confirm not applicable. Upstream-symlinked example paths (questionnaire.ts, subagent/) must still exist at the README's documented locations.
4. **Subagent schemas** — `pi/agents/*.md` vs pi's current example agents; `opencode/agents/review.md` vs opencode's agents docs; `claude/agents/review.md` vs Claude Code's subagent docs. Verify against each agent's own current docs (web), never recall.
5. **Deployment health** — broken symlinks: `find ~/.config/opencode ~/.claude ~/.pi/agent ~/.agents -type l ! -exec test -e {} \; -print`. Also: in-repo-but-not-deployed and deployed-but-not-in-repo files across extensions, agents, skills, commands. Every entry in a deployed dir (prompts, agents, skills, commands, bin) must be a symlink resolving inside this repo — flag real files and foreign targets (e.g. symlinks into `$(npm root -g)` package examples) as unmanaged drift. Exclusions: vendor-managed files — see README § Extensions (pi) and § Skills (shared); sanctioned foreign targets: `~/.claude/skills/*` → `~/.agents/skills/*` (vendored skills; Claude Code only reads `~/.claude/skills/`). Check the inverse too — every skill dir in `~/.agents/skills/` must have a counterpart symlink in `~/.claude/skills/`, every repo skill in `skills/` must be deployed to all three of `~/.agents/skills/`, `~/.claude/skills/`, and its agent dirs (minus the plugin-covered skills README § Skills (shared) keeps out of `~/.claude/skills/`; flag those if linked there), every repo command in `commands/` must be deployed to all three command dirs (minus the Claude Code exception in README § Commands (shared)), and every vendored skill dir must have a row in README § Skills (shared)'s reinstall-sources table.
6. **Reference links** — every URL in README § References returns HTTP 200: `curl -sILo /dev/null -w "%{http_code}\n"`.
7. **Bump the marker** — update the README "Verified working against …" line to the audited versions and today's date.

Report deltas only. Fix what the audit surfaced; leave unrelated drift alone.
