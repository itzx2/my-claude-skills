# Roblox routes

The single source for routing between the Roblox domain skills, read by
`ask-roblox` and pointed at by the plugin's briefing. Every skill is invoked as
`my-roblox-skills:<name>`. Each skill's own description, in the Skill listing,
says what it covers; this file carries what no description can: which domain
**owns** a question when two touch it, and which domains a common problem needs
together.

## Domains

- **Core:** `roblox-luau`, `roblox-architecture`, `roblox-networking`, `roblox-security`, `roblox-data`, `roblox-performance`
- **Gameplay:** `roblox-building`, `roblox-physics`, `roblox-npc-ai`, `roblox-camera`, `roblox-input`, `roblox-ui`, `roblox-animation-vfx`, `roblox-audio`, `roblox-text`
- **Design:** `roblox-growth`, `roblox-analytics`, `roblox-monetization`
- **Tools:** `roblox-studio-mcp`, `roblox-tooling`, `roblox-cloud`, `roblox-debugging`, `roblox-publish-checklist`

## Owners

- Publish-checklist owns the user's yes before anything irreversible: publishing a place, restarting or shutting down live servers, uploading assets, writing or deleting live DataStore keys, creating or changing developer products and passes, anything that spends Robux, changing access or audience settings. Banning or otherwise moderating real players needs the same yes. Writing the code or preparing the change needs none.
- Architecture owns where code runs, startup order and teleports; luau owns what happens inside a module: scheduling, connections, cleanup, types.
- Networking owns the remote's contract; security owns attacking it. Anything the client sends gets both.
- Data owns everything stored or shared between servers: saves, leaderboards, MemoryStore, messaging.
- UI owns layout, scaling and gamepad focus; input owns actions, binds and device paths; text owns what players read or write, filtering and translation.
- The camera controller owns the camera; animation-vfx owns Animator playback, particles and feedback effects; npc-ai owns how NPCs move.
- Building owns geometry, assets, lighting and post effects; physics owns ragdolls, knockback, network ownership, hit queries and contact cost.
- Analytics owns the events a game sends; growth owns reading the dashboard, experiments and LiveOps.
- Monetization owns purchase code and purchase policy, with data and security owning the durable, authorized grant.
- Performance owns measurement: it starts from a measured scenario.
- Debugging owns the hunt for a cause and the test that proves the fix; the domain that owns the broken code owns the fix.
- Studio-mcp owns live editor and runtime work; tooling owns the repository and build; cloud owns access from outside the game.
- Roblox engine behavior comes from these domains, including motion: web animation skills supply web APIs.

## Combinations

- **Saves fail or progress duplicates:** data → security; add architecture when join or shutdown order is in doubt, studio-mcp for live evidence.
- **Shop UI or purchases break:** ui + input for presentation; monetization + data for grants; networking + security for the requests crossing the trust boundary.
- **NPCs get stuck or cause lag:** npc-ai + physics; performance to measure; studio-mcp for the real navigation or population scenario.
- **Works in Studio, broken live:** debugging first, then the domain that owns the broken code; publish-checklist when the fix may not be live yet.
- **Onboarding or retention:** growth to diagnose, analytics to instrument the step in question.
- **A new feature:** architecture to place it → the gameplay or design domains it touches → networking + security for everything the client sends.
- **A release:** publish-checklist plus every domain the release changed; tooling for build/source parity, studio-mcp for live verification.

## Capability limits

Studio work needs a connected Studio MCP bridge; cloud work needs Open Cloud
access. Repository reasoning proceeds without either. A library a skill mentions
is an option to weigh against the project.

---

Groups, owners and combinations are adapted from the structure of
[TabooHarmony/roblox-brain](https://github.com/TabooHarmony/roblox-brain) (MIT),
the source of every domain skill named here.
