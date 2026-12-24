# my-roblox-skills

Roblox game development skills for Claude Code: 23 domain skills, a router
that picks between them, and a briefing that points every agent at them.

The 23 domain skills are the work of **[TabooHarmony](https://github.com/TabooHarmony)**,
copied unchanged from [roblox-brain](https://github.com/TabooHarmony/roblox-brain)
v3.0.1. See [Credits and license](#credits-and-license).

**Coming from 1.x?** Version 2.0.0 follows upstream's v3 rewrite, and eleven
skill names changed or went away: see [Renamed in 2.0.0](#renamed-in-200).

## Install

It lives in the `my-claude-skills` marketplace:

```sh
claude plugin marketplace add https://github.com/itzx2/my-claude-skills.git
claude plugin install my-roblox-skills@my-claude-skills
```

Restart Claude Code afterwards. It does not need the `my-claude-skills` plugin.
With both installed, `/my-claude-skills:ask-matt` hands Roblox questions to this
plugin's router.

Every skill is invoked through the plugin's namespace:
`my-roblox-skills:roblox-data`, `/my-roblox-skills:ask-roblox`.

## What it adds

- **`/my-roblox-skills:ask-roblox`**: a router. Describe the situation and it
  names the domain skills that fit, in order, with what each contributes. It
  carries what the skill descriptions leave out: which domain owns a question
  when two overlap, and which combinations common problems need. It is
  user-invoked, so the agent can suggest it but never starts it.
- **`/my-roblox-skills:setup-roblox-standards`**: writes this repo's own Roblox
  coding standards and routes every agent to them. It surveys the repo with one
  subagent per section, interviews you over what it found, and writes four
  sections: **architecture**, **trust boundary**, **player data** and **Luau
  style**. Each rule names a real path in your repo, says why and how a
  reviewer spots a break, and is marked *hard*, *judgement* or *mechanical*.
  The repo's practice wins on shape; the domain skills win on trust, authority,
  data-loss and cleanup defects, and every such clash is put to you.
  - **Where it writes**: into your existing standards doc, with
    `CODING_STANDARDS.md` created as a one-line pointer to it, or into a new
    `CODING_STANDARDS.md`. Root files are created only with your approval.
  - **Markers**: each section sits between
    `<!-- my-roblox-skills:<section>:start -->` and `…:end -->`. A rerun
    replaces only the text between them; everything outside stays unchanged.
  - **Wiring**: one pointer line in `AGENTS.md` (between
    `my-roblox-skills:standards` markers), an `@AGENTS.md` import in
    `CLAUDE.md` when you approve it, and the briefing below for subagents.
    `my-claude-skills:code-review` then reads the standards as the repo's
    coding standards, unchanged.

  It works alone; with `my-claude-skills` installed it interviews through
  `grilling` and writes with `writing-for-agents`. User-invoked.
- **The Roblox briefing**: a hook that runs at session start and again each
  time a subagent starts, because a subagent never sees the main session's
  start-up context. What it says depends on the folder:
  - **In a Roblox project**, the agent gets what every Roblox task needs: load
    the domain skills that own the task's questions, the ownership rules that
    settle which domain that is (including which actions need your yes first),
    a pointer to the router's `ROUTES.md` for groups and combinations when a
    task spans several domains, and the plugin's
    user-invoked skills. It points at the project's `CODING_STANDARDS.md`
    when the repo root has one, and otherwise suggests
    `setup-roblox-standards`. A subagent is also told to choose domains from
    its task when its brief names none.
  - **Anywhere else**, it gets a short pointer naming the user-invoked skills
    and the ask-before-irreversible-actions rule,
    because Roblox work also happens through a Studio MCP bridge with no
    repository open.

  A folder counts as a Roblox project when it or a parent up to the repository
  root holds `default.project.json` or another `*.project.json` (Rojo),
  `wally.toml`, `pesde.toml`, `rokit.toml`, `aftman.toml`, `foreman.toml`, or a
  saved place or model (`.rbxl`, `.rbxlx`, `.rbxm`, `.rbxmx`), or when `.luau`
  files sit within two levels of it. The skill count and the user-invoked
  skills come from the folders on disk, and the ownership rules are read from
  `ROUTES.md`, the one file both
  the router and the briefing use, so neither can drift from the other.
  Tested by `scripts/test-roblox-briefing.js` at the repository root.

## Skills

All 23 are model-invocable: the agent may load them itself.

**Core**: Luau and the foundations every game needs

- **roblox-luau**: task scheduling, coroutines, connections and leaks, metatables, buffers, types and strict mode.
- **roblox-architecture**: where code runs and loads: RunContext, script containers, startup order, require, Actors, packages, teleports and reserved servers.
- **roblox-networking**: remotes, replication, argument validation, hit checks, rate limits.
- **roblox-security**: hardening against exploits: duplication, economy, purchases, admin, place access, leaks, bans.
- **roblox-data**: DataStores, saves, leaderboards, MemoryStore, MessagingService, quotas.
- **roblox-performance**: lag, low FPS, memory, crashes on phones, load time, streaming.

**Gameplay**: what players see and control

- **roblox-building**: geometry, maps, props, generated and store assets, lighting, atmosphere, post effects.
- **roblox-physics**: ragdolls, knockback, network ownership, raycasts that miss, debris and contact cost.
- **roblox-npc-ai**: NPCs, bots and enemies: pathfinding, Humanoid movement, ownership, the cost of many NPCs.
- **roblox-camera**: occlusion, screen raycasts, shift lock, zoom, first person, shake, cutscenes, spectate.
- **roblox-input**: touch, gamepad, keyboard and mouse, action buttons, key binds, the Input Action System.
- **roblox-ui**: HUDs, menus, shops, safe areas, scaling, gamepad focus, phone, tablet, console and TV.
- **roblox-animation-vfx**: Animator playback, priority, graphs, particles, beams, trails, Highlight.
- **roblox-audio**: AudioPlayer/Wire graphs, legacy Sound, uploads and permissions, spatial mix, leveling.
- **roblox-text**: chat, text filtering, player-written text, translation.

**Design**: growth, data and economy

- **roblox-growth**: Home recommendations, dashboard stats, experiments, ads, thumbnails, LiveOps.
- **roblox-analytics**: AnalyticsService events: economy, funnels, Journeys, custom events, limits.
- **roblox-monetization**: passes, Developer Products, receipts, subscriptions, paid random items, policy.

**Tools**: Studio and shipping

- **roblox-studio-mcp**: Roblox Studio through its built-in MCP server: scripts, scenes, playtests, captures, input, generation, Open Cloud.
- **roblox-tooling**: Rojo, asset uploads, Wally, pesde, Rokit, Selene, StyLua, Lune, luau-lsp, CI.
- **roblox-cloud**: Open Cloud from outside Studio: API keys, OAuth 2.0, webhooks, secrets, place publishing.
- **roblox-debugging**: live-only bugs, logs, the debugger, Studio and live gaps, unit tests, CI test runs.
- **roblox-publish-checklist**: publish and save, places, server restarts, uploads, release gates, and what needs the owner's yes.

### Renamed in 2.0.0

| 1.x skill | Now |
| --- | --- |
| roblox-gui | `roblox-ui` |
| roblox-luau-core, roblox-luau-patterns, roblox-luau-types | `roblox-luau` |
| roblox-server-data | `roblox-data` |
| roblox-lighting | `roblox-building` |
| roblox-localization | `roblox-text` |
| roblox-growth-design | `roblox-growth` |
| roblox-game-design, roblox-player-psychology | removed upstream; platform policy rules moved to `roblox-monetization` |
| roblox-collaboration-mode | removed upstream, because loading it first made agents stop and ask where they should have acted; its rules moved to `roblox-studio-mcp` and `roblox-publish-checklist` |

`roblox-debugging` is new here. A standards document written by
`setup-roblox-standards` 1.x still works: only its attribution lines name old
skills, and a rerun refreshes them.

**Dependencies:** loading the skills needs no extra packages. Live work depends
on what the host has: a Studio MCP bridge for Studio, a shell and Git for
repository work, Open Cloud access for cloud operations. Libraries a skill
mentions, such as Rojo or Wally, are options to weigh, not installs this
plugin makes.

## Credits and license

**Domain skills:** every `roblox-*` folder under [`skills/`](skills) is copied
byte-for-byte from [TabooHarmony/roblox-brain](https://github.com/TabooHarmony/roblox-brain),
release v3.0.1, commit
[`df19f25`](https://github.com/TabooHarmony/roblox-brain/tree/df19f2545ec5eae64022cf22754b0ee29d6b6aa9).
Nothing in them is changed. They
are used under the MIT License, Copyright (c) 2026 TabooHarmony; the full
license text ships with this plugin at
[`licenses/roblox-brain-LICENSE`](licenses/roblox-brain-LICENSE), as MIT
requires.

**Router, setup skill and briefing:** `ask-roblox`, `setup-roblox-standards`
and `hooks/roblox-briefing.js` are written in this repository by itzx2. The
router's four domain groups and its ownership rules are
adapted from roblox-brain's own structure. The standards sections that
`setup-roblox-standards` writes are derived from roblox-brain's domain skills,
and each carries an attribution line saying so.

The repository's [`vendor/record.json`](../../vendor/record.json) pins the
upstream commit and marks every copied skill `verbatim`, and
`node scripts/vendor.js check` fails if any file drifts from upstream.

TabooHarmony does not endorse this plugin. Report problems with the Roblox
guidance itself
[upstream](https://github.com/TabooHarmony/roblox-brain/issues), and problems
with the packaging, router or briefing
[here](https://github.com/itzx2/my-claude-skills/issues).
