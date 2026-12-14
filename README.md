# Marketing skills for Claude Code

Free, copy-paste marketing skills for Claude Code and any MCP client. Each one is a short instruction file that makes the agent do a real job: pull a cross-platform report, find wasted spend, check whether tracking actually fires, or stage a campaign before it spends.

They pair with Synter's ad MCP, which is what gives the agent your live numbers:

```bash
claude mcp add --transport http synter-ads https://mcp.synterai.com
```

No account needed to see the output shape:

```bash
npx -y @synterai/mcp-server --demo
```

Then drop a skill into `~/.claude/skills/<name>/SKILL.md` and ask for the job by name.

## Skills

| Skill | What it does |
| :--- | :--- |
| [ad-reporting](./skills/ad-reporting/SKILL.md) | Weekly cross-platform spend, CPA and ROAS by campaign, live via the MCP, manual without it |
| [weekly-report](./skills/weekly-report/SKILL.md) | Spend, clicks, conversions, CPA and ROAS by platform and campaign for a date range |
| [budget-pacing-check](./skills/budget-pacing-check/SKILL.md) | Month-to-date pacing against plan, with the overspending campaigns named |
| [wasted-spend-finder](./skills/wasted-spend-finder/SKILL.md) | Zero-conversion spend and weak keywords, with a pause list for approval |
| [negative-keyword-hygiene](./skills/negative-keyword-hygiene/SKILL.md) | Search-term mining into phrase and exact negatives, deduped against existing lists |
| [tracking-health-check](./skills/tracking-health-check/SKILL.md) | Whether conversions fire, which actions are primary, and what is double-counting |
| [campaign-preflight](./skills/campaign-preflight/SKILL.md) | Dry-run a campaign build and fail it before it can spend |
| [budget-change-guard](./skills/budget-change-guard/SKILL.md) | Budget changes inside the 2x ceiling, with a readback proving the new value |
| [pre-pause-analysis](./skills/pre-pause-analysis/SKILL.md) | The checks that must pass before anything is switched off |
| [audience-sync](./skills/audience-sync/SKILL.md) | Stage a first-party list, hash and consent check, then sync to platforms |
| [creative-refresh](./skills/creative-refresh/SKILL.md) | Read decaying creative, generate replacements and upload them paused |
| [landing-page-audit](./skills/landing-page-audit/SKILL.md) | Ad-to-page message match, CTA path and load problems |
| [llm-visibility-audit](./skills/llm-visibility-audit/SKILL.md) | Whether AI answer engines cite the domain, and what to fix |
| [gaql-investigation](./skills/gaql-investigation/SKILL.md) | Ad-hoc Google Ads queries for questions the standard reports cannot answer |
| [organic-crosspost](./skills/organic-crosspost/SKILL.md) | Draft, validate, approve and schedule an organic post without double-posting |
| [prospector-outbound](./skills/prospector-outbound/SKILL.md) | Sequence, reply triage and inbox health for outbound that shares the toolset |

## How they are written

Every skill states its inputs, the exact tool calls, the guardrails, and what to do when a call fails. Writes are always staged for approval. Nothing here assumes a platform that is not connected: the first step is always a check, and a missing connection is a finding, not a crash.

## Contributing

New skills welcome. Copy a folder, keep it under 40 lines, and reference only tools that exist. Open a PR at [Synter-Media-AI/mcp-server](https://github.com/Synter-Media-AI/mcp-server) or here.

MIT, same as the server. See [LICENSE](./LICENSE).
