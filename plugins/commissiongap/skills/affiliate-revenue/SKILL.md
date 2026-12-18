---
name: affiliate-revenue
description: Find and prioritise the affiliate commission a website is losing, using CommissionGap scans: broken or redirected affiliate links, lost tracking, merchant links without tracking, unlinked merchant mentions and missing disclosures, ranked by estimated euro per month. Use when the user asks what costs them money, which affiliate problems to fix first, how their site is doing, or wants a new scan.
---

# Lost affiliate revenue with CommissionGap

## Overview first

1. Call `list_websites`. It shows each website's verification, latest scan, open findings and their estimated value per month.
2. If a website is not verified, tell the user to verify it in CommissionGap (the `dashboardUrl` leads there). Scans only run on verified sites.

## What to fix first

1. Call `list_findings` (default: the 10 most valuable open findings). Pass `websiteId` for one site, `type` to focus on one problem, `limit` for more.
2. Present the findings as a short prioritised list: the euro value per month, the page, the merchant, what is wrong and the recommendation. When `suggestedUrl` is set, give it as the fix.
3. Group findings on the same page, so the user can fix a page in one go.
4. Findings without a euro value (such as a missing disclosure) are compliance problems: list them after the valuable ones, but do not drop them.

The values are estimates (`valueSource`, `valueRangeEur`, `valueBasis`): say "about" and give the range when it is wide. If `valueBasis.pageviews` is `default`, suggest setting the real page views per website in CommissionGap for better numbers.

## Fixing

CommissionGap does not edit the website. Help the user fix the source: build replacement links with `build_affiliate_link` (see the `affiliate-links` skill), add a disclosure with `get_affiliate_disclosure`, or, when the user shares the page source, rewrite only the affected links.

## New scan

`start_scan` crawls the website and uses the workspace's monthly page quota. Only start one when the user asks for it or agrees: say which website and, if they gave one, how many pages. Then follow it with `get_scan_status` and, once it is `completed`, show the new top findings with `list_findings`. If a scan is already running, follow that one instead.

For a single page, `check_page` is faster and uses no quota.
