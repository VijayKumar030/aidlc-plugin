---
name: adaptive-workflows
description: Use for adaptive workflow selection or stage pruning when no agent is named. Do NOT use when the user names an agent or requests an explicit full /aidlc run; route those directly to the matching skill.
---

# Adaptive AI-DLC Workflows

Use only for adaptive routing or workflow selection when no concrete agent or `/aidlc` full run is requested.

- Locate `<AIDLC_REPO_PATH>` in the workspace or session. When available, read relevant `core/aidlc-common/stages/`, `core/aidlc-common/protocols/`, and `core/agents/` files. Report clearly if these files are missing; do not guess.
- Select only the minimum matching agent or stages and do not trigger unrelated agents.
- NEVER modify existing files in `<AIDLC_REPO_PATH>`, existing AI-DLC agents, or the previously customized AI-DLC architect agent.
