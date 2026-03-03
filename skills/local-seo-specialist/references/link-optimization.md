# Link Optimization

Internal and external linking strategy for local service websites. This reference covers link ANALYSIS, ARCHITECTURE, and QUALITY GUIDELINES. For external link BUILDING, outreach campaigns, and backlink acquisition, hand off to the **link-building-outreach** skill.

## Scope Boundary

**This skill handles:**
- Internal link architecture design (hub-and-spoke model)
- Internal link audits and gap identification
- External link quality guidelines (which sources to link TO from your content)
- Anchor text strategy
- Broken link detection and repair
- Link distribution analysis
- WordPress link management

**The link-building-outreach skill handles:**
- Backlink acquisition campaigns
- Guest posting outreach
- Local citation building
- Directory submission
- Digital PR and link earning
- Competitor backlink replication
- Link prospecting and outreach email sequences

If you identify backlink gaps during competitor analysis (competitor-analysis.md Step 5), document the opportunities here, then hand off execution to the link-building-outreach skill.

## Internal Linking Architecture

### Hub-and-Spoke Model

This is the foundational architecture for local service websites. Every page has a defined role in the link hierarchy.

```
Homepage (Hub)
├── Service Page 1 (Pillar)
│   ├── Blog Post A (Supporting)
│   ├── Blog Post B (Supporting)
│   └── FAQ Section (Supporting, on-page)
├── Service Page 2 (Pillar)
│   ├── Blog Post C (Supporting)
│   └── Blog Post D (Supporting)
├── About Page (Trust)
├── Contact Page (Conversion)
└── Location Pages (Spokes)
    ├── Location 1 → links back to relevant service pages
    └── Location 2 → links back to relevant service pages
```

**How authority flows:**
- Homepage passes authority to service pages (pillar pages)
- Blog posts pass authority UP to service pages through contextual links
- Service pages cross-link to related services
- Location pages link to the service pages relevant to that area
- Every page links to the contact/booking page (conversion path)

### The 5 Internal Linking Rules

**Rule 1: No orphan pages.**
Every indexable page must have at least one internal link pointing TO it. Important pages (service pages) need 10+. If a page has zero internal links, search engines struggle to discover and value it.

**Rule 2: Blog posts must link to service pages.**
Every blog post should contain 2-3 contextual links to relevant service pages. This is the primary mechanism for passing blog authority to money pages. A blog post about "signs your brakes need repair" must link to the /brake-repair service page.

**Rule 3: Use descriptive anchor text.**
Anchor text tells search engines what the target page is about.

Good: "Learn about our brake repair services in Raleigh"
Good: "professional transmission diagnostics"
Bad: "click here"
Bad: "learn more"
Bad: "brake repair brake repair Raleigh brake service" (keyword stuffed)

Vary anchor text naturally. Do not use the same exact-match anchor for every link to the same page.

**Rule 4: Service pages cross-link to related services.**
Brake repair links to transmission service. Oil change links to engine diagnostics. Include a "Related Services" section at the bottom of each service page, or weave contextual links into the content where one service naturally leads to another.

**Rule 5: Link contextually within content.**
Place links where a reader would naturally want more information. Do not cluster all internal links in a single paragraph at the end of a post. Spread them through the content where they add value.

### Internal Link Targets

| Page Type | Minimum Internal Links Pointing TO It | Priority |
|-----------|--------------------------------------|----------|
| Service Pages | 10+ | Highest |
| Location Pages | 5+ | High |
| Contact/Booking Page | Link from every service page CTA | High |
| Blog Posts | 3-5 | Medium |
| About Page | 3-5 | Medium |

## Internal Link Audit Process

Run this audit during the site audit (site-audit.md Step 5) and quarterly thereafter.

### Step 1: Inventory All Indexable Pages

Crawl the site or pull the sitemap. Categorize every page:

| Page URL | Page Type | Primary Keyword |
|----------|-----------|-----------------|
| / | Homepage | [keyword] |
| /brake-repair | Service | brake repair raleigh |
| /blog/signs-brakes-need-repair | Blog | signs brakes need replacement |

### Step 2: Map Current Internal Links

For each important page, document:
- How many internal links point TO it?
- Which pages link to it?
- What anchor text is used?
- How many internal links go FROM it to other pages?

**Using Ahrefs MCP tools:**
Use `site-explorer-best-by-internal-links` with the client's domain to see which pages receive the most internal links. This reveals the site's current link distribution.

Use `site-explorer-linked-anchors-internal` to see what anchor text is used across internal links.

### Step 3: Identify Issues

