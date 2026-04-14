# Sumble MCP Skill

Install the Sumble MCP skill into your agent:

```bash
npx skills add SumbleData/sumble-mcp
```

After installation, use the skill with prompts like:

```text
Use $sumble-mcp to research target accounts in fintech.
Use $sumble-mcp to build a prospect list for design partners.
Use $sumble-mcp to map champions and hiring signals for Stripe.
```

## What It Does

`sumble-mcp` helps agents use Sumble MCP for:

- account research
- prospecting
- people, job, and technology searches
- organization and contact-list workflows
- prompt and documentation authoring for Sumble MCP

## Notes

- The skill is rooted at the repository root, so the repo itself is directly installable.
- The core skill files are [`SKILL.md`](./SKILL.md), [`agents/openai.yaml`](./agents/openai.yaml), and the documents in [`references/`](./references/).
