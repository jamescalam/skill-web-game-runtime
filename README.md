# Web game runtime

An agent skill for building or diagnosing a browser game's loading, controls, render loop, WebGL2 or WebGPU fallback, and frame pacing. Use it for startup failures, input lag, missed frames, or comparing two builds fairly.

[Read the skill](web-game-runtime/SKILL.md)

## What it covers

| Section | What an agent does |
|---|---|
| Get to the first playable frame | Finds the first failed resource, times each startup stage, checks the real backend and fallback |
| Keep movement stable | Samples input apart from rendering, caps catch-up after a stall, resets time on resume |
| Diagnose a slow view | Pins the build, alternates timing pairs, reports median and p99, counts draws per pass |
| Make comparisons reproducible | Checks the host is quiet and each port serves the intended bundle, proves the effect is in frame, bisects with URL switches |

## Install

Copy the `web-game-runtime` folder into your agent's skills directory (for Claude Code, `~/.claude/skills/`), start a new session, and ask for `web-game-runtime`.

## Check and release

```bash
npx -y spacesheep@latest skills lint
```

Each `v<major>.<minor>.<patch>` tag becomes a GitHub release once the check passes, with its notes from [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE)
