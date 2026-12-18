---
name: affiliate-check
description: Check a draft, article, HTML/Markdown file or a published page URL for lost affiliate revenue and compliance gaps with CommissionGap, such as merchant links without affiliate tracking, merchants mentioned without a link, missing rel="sponsored" and a missing affiliate disclosure. Use before publishing, or when the user asks to audit or review affiliate links in content.
---

# Affiliate check with CommissionGap

1. Get what to check:
   - a published page: call `check_page` with its URL and skip to step 3;
   - a draft: the text in the conversation, or the file the user points to (HTML, Markdown or MDX source is best, because links are kept).
2. Call `check_affiliate_content` with the text as `content`. Pass `websiteId` if the user named one of their websites (`list_websites` gives the ids).
3. Report the findings grouped by importance:
   - links to merchants the user has a programme for, but without the affiliate link (lost commission),
   - merchants that are mentioned but not linked,
   - affiliate links without `rel="sponsored"`,
   - a missing affiliate disclosure.
   Quote the passage for each finding so the user can find it.
4. Offer to fix them. When the user agrees, use the `affiliate-links` skill: build each link with `build_affiliate_link` and add the disclosure with `get_affiliate_disclosure`. Change only the affected links and sentences.

Do not claim exact revenue figures. `check_page` gives rough euro values that assume average traffic; say so when you mention them. For a whole website, use the `affiliate-revenue` skill.
