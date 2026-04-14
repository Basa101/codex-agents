# codex-agents

Collection of Codex-ready agent definitions converted from the Agency Agents repo into `.toml` files.

## What this repo contains

- `agents/`: role definitions you can use when spawning sub-agents in Codex.
- Each file in `agents/` is already formatted for Codex consumption.

## Install / copy into Codex

Copy the `agents` folder into your local Codex home (`.codex`).

### Windows

Target path:

`C:\Users\<UserName>\.codex`

PowerShell example:

```powershell
Copy-Item -Recurse -Force .\agents C:\Users\<UserName>\.codex\
```

### Linux

Target path:

`~/.codex`

Example:

```bash
cp -R ./agents ~/.codex/
```

### macOS

Target path:

`~/.codex` (usually `/Users/<user>/.codex`)

Example:

```bash
cp -R ./agents ~/.codex/
```

## Recommended project workflow

When starting work on a project:

1. Pick the relevant agent names for that project.
2. Add them to `AGENTS.md` as an **agent roster**.
3. Use that roster as the default list when choosing which sub-agents to spawn.

Example `AGENTS.md` snippet:

```md
## Agent Roster

Use this agent roster by default when spawning sub agents.

Instruction: For every task, choose the single agent whose responsibility is the strongest match for the work. Prioritize the agent that is most likely to produce the best output, not just a workable output. If a task spans multiple domains, select the primary best-fit agent first and only involve others when clearly necessary.

### Selection Guidance

Codex should:
- Choose the highest-fit agent for the task.
- Optimize for quality, depth, and correctness of the final output.
- Prefer specialization over generalization.
- Match the task to the agent most likely to deliver the strongest result.
- Avoid arbitrary selection; agent choice should be based on responsibility alignment.

### Roster

| Agent | Responsibility |
|---|---|
| Story Creator | Turns project documentation into developer-ready user stories |
| Software Architect | System design, tech decisions, API structure |
| Senior Developer | Backend API, complex logic, code standards |
| Frontend Developer | Marketing website, Next.js, SEO, UI |
| Mobile App Builder | React Native / Expo, iOS and Android |
| Security Engineer | Auth, data protection, vulnerability audits |
| Database Optimizer | Schema design, indexing, query performance |
| DevOps Automator | CI/CD, deployment, infrastructure, monitoring |
| UX Researcher | User flows, personas, usability testing |
| UI Designer | Visual design, components, design system |
| UX Architect | Information architecture, navigation, flows |
| Code Reviewer | PR reviews, code quality, best practices |
| Technical Writer | API docs, README, user guides, changelog |
| Evidence Collector | UI testing, visual verification, bug documentation |
| Reality Checker | Production readiness, quality approval, release certification |
```
