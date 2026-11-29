---
name: aidlc
description: Use for /aidlc or a full AI-DLC workflow only when no single agent is targeted. Do NOT use for named-agent or clear narrow single-agent requests; route those to one matching agent skill.
---

# AI-DLC

Use this skill only for `/aidlc` or a full AI-DLC run when no single agent is targeted.

- Select and run only the matching stages and agents required for a full workflow.
- Explicit agent names or clear single-agent intent must run only that agent's skill and must not trigger all stages or unrelated agents.
- Locate `<AIDLC_REPO_PATH>` in the workspace or session. When available, read `core/aidlc-common/stages/`, `core/aidlc-common/protocols/`, and relevant files under `core/agents/` before execution. Report clearly if required files are missing; do not guess or fabricate references.
- NEVER modify existing files in `<AIDLC_REPO_PATH>`, existing AI-DLC agents, or the previously customized AI-DLC architect agent.
