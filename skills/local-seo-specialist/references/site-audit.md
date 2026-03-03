# Site Audit and Baseline Protocol

Comprehensive audit establishing the starting point for all optimization work. This is Workflow 1 in the Research-to-Publish pipeline.

## Why Baselines Matter

Without a stored baseline, you cannot prove ROI, catch ranking drops early, or demonstrate progress. Every engagement starts here. Every re-audit compares against the stored baseline.

## Pre-Audit Requirements

Before starting any audit:
1. Confirm access to GA4, GSC, GBP, and Ahrefs for the client's domain
2. Create the baseline storage directory if it does not exist
3. Identify the client's primary "[service] + [city]" keyword for map pack tracking
4. Confirm the client's website platform (WordPress, Squarespace, etc.)

If any tool access is missing, document what is unavailable. Partial data is better than no data. Note gaps in the baseline record.

## Step 1: Google Analytics Audit

**Access:** Browser at analytics.google.com

**Pull these metrics (Last 90 Days):**

| Metric | Where to Find | Why It Matters |
|--------|--------------|----------------|
| Total Sessions | Reports > Acquisition overview | Overall traffic health |
| Organic Sessions | Reports > Acquisition > Traffic acquisition, filter by "Organic Search" | SEO-specific traffic |
| Organic % of Total | Calculate from above | Dependency on organic vs. paid/referral |
| Top 10 Pages by Sessions | Reports > Engagement > Pages and screens | Which pages drive traffic |
| Engagement Rate (per top page) | Same report, add engagement rate column | Content quality signal |
| Avg Engagement Time (per top page) | Same report | How long visitors stay |
| Conversions (if configured) | Reports > Engagement > Conversions | Revenue-driving pages |
| New vs Returning Users | Reports > Retention | Audience growth signal |

**What to flag:**
- Pages with high traffic but low engagement rate (under 40%) = content quality problem
- Pages with high engagement but low traffic = SEO opportunity (good content, poor visibility)
- Organic percentage below 50% for an established site = SEO underperformance
- Any pages with declining traffic trend = potential ranking loss

**Record in baseline as:** `ga_data` object (see audit-storage.md for schema)

## Step 2: Google Search Console Audit

**Access:** Browser at search.google.com/search-console

**Pull these metrics (Last 90 Days):**

| Metric | Where to Find | Why It Matters |
|--------|--------------|----------------|
| Total Impressions | Performance > Search results | Search visibility |
| Total Clicks | Performance > Search results | Actual traffic from search |
| Average CTR | Performance > Search results | Click-through efficiency |
| Average Position | Performance > Search results | Overall ranking strength |
| Top 20 Queries by Impressions | Performance > Queries tab, sort by impressions | What Google shows the site for |
| Top 20 Queries by Clicks | Performance > Queries tab, sort by clicks | What actually drives traffic |
| Top Pages by Clicks | Performance > Pages tab | Which pages perform in search |
| Index Coverage Issues | Pages > Indexing | Technical health |

**Quick Win Keyword Identification:**
Filter queries by position 8-20 with impressions above 100/month. These are keywords where the site appears on page 1-2 of Google but is not in the top positions. Small improvements here yield fast traffic gains.

Record these separately in the baseline as `quick_win_keywords`.

**What to flag:**
- Keywords ranking 4-10 with high impressions = prime optimization targets
- Keywords ranking 11-20 with high impressions = page 2 opportunities
- Pages with high impressions but CTR below 3% = title tag / meta description problem
- Index coverage errors = technical SEO issues blocking rankings

**Record in baseline as:** `gsc_data` object

## Step 3: Schema Markup Audit

**Access:** Use Google's Rich Results Test (search.google.com/test/rich-results) for each key page

**Audit these pages:**
1. Homepage
2. Each main service page
3. About page
4. Contact page
5. 3-5 most recent blog posts

**For each page, check:**
- What schema types are present (LocalBusiness, Service, FAQ, Article, etc.)
- Are there validation errors (red) or warnings (yellow)?
- Does the schema data match the live GBP data? (rating, review count, address, phone, hours)
- Is there FAQ schema on pages with FAQ content?
- Is there Article schema on blog posts with proper author attribution?

**GBP-Schema Sync Check (Critical):**
Compare these fields exactly:

| Field | GBP Value | Schema Value | Match? |
|-------|-----------|-------------|--------|
| Business Name | | | |
| Street Address | | | |
| Phone Number | | | |
| Star Rating | | | |
| Review Count | | | |
| Business Hours | | | |

Any mismatch erodes trust signals in both traditional and AI search. Flag mismatches as HIGH priority.

**Record in baseline as:** `schema_status` object with types present and issues per page

See schema-templates.md for correct JSON-LD templates and the GBP-Schema Sync Protocol.

## Step 4: Google Business Profile Audit

**Access:** Browser at business.google.com

**SAFETY: Gate 2 applies.** Before any GBP changes, record current map pack position for primary keyword.

**Profile Completeness Check:**

