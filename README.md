# CommissionGap plugin for Claude

Plugin marketplace for [CommissionGap](https://commissiongap.com): see which affiliate problems cost your websites the most commission, use your own affiliate links while Claude writes, and check drafts and pages for merchants linked without tracking, merchants mentioned without a link, missing `rel="sponsored"` and missing disclosures.

## Install in Claude Code

```
/plugin marketplace add Noelmarketing/commissiongap-claude-plugin
/plugin install commissiongap@commissiongap
```

The first time a tool runs, Claude opens the CommissionGap sign-in in your browser. No API key is stored in the plugin. You need a CommissionGap account with a Starter or Pro plan.

In claude.ai and the Claude apps you can also add the connector directly: Settings → Connectors → Add custom connector → `https://commissiongap.com/api/mcp`.

## Contents

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace with one plugin |
| `plugins/commissiongap/.claude-plugin/plugin.json` | Plugin manifest |
| `plugins/commissiongap/.mcp.json` | CommissionGap MCP server (`https://commissiongap.com/api/mcp`) |
| `plugins/commissiongap/skills/affiliate-links` | Insert your affiliate links and a disclosure while writing |
| `plugins/commissiongap/skills/affiliate-check` | Check a draft or a published page for missing or untracked affiliate links |
| `plugins/commissiongap/skills/affiliate-revenue` | Findings ranked by lost commission in euro, and new scans on request |

All tools except `start_scan` only read; nothing is published, changed or deleted. Details: [plugins/commissiongap/README.md](plugins/commissiongap/README.md).

## Links

- Privacy: https://commissiongap.com/en/privacy
- Support: https://commissiongap.com/en/contact

## License

MIT
