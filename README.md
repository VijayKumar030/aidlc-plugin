# aidlc-plugin

AI-DLC workflow for Devin. One conductor skill routes each request to one
AI-DLC agent and runs it through the shared AI-DLC stages, protocols and
gates. The agents and shared assets are synced unchanged from
[VijayKumar030/aidlc-workflows](https://github.com/VijayKumar030/aidlc-workflows).

## Layout

```
aidlc-plugin/
├── .devin-plugin/plugin.json   # manifest
├── AGENTS.md                   # always-on workflow rules
├── rules/aidlc-routing.md      # stage/intent -> agent routing
├── agents/                     # 14 AI-DLC agents (unchanged copies of core/agents)
├── aidlc-core/
│   ├── stages/                 # 33 stage files by phase, scopes/, INDEX.md (generated)
│   ├── protocols/              # stage protocols + conductor.md
│   ├── gates/                  # gate index (README.md) + sensors/
│   ├── templates/              # onboarding templates
│   ├── knowledge/              # per-agent + shared knowledge, memory/
│   └── tools/                  # AI-DLC engine sources (reference)
├── skills/aidlc/SKILL.md       # the only skill: workflow conductor
└── scripts/                    # sync-aidlc.sh, build-index.py
```

## Flow

```
User request -> aidlc skill -> rules/aidlc-routing.md -> agents/<agent>.md
             -> aidlc-core stage + protocols + gates -> artifacts + approval gate
```

## Usage

- `/aidlc` runs the full workflow, filtered by the chosen scope.
- `/aidlc <stage-slug>` runs one stage, e.g. `/aidlc code-generation`.
- Name an agent ("use aidlc-quality-agent to ...") to run only that agent.
- Any other SDLC request is routed by intent to one agent.

## Updating from AI-DLC

```bash
scripts/sync-aidlc.sh ../aidlc-workflows
```

This re-copies agents and shared assets and regenerates
`aidlc-core/stages/INDEX.md`. A new agent added upstream is picked up with no
plugin change: the conductor reads its stage from INDEX and falls back to its
`description` for intent routing. Add a row to `rules/aidlc-routing.md` only
to give it explicit intent signals.

## License

AI-DLC content under `agents/` and `aidlc-core/` is MIT No Attribution
(`aidlc-core/LICENSE`).
