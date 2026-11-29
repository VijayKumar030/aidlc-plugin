# AI-DLC Devin Plugin

This plugin centralizes AI-DLC workflow routing and agent skills.

## Skills

- `/aidlc` - full AI-DLC runs when no single agent is targeted; explicit agent names and clear single-agent intent route to one matching skill instead.
- `aidlc-product-agent` - product discovery and requirements.
- `aidlc-design-agent` - design and UX work.
- `aidlc-delivery-agent` - delivery planning and coordination.
- `aidlc-architect-agent` - architecture planning and tradeoffs.
- `aidlc-aws-platform-agent` - AWS platform and infrastructure.
- `aidlc-compliance-agent` - compliance and policy review.
- `aidlc-devsecops-agent` - security-integrated delivery.
- `aidlc-developer-agent` - implementation and debugging.
- `aidlc-quality-agent` - quality assurance and test strategy.
- `aidlc-pipeline-deploy-agent` - CI/CD, rollout, and release.
- `aidlc-operations-agent` - production operations and reliability.
- `aidlc-product-lead-agent` - product leadership and prioritization.
- `aidlc-architecture-reviewer-agent` - architecture review and governance.
- `adaptive-workflows` - adaptive workflow selection and routing.

## Adding future ADK skills

Add a future skill as a new folder under `skills/`, for example `skills/my-adk-skill/SKILL.md`. Give it its own YAML frontmatter and precise use and exclusion boundaries. Do not alter existing skill folders or files and do not modify `<AIDLC_REPO_PATH>`, existing AI-DLC repositories or agents, or the previously customized AI-DLC architect agent.