| Issue | How to Identify | Priority |
|-------|-----------------|----------|
| Orphan pages | 0 internal links pointing to page | Critical |
| Weak service pages | Service page with fewer than 10 internal links | High |
| No blog-to-service links | Blog posts with 0 links to service pages | High |
| Generic anchor text | "Click here", "Learn more", "Read more" | Medium |
| Over-optimized anchors | Same exact-match keyword anchor used 5+ times for one page | Medium |
| Broken internal links | 404 errors on internal link targets | High |
| One-directional linking | Pages link out but receive no links back | Medium |

### Step 4: Create Link Addition Plan

For every gap identified, plan the specific fix:

| Page Needing More Links | Link FROM (Source Page) | Anchor Text | Notes |
|------------------------|------------------------|-------------|-------|
| /brake-repair | /blog/signs-brakes-need-repair | "professional brake repair" | Add contextual link in "when to call a pro" section |
| /brake-repair | /blog/brake-maintenance-guide | "brake repair services" | Add link in conclusion |
| /transmission-repair | /blog/transmission-warning-signs | "transmission diagnostics" | Natural fit in symptoms section |

Implement fixes one page at a time. After fixing, recheck with a crawl to confirm the links are live and pointing to correct targets.

## External Linking Guidelines

External links from your content to authoritative sources build trust signals for both traditional search engines and AI models. This section covers outbound links FROM your site. For inbound backlink strategy, see the link-building-outreach skill.

### Why Outbound External Links Matter

Pages that cite authoritative sources rank better than self-referential pages. AI models in particular weight content with external citations higher (see geo-ai-optimization.md Principle: External Authority Citations). Zero external links on a page signals potential thin or untrustworthy content.

### External Link Quality Rules

**Rule 1: Link to authoritative, relevant sources.**

Acceptable sources by priority:
1. Government sites (.gov) for regulations, safety data, statistics
2. Manufacturer sites for product specifications, warranty information
3. Industry associations (ASE, AAA, NHTSA, EPA) for standards and certifications
4. Educational institutions (.edu) for research and studies
5. Major publications for industry statistics or studies cited

**Rule 2: 1-3 external links per page.**
One external link per 500-1,000 words of content. Enough to support claims without diluting page authority excessively.

**Rule 3: Support factual claims with links.**
If you state a statistic, cost range, or factual claim sourced from outside the business, link to the source. This is critical for E-E-A-T and GEO (see geo-ai-optimization.md).

**Rule 4: External links open in new tab.**
Set target="_blank" on external links so visitors stay on the client's site.

**Rule 5: Never link to competitors.**
Do not link to competing businesses, competing service pages, or competitor content. Link to neutral authoritative sources instead.

### External Links to Avoid

- Competitor websites (any business competing for the same customers or keywords)
- Low-quality or thin content sites
- Sites heavy with ads or pop-ups
- Link farms or directories with no editorial standards
- Sites that may not exist in 6 months
- Unrelated topics

### NoFollow Usage

Apply rel="nofollow" to:
- Affiliate links
- Sponsored content links
- Paid placement links
- User-generated content links
- Links you do not fully endorse

Standard editorial external links (authoritative sources supporting claims) should be dofollow.

## Link Audit Checklist

### Page-Level Audit

Run for every important page during on-page audits (on-page-audit.md Points 7 and 8):

**Internal Links FROM This Page:**
- [ ] Links to 2-3 related service pages (blog posts) or related blog posts (service pages)
- [ ] Uses descriptive, varied anchor text
- [ ] No broken internal links (test all links)
- [ ] Links are contextually placed within content

**Internal Links TO This Page:**
- [ ] 10+ internal links (service pages) or 3+ (blog posts)
- [ ] Links come from contextually relevant pages
- [ ] Anchor text is descriptive and varied
- [ ] No orphan status

**External Links:**
- [ ] 1-3 external links to authoritative sources
- [ ] All external links work (not 404 or redirected to unrelated pages)
- [ ] Links support factual claims made in content
- [ ] External links open in new tab
- [ ] NoFollow applied where required
- [ ] No links to competitors

### Site-Wide Audit

Run quarterly or during full site audits (site-audit.md):

1. **Internal Link Distribution**
   - Average internal links per page
   - Pages with 0 internal links (orphans)
   - Pages with fewer than 3 internal links
   - Top 10 most-linked pages (are they the right pages?)

2. **Anchor Text Analysis**
   - Most common anchor text phrases (flag over-optimization)
   - Count of generic anchors ("click here", "learn more")
   - Anchor text diversity for top service pages

3. **Broken Links**
   - Internal 404s (fix immediately)
   - External 404s (update or remove)
   - Redirect chains (simplify to direct links)

### Tools for Link Auditing

