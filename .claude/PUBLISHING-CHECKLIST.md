# Monthly Insights Publishing Checklist

Insights posts are written ahead and held. A held post lives in the repo and its URL
is reachable, so `noindex` is what actually keeps it unpublished, not the absence of
a link. Removing the `noindex` is the act of publishing.

## Current queue

| Publish date | File | Headline |
|---|---|---|
| (empty) | | |

Published December 17, 2026: `insights/business-succession.html` (sitemap, Insights card, llms.txt, related link from llc-death).

Published October 30, 2026 (November slot): `ai-compliance/colorado-ai-law-enforcement-stay-final-rules.html`,
listed on the AI hub and the Insights index. Business succession moved to December.

Published October 9, 2026: `llc-operating-agreement.html` (Sept slot) and
`when-need-lawyer-contract.html` (Oct slot).

Always use the apex domain (`https://hooglaw.com`), never `www`.

## Publish day: four steps

**1. Remove the hold.** Delete both lines from the `<head>`:

```html
<!-- SCHEDULED-NOINDEX: remove this entire comment block on ... -->
<meta name="robots" content="noindex, nofollow">
```

Confirm nothing is left behind:

```bash
grep -n "SCHEDULED-NOINDEX\|noindex" insights/THE-FILE.html
```

**2. Add the sitemap entry.** In `sitemap.xml`, inside the Insights block, with
`lastmod` set to the actual publish date:

```xml
<url>
  <loc>https://hooglaw.com/insights/THE-FILE.html</loc>
  <lastmod>YYYY-MM-DD</lastmod>
  <changefreq>yearly</changefreq>
  <priority>0.7</priority>
</url>
```

**3. Add the card to `insights/index.html`.** Copy an existing `article-card` block,
swap the href, tag, title, blurb, and date. If there is no hero image, use the gradient
tile pattern from the SB 26-189 card rather than pointing at a missing file.

**4. Add the line to `llms.txt`** under `## Insights (Articles)`.

Then commit and push. Confirm the live page returns no `noindex`:

```bash
curl -s https://hooglaw.com/insights/THE-FILE.html | grep -c noindex
```

That should print `0`.

**5. Ping IndexNow** once the live page shows no `noindex`. This gets the post into
Bing (which feeds ChatGPT search and Copilot) within hours:

```bash
python .claude/_indexnow.py https://hooglaw.com/insights/THE-FILE.html https://hooglaw.com/insights/index.html
```

Never ping a page that still carries `noindex`. The key file
`a27562bc38934354975f28cabf8f2b9b.txt` in the site root must stay deployed.

## Verify before pushing

```bash
python .claude/_regstatus_check.py
```

Fails if any of the 11 SB 26-189 regulatory-status blocks has a different date or
wording. When the status changes, edit `.claude/_regstatus_refresh.py` and rerun it
rather than hand-editing 11 files.

```bash
python -c "import xml.etree.ElementTree as ET; ET.parse('sitemap.xml'); print('sitemap ok')"
```

```bash
grep -rc "SCHEDULED-NOINDEX" insights/ | grep -v ':0'
```

The last command lists everything still held. It should match the queue table above
minus whatever you just published.

## House drafting standards

No em dashes or en dashes. No banned words (delve, leverage, bolster, foster, harness,
unpack, pivotal, groundbreaking, transformative, robust, seamless, nuanced as empty
praise, multifaceted, holistic, testament as praise, underscore, innovative,
cutting-edge, game-changing, vibrant, realm, figurative landscape). No banned phrases
("In today's world," "it's important to note," "one of the most," "when it comes to,"
"at its core," "at the end of the day," "plays a crucial role," "cannot be overstated,"
"shed light on," "pave the way"). No "It's not just X, it's Y" constructions. No
sign-off tags. No client-volume claims. Every post links to at least one service page.

Quick check:

```bash
grep -c "—\|–" insights/THE-FILE.html
```
