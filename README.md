# Agent Skills for FreeAISwap and Will It Run?

Two free, open `SKILL.md` skills for Claude Code, Codex, and other agents that support the [Agent Skills](https://agentskills.io) format.

| Skill | What it does | Site |
|---|---|---|
| [`ai-subscription-swap`](skills/ai-subscription-swap/SKILL.md) | Audits your paid AI subscriptions and recommends verified free or open-source alternatives, with savings, the real catch, license, and setup path. | [freeaiswap.com](https://freeaiswap.com) |
| [`will-it-run`](skills/will-it-run/SKILL.md) | Checks whether a local LLM fits your GPU, Apple Silicon Mac, or unified-memory machine, using the free Will It Run MCP. Returns a fit verdict, memory need, offload plan, and measured or estimated speed. | [willitrunllm.com](https://willitrunllm.com) |

## Install

Copy the skill folder you want into your agent's skills directory. For Claude Code:

```bash
git clone --depth 1 https://github.com/HudsonSuth/agent-skills.git /tmp/agent-skills
mkdir -p ~/.claude/skills
cp -r /tmp/agent-skills/skills/ai-subscription-swap ~/.claude/skills/
cp -r /tmp/agent-skills/skills/will-it-run ~/.claude/skills/
```

Or with the `skills` CLI:

```bash
npx skills add HudsonSuth/agent-skills
```

## Layout

```
skills/
├── ai-subscription-swap/
│   └── SKILL.md
└── will-it-run/
    └── SKILL.md
```

## Notes

- **AI Subscription Swap** reads live guides from [FreeAISwap](https://freeaiswap.com), so it needs web access.
- **Will It Run** calls the free, read-only Will It Run MCP at `https://willitrunllm.com/api/mcp`. No API key or sign-up. The free server is for personal, non-commercial use; see [terms](https://willitrunllm.com/terms/) and [MCP docs](https://willitrunllm.com/mcp/).

## License

MIT