| Element | Status | Notes |
|---------|--------|-------|
| Business Name (matches website exactly) | | |
| Primary Category | | |
| Secondary Categories (3-5 recommended) | | |
| Business Description (750 chars, keyword-rich) | | |
| Address (matches website and schema) | | |
| Phone (matches website and schema) | | |
| Website URL | | |
| Hours (matches website and schema) | | |
| Services Listed | | |
| Products Listed (if applicable) | | |
| Photos (20+ minimum) | | |
| Logo and Cover Photo | | |
| Posts (should have activity within last 7 days) | | |
| Q&A (seeded with common questions) | | |
| Attributes (all relevant ones checked) | | |

**Review Status:**
- Current rating (must match schema AggregateRating exactly)
- Total review count (must match schema reviewCount exactly)
- Response rate (should be 100% of reviews responded to)
- Average response time
- Most recent review date
- Any negative review patterns (recurring complaints)

**Map Pack Position:**
1. Open Chrome incognito
2. Search the primary "[service] + [city]" keyword
3. Record the client's position in the map pack (1, 2, 3, or not present)
4. Note which competitors are in the map pack
5. Screenshot the result

**What to flag:**
- Profile completeness below 80% = quick win opportunity
- No posts in last 30 days = engagement gap
- Reviews not responded to = trust signal loss
- Map pack position 4+ = not visible in local pack
- Category mismatch between GBP and competitors who rank higher

**Record in baseline as:** `gbp_data` object plus `map_pack` object with screenshot path

See gbp-optimization.md for detailed GBP optimization procedures.

## Step 5: Ahrefs Technical Audit

**Access:** Ahrefs MCP tools (preferred) or browser at ahrefs.com

**Domain-Level Metrics:**

Use `site-explorer-metrics` or `site-explorer-domain-rating` to pull:
- Domain Rating (DR)
- Referring Domains count
- Total Backlinks count
- Organic Keywords count
- Organic Traffic estimate

Use `site-explorer-organic-keywords` to pull top ranking keywords with positions.

Use `site-explorer-referring-domains` to assess backlink profile quality.

**Site Audit (if Ahrefs Site Audit project exists):**

Use `site-audit-projects` and `site-audit-issues` to pull:
- Health Score (target: 80+)
- Critical errors (must fix)
- Warnings (should fix)
- Notices (nice to fix)

**Priority technical issues to check:**
1. Broken internal links (404s)
2. Missing or duplicate title tags
3. Missing or duplicate meta descriptions
4. Missing alt text on images
5. Slow-loading pages
6. Mobile usability issues
7. Redirect chains
8. Orphan pages (no internal links pointing to them)
9. Mixed content (HTTP resources on HTTPS pages)
10. Missing canonical tags

**Record in baseline as:** `ahrefs_data` and `technical_health` objects

## Step 6: Core Web Vitals Check

**Access:** Browser at pagespeed.web.dev

**Test both mobile and desktop for:**
1. Homepage
2. Top 3 service pages by traffic
3. Most recent blog post

**Record for each page:**
- LCP (Largest Contentful Paint) - should be under 2.5s
- FID/INP (First Input Delay / Interaction to Next Paint) - should be under 200ms
- CLS (Cumulative Layout Shift) - should be under 0.1
- Overall score (mobile and desktop separately)

**What to flag:**
- Any page with mobile score below 50 = urgent fix needed
- LCP above 4s = likely image or server issue
- CLS above 0.25 = layout shift problem (usually images without dimensions or dynamic content)

**Record in baseline as:** `core_web_vitals` inside `technical_health` object

## Step 7: Compile and Store Baseline

After gathering all data from Steps 1-6:

1. **Format the complete baseline** using the Full Site Baseline schema from audit-storage.md
2. **Save the baseline file** with naming convention: `[client-slug]-full-audit-[YYYY-MM-DD].json`
3. **Store in baseline directory:** `/sessions/[session-id]/seo-baselines/`
4. **Log the storage event** with key metrics summary

**Baseline storage log format:**
```
[YYYY-MM-DD] Stored full_site_baseline for [Business Name]
  File: [filename].json
  Key metrics: DR [X], [X] reviews, [X] rating, map pack #[X]
  Organic sessions (90d): [X] | Avg position: [X]
  Quick wins identified: [count]
  Critical issues: [count]
```

## Step 8: Generate Audit Report

Use the Site Baseline Report template from SKILL.md to generate a human-readable report covering:

1. Traffic overview with organic percentage
2. Search Console performance with top queries
3. Map pack status and competitive position
4. Schema status across key pages (with GBP sync check results)
5. GBP completeness score and review status
6. Technical health score with critical issues
7. Core Web Vitals status
8. Quick win opportunities (ranked by potential impact)
9. Priority action items (ranked: critical > high > medium > low)

**Report should end with a prioritized action plan:**
- Immediate (this week): Critical technical fixes, GBP completeness gaps
- Short-term (this month): Quick win keyword optimization, schema implementation
- Medium-term (1-3 months): Content creation for gap keywords, link building
- Long-term (3-6 months): Authority building, competitive displacement

## Follow-Up Cadence

**Monthly:** Pull fresh data for key metrics, compare against stored baseline, generate comparison report (see audit-storage.md comparison report template)

**Quarterly:** Run full audit (Steps 1-8), store new full baseline, compare against previous quarterly baseline for cumulative progress

**After any major change:** Re-check affected metrics within 48-72 hours to catch any negative impacts early
