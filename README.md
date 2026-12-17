# Spacesheep multiplayer

Build or debug real-time multiplayer in Spacesheep Worker spaces. Use for room joins, independent player movement, shared interactions, late joins, reconnects and host changes across clients.

[Read the skill](multiplayer-skill/SKILL.md)

## Install

Copy the whole `multiplayer-skill` folder into your agent's skills directory (for Claude Code, `~/.claude/skills/`). Start a new session and ask for multiplayer help, or invoke `$multiplayer-skill`.

## What it covers

| Area | What it teaches |
|---|---|
| Rooms | One shared default room per space, `?room=` for private matches, invites from inside an embedded frame |
| Relay | Welcome and host messages, direct messages, validating peers, pose cadence at low frame rates |
| State | Snapshots for late joiners, host handoff, persistence, reconnects |
| Rendering | Lit remote avatars, a preallocated remote light, torch beams seen end-on |
| Testing | Two-client and cross-room checks, a pose-only ghost for GPU timing, p99 against the live build |

## Check it

```bash
npx -y spacesheep@latest skills lint
```

## Release

Add a `CHANGELOG.md` section, then tag `v<major>.<minor>.<patch>` and push the tag. `.github/workflows/release.yml` checks the skill and makes the release.