**Via Ahrefs MCP tools:**
- `site-explorer-best-by-internal-links` for internal link distribution
- `site-explorer-linked-anchors-internal` for internal anchor text analysis
- `site-explorer-linked-anchors-external` for external anchor text analysis
- `site-explorer-broken-backlinks` for broken backlink identification

**Via browser:**
- Screaming Frog (crawl for internal link data, broken links, anchor text)
- Google Search Console > Links report (internal links section)
- PageSpeed Insights for pages where broken links affect CWV

**WordPress plugins:**
- Link Whisper (internal link suggestions and reporting)
- Broken Link Checker (automated broken link detection)
- Yoast SEO (orphaned content report in premium)
- RankMath (link suggestions in editor)

## Implementation Priority

### Immediate (This Week)

1. **Fix all broken internal links.** Every 404 is a dead end for users and search engines.
2. **Fix all broken external links.** Update or remove.
3. **Add service page links to blog posts missing them.** This is the highest-impact internal linking fix for most local service sites.

### Short-Term (30 Days)

4. **Resolve all orphan pages.** Add internal links from related content.
5. **Replace generic anchor text.** Change "click here" and "learn more" to descriptive anchors.
6. **Add "Related Services" cross-links** between service pages.
7. **Add external authority links** to service pages missing them (at least 1 per page).

### Ongoing

8. **Every new blog post** follows the 5 Internal Linking Rules before publishing.
9. **Monthly broken link check** across the site.
10. **Quarterly full link audit** with comparison against previous quarter.

## Link Optimization Report Template

```
# Link Audit Report: [Website]
Date: [Date]

## Summary Statistics
- Total Pages Crawled: [X]
- Total Internal Links: [X]
- Average Internal Links Per Page: [X]
- Orphan Pages: [X]
- Broken Internal Links: [X]
- Broken External Links: [X]
- Pages Missing External Authority Links: [X]

## Critical Issues

### Orphan Pages (No Internal Links)
| Page | Page Type | Action |
|------|-----------|--------|
| [url] | [type] | Add links from [specific pages] with [anchor text] |

### Broken Links
| Source Page | Broken Link | Type | Fix |
|-------------|-------------|------|-----|
| [source url] | [broken url] | Internal/External | [update to / remove] |

## Service Page Link Analysis
| Service Page | Internal Links TO | Target | Blog Posts Linking | Status |
|--------------|-------------------|--------|-------------------|--------|
| /brake-repair | [X] | 10+ | [X] of [total related posts] | [Good/Add X+] |

## Blog Post Linking
| Blog Post | Links to Service Pages | Service Pages Linked | Action |
|-----------|------------------------|---------------------|--------|
| /blog/post-title | [X] | [list] | [Good / Add link to /service] |

## Anchor Text Issues
| Issue | Count | Examples | Fix |
|-------|-------|----------|-----|
| Generic anchors | [X] | [list pages] | Replace with descriptive text |
| Over-optimized | [X] | "[keyword]" used [X] times | Vary anchor text |

## Backlink Gap Opportunities (Hand Off to link-building-outreach)
| Opportunity Source | Type | Competitor Has | Client Has | Priority |
|-------------------|------|---------------|------------|----------|
| [source] | [directory/association/etc] | Yes | No | [H/M/L] |

## Priority Actions
### Immediate (This Week)
1. [action]
2. [action]

### Short-Term (30 Days)
1. [action]
2. [action]

### Ongoing
1. [action]
2. [action]
```

## WordPress Link Management

### Adding Internal Links
1. In the block editor, select the text you want to use as anchor text
2. Click the link icon (or Ctrl+K / Cmd+K)
3. Search for the target page by name or paste the URL
4. Keep "Open in new tab" OFF for internal links
5. Save the post/page

### Checking Internal Links with Plugins
- **Link Whisper:** Shows orphaned content, suggests internal link opportunities, reports on link distribution across the site
- **RankMath:** Provides link suggestions in the editor sidebar
- **Yoast SEO Premium:** Orphaned content filter in the posts list

### Fixing Broken Links
- **Broken Link Checker plugin:** Scans the site on a schedule and reports broken links with one-click fix options
- **Alternative:** Crawl with Screaming Frog and fix manually in the editor
- **Redirection plugin:** If a URL has changed, create a 301 redirect from the old URL to the new one (critical for any URL changes, see on-page-audit.md Point 9 warning)

### Link Audit via WordPress
1. Install Link Whisper or Broken Link Checker
2. Run initial scan
3. Export report
4. Fix issues in priority order (broken links first, then orphans, then anchor text)
5. Re-scan after fixes to confirm resolution
