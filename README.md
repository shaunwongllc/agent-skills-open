# Legal Agent Skills

Open-source AI agent skills for litigation and dispute resolution, built by [Shaun Wong LLC](https://shaunwongllc.com) — a Singapore firm specialising in cross-border disputes.

These skills are designed for the [Agent Skills](https://agentskills.io) open standard, compatible with Claude Code, OpenAI Codex, Gemini, Cursor, VS Code, Windsurf, and 30+ other platforms.

## Skills

| Skill | Type | Description |
|-------|------|-------------|
| [settlement-agreement-review](./settlement-agreement-review/) | Transactional | Settlement agreement review — 37-item clause checklist, criminal exposure analysis, positional filtering, quality control |
| [claims-identification](./claims-identification/) | Litigation | Systematic claims identification from facts — contract, tort, equity, statutory claims checklist, defence mapping, limitation check, remedies assessment |

## What These Are

Each skill is a structured methodology file (`SKILL.md`) that teaches an AI agent how to perform a specific legal task. They encode:

- **Workflow phases** with human-in-the-loop checkpoints
- **Checklists** that prevent common omissions
- **Red flags** that catch AI failure modes before they reach the client
- **Pressure tests** that define correct behaviour under adversarial conditions
- **Quality controls** that verify output before delivery

## What These Are Not

These are not templates or form documents. They are **behavioural specifications** — they define *how* an AI agent should think through a legal task, not just what it should output.

## How to Use

### Claude Code / Cursor / VS Code

Drop the skill directory into your project's `.claude/skills/` folder:

```
your-project/
├── .claude/
│   └── skills/
│       ├── settlement-agreement-review/
│       │   └── SKILL.md
│       └── claims-identification/
│           └── SKILL.md
```

The agent will automatically load the relevant skill when triggered.

### Other Platforms

Copy the `SKILL.md` content into your agent's system prompt or knowledge base. The methodology works regardless of the AI platform.

## Jurisdiction

These skills were developed for **Singapore law** practice but include an "Adapting This Skill" section with guidance for other common law jurisdictions. The core methodologies (checklist-driven review, positional filtering, systematic claims analysis) are universal.

## Background

Shaun Wong LLC has been building AI-assisted legal practice tools since 2025. These skills are extracted from our production system — the same methodology our AI agents use on real cases. We've sanitised firm-specific references while preserving the complete methodology.

We believe the legal profession benefits from shared tooling. These skills represent the methodology layer that makes AI agents useful for legal work. The real value lies in applying them to your practice.

## Contributing

Found a gap in the checklist? Have a jurisdiction-specific adaptation? PRs welcome.

## License

MIT — use freely, attribution appreciated.

---

*Built by [Shaun Wong LLC](https://shaunwongllc.com) · Singapore dispute resolution · AI-assisted litigation practice*
