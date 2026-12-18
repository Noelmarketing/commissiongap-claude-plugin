---
name: affiliate-links
description: Insert the user's own affiliate links from CommissionGap while writing or editing blog posts, reviews, comparisons and newsletters. Use when a text recommends or links to a product, tool or shop, or when the user asks for affiliate links, sponsored links or an affiliate disclosure.
---

# Affiliate links from CommissionGap

The CommissionGap MCP server knows which affiliate programmes the user has joined and which links belong to them. Use it instead of guessing or writing plain merchant URLs.

## When writing or editing content

1. Call `list_affiliate_programs` once to learn which programmes the user has. If the user names a website, pass its `websiteId` so only programmes allowed on that site are used.
2. For every merchant, product or tool you link to that appears in that list, call `build_affiliate_link` with:
   - `programName`: the programme name from the list,
   - `anchorText`: the visible link text in the sentence,
   - `format`: the format of the document (`html`, `markdown`, `mdx` or `jsx`).
   Use the returned markup as is. It already carries `rel="sponsored nofollow"` where the format allows it.
3. If a merchant has several stored links (for example one per product), call `get_affiliate_links` and pick the one whose label fits the text, then pass it as `linkLabel`.
4. If the text contains at least one affiliate link and has no disclosure yet, add one near the top with `get_affiliate_disclosure` in the language of the text.
5. Do not invent affiliate links, tracking parameters or coupon codes. If a merchant is not in the user's programmes, link it normally (or not at all) and mention at the end which merchants could be worth an affiliate programme.

## Notes

- Never change the meaning of the text to fit more links in. Links belong where a reader would expect them.
- The tools only read data; they never publish or change anything in CommissionGap.
- If a tool answers that the plan does not include MCP, tell the user that connecting AI assistants needs a Starter or Pro plan at commissiongap.com.
