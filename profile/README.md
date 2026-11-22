# HPAIF — AI agents factory

We build **AI agents that work as a team for founders** — open-source Claude Code plugins you
install into your own project. Each agent is a specialist with strict rules; together they share
one private workspace, so what the lawyer knows, the accountant knows too.

## The AI Team

| Member | Repository | What it does |
|---|---|---|
| 🧭 Lead | [ai-lead](https://github.com/HPAIF/ai-lead) | Your single entry point: routes requests to the team, combines answers, one board and one agenda |
| ⚖️ Lawyer | [ai-lawyer](https://github.com/HPAIF/ai-lawyer) | Legal research verified against official sources, contract review, legal watch |
| 🧮 Accountant | [ai-accountant](https://github.com/HPAIF/ai-accountant) | Tax & accounting research, document registers, month-end close, tax watch |
| 🏗️ CTO | [ai-cto](https://github.com/HPAIF/ai-cto) | Architecture decisions, code reviews, tech debt, tech roadmap |
| ⚙️ DevOps | [ai-devops](https://github.com/HPAIF/ai-devops) | Infrastructure, releases, monitoring, incidents, backups, cloud cost |
| 🛡️ Security | [ai-security](https://github.com/HPAIF/ai-security) | Threat models, security reviews, dependency and secret scans, incident response |
| 🧩 Product | [ai-product](https://github.com/HPAIF/ai-product) | Discovery, specs, roadmap, product metrics |
| 📣 Marketing | [ai-marketing](https://github.com/HPAIF/ai-marketing) | Positioning, content, launches, channel reviews |
| 🤝 Sales | [ai-sales](https://github.com/HPAIF/ai-sales) | Target accounts, outreach drafts, discovery calls, proposals, pipeline |

Tools: [messenger](https://github.com/HPAIF/messenger) — a macOS app to chat with your agents one-to-one or in a group (MVP) ·
[ai-member-template](https://github.com/HPAIF/ai-member-template) — start a new team member.

The catalog and the shared rules live in **[ai-team](https://github.com/HPAIF/ai-team)**.

## Get started

```
/plugin marketplace add HPAIF/ai-team
/plugin install ai-lead@ai-team
/plugin install ai-lawyer@ai-team
/plugin install ai-accountant@ai-team
```

Then tell Claude: *"set up the AI lead"* and *"set up the AI lawyer"*, and start your sessions with `claude --agent ai-lead:lead`.

## Principles
- **Verified, not remembered** — every law, rate and deadline is checked on official sources each
  time it is used.
- **Your data stays yours** — agents are public; your company's workspace is private, in your
  project.
- **They prepare, you decide** — agents never sign, file, pay or contact anyone for you, and tell
  you when to hire a human professional.
- **They get better** — agents learn on the job and propose improvements you approve.
