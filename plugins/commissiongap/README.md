# CommissionGap for Claude

CommissionGap finds the affiliate commission a website loses: links to merchants without affiliate tracking, merchants mentioned without a link, broken affiliate links and missing disclosures. This plugin brings it into Claude, so the affiliate links are right while you write, not after publishing.

## What it does

- **Connects the CommissionGap MCP server** (`https://commissiongap.com/api/mcp`). You sign in with your CommissionGap account the first time a tool is used; no API key is stored in the plugin.
- **Skill `affiliate-links`**: when Claude writes or edits a post that recommends products, it uses your own affiliate links from CommissionGap, marks them with `rel="sponsored nofollow"` and adds a disclosure in the language of the text.
- **Skill `affiliate-check`**: checks a draft or file for untracked merchant links, unlinked merchant mentions, missing `rel="sponsored"` and a missing disclosure, and offers to fix them.

## Tools

All tools are read-only. They never publish or change anything.

| Tool | Purpose |
| --- | --- |
| `list_affiliate_programs` | Your affiliate programmes, the websites they apply to and whether links are stored |
| `get_affiliate_links` | Stored links for one programme |
| `build_affiliate_link` | Ready-to-paste link markup (HTML, Markdown, MDX or JSX) |
| `get_affiliate_disclosure` | A disclosure text in 8 languages |
| `check_affiliate_content` | Findings for a draft text or HTML |

## Requirements

- A CommissionGap account with a Starter or Pro plan (MCP access). Sign up at https://commissiongap.com.
- Add your affiliate programmes and links in CommissionGap first.

## Install in Claude Code

```
/plugin marketplace add Noelmarketing/commissiongap-claude-plugin
/plugin install commissiongap@commissiongap
```

Then run any request that needs affiliate links. Claude Code opens the CommissionGap sign-in in your browser once.

## Privacy

The plugin sends only what a tool needs: the draft text for `check_affiliate_content`, programme names and anchor texts for links. Nothing runs in the background. See https://commissiongap.com/en/privacy. You can disconnect Claude at any time in CommissionGap under Settings → Integrations → Connected apps.

## Support

https://commissiongap.com/en/contact
