# HPAIF — AI agents factory

We build **AI agents that work as a team for founders** — open-source Claude Code plugins you
install into your own project. Each agent is a specialist with strict rules; together they share
one private workspace, so what the lawyer knows, the accountant knows too.

## The AI Team

| Member | Repository | What it does |
|---|---|---|
| ⚖️ Lawyer | [ai-lawyer](https://github.com/HPAIF/ai-lawyer) | Legal research verified against official sources, contract review, legal history, legal-change watch |
| 🧮 Accountant | [ai-accountant](https://github.com/HPAIF/ai-accountant) | Tax & accounting research, document registers, month-end close, tax watch |
| 🛠️ Technical members | coming | CTO, developer, DevOps and security agents |

The catalog and the shared rules live in **[ai-team](https://github.com/HPAIF/ai-team)**.

## Get started

```
/plugin marketplace add HPAIF/ai-team
/plugin install ai-lawyer@ai-team
/plugin install ai-accountant@ai-team
```

Then tell Claude: *"set up the AI lawyer"*.

## Principles
- **Verified, not remembered** — every law, rate and deadline is checked on official sources each
  time it is used.
- **Your data stays yours** — agents are public; your company's workspace is private, in your
  project.
- **They prepare, you decide** — agents never sign, file, pay or contact anyone for you, and tell
  you when to hire a human professional.
- **They get better** — agents learn on the job and propose improvements you approve.
