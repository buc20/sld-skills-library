# On-Page SEO Audit

Systematic audit of individual pages to identify and fix on-page SEO issues. This is Workflow 4 in the Research-to-Publish pipeline.

## Gate 1: Baseline Before Changes

**MANDATORY.** Before making any on-page changes to an existing page that currently ranks in positions 1-20 for any keyword:

1. Record the page's current rankings in the audit baseline (see audit-storage.md Page-Level Baseline schema)
2. Record current traffic data from GA4 and GSC
3. Document the exact current state of all elements you plan to change
4. Store the baseline with naming convention: `[client-slug]-page-[url-slug]-[YYYY-MM-DD].json`

If you skip the baseline and a change tanks rankings, you have no way to revert to what was working. This is non-negotiable.

**Exception:** New pages that have never been indexed do not need a baseline. They have no existing rankings to protect.

## The 12-Point On-Page Audit

Run this audit on every page before publishing new content AND on existing pages targeted for optimization.

### 1. Title Tag

**What to check:**
- Length: 50-60 characters (Google truncates beyond ~60)
- Primary keyword placement: as close to the beginning as possible
- City/location included for local service pages
- Business name at end (if space allows): "Brake Repair Raleigh | Mike's Auto Shop"
- Unique across the entire site (no duplicate title tags)

**Common problems:**
- Too long (truncated in search results, losing key information)
- Too short (wasting ranking opportunity)
- Keyword stuffed ("Brake Repair | Brake Service | Brake Pads | Brake Repair Raleigh")
- Missing location modifier on local service pages
- Duplicate title tags across multiple pages
- Generic titles ("Services" or "Home")

**Fix priority:** HIGH. Title tag is the single most impactful on-page element.

### 2. Meta Description

**What to check:**
- Length: 150-160 characters
- Primary keyword included naturally
- Contains a specific claim (cost range, years in business, review count, timeframe)
- Ends with value proposition or call to action
- Unique across the entire site

**Common problems:**
- Missing entirely (Google auto-generates, often poorly)
- Too long (truncated, losing the CTA)
- No keyword (misses bold highlighting in SERPs)
- No specific claim (generic and uncompelling)
- Duplicate across pages

**Fix priority:** MEDIUM. Does not directly affect rankings but affects click-through rate significantly.

### 3. H1 Tag

**What to check:**
- Exactly one H1 per page
- Contains primary keyword
- Contains city/location for service pages
- Matches the intent of the page (what the visitor expects to see)
- Different from the title tag (similar but not identical)

**Common problems:**
- Multiple H1 tags (common in WordPress themes that use H1 for logo or site name)
- Missing H1 entirely
- H1 is the site name on every page instead of page-specific
- Keyword missing from H1
- H1 is too long or too short

**Fix priority:** HIGH. H1 signals the primary topic of the page.

### 4. Heading Hierarchy

**What to check:**
- Proper nesting: H1 > H2 > H3 > H4 (no skipped levels)
- H2s cover major sections of the page
- Secondary keywords and PAA questions used in H2s and H3s
- Headings are descriptive (not "Section 1" or "More Info")
- No heading tags used purely for styling (bold text that is not actually a section heading)

**Common problems:**
- Skipped levels (H1 straight to H3)
- Too many H2s (more than 8-10 suggests the page is trying to cover too many topics)
- Heading tags used for visual styling only
- No keywords in subheadings
- Flat structure (all H2s, no H3s for subsections)

**Fix priority:** MEDIUM. Proper hierarchy helps both search engines and users navigate content.

### 5. Content Quality and Depth

**What to check:**
- Word count compared to top 5 competitors for the target keyword
- All topics identified in competitor gap analysis are covered
- Answer-first structure (key information in first 1-2 sentences per section)
- Specific, quantifiable claims (not vague statements)
- Local references throughout (city, neighborhood, landmarks)
- FAQ section with questions sourced from PAA mining
- E-E-A-T signals (author bio, credentials, experience indicators)
- No thin sections (every section adds real value)
- Content reads naturally (not keyword-stuffed)

**Common problems:**
- Thin content (significantly shorter than competing pages)
- Missing topics that all top rankers cover
- Vague, generic content with no local specificity
- No FAQ section (missing FAQ schema opportunity and AI citation opportunity)
- No author attribution (weakens E-E-A-T)
- Keyword stuffing that makes content unreadable

**Fix priority:** HIGH. Content depth and quality are primary ranking factors.

### 6. Image Optimization

**What to check:**
- All images have alt text
- Alt text is descriptive and includes keywords naturally (not keyword-stuffed)
- File names are descriptive: brake-pad-replacement-raleigh.jpg (not IMG_4521.jpg)
- Images are compressed (under 200KB for web, under 100KB preferred)
- Images have width and height attributes set (prevents CLS)
- Images use modern formats (WebP preferred, JPEG/PNG acceptable)
- No broken image links

**Common problems:**
- Missing alt text entirely
- Alt text is just the keyword repeated ("brake repair brake repair raleigh brake service")
- Massive uncompressed images (2MB+ files killing page speed)
- No width/height causing layout shift (CLS issues)
- Stock photos with generic file names
- Broken image links (red X or placeholder)

**Fix priority:** MEDIUM-HIGH. Affects both rankings (alt text, page speed) and user experience.

### 7. Internal Linking

**What to check:**
- Minimum 3 internal links per page
- Links use descriptive anchor text (not "click here" or "learn more")
- Service pages link to related blog posts and vice versa
- Hub-and-spoke architecture maintained (see link-optimization.md)
- No orphan pages (every page has at least one internal link pointing to it)
- No broken internal links (404s)
- Links are contextually relevant (not forced)

**Common problems:**
- Too few internal links (isolated pages that search engines struggle to find)
- Generic anchor text ("click here", "read more")
- All internal links pointing to the homepage (not distributing authority)
- Broken internal links from site restructuring
- No links from blog posts back to service pages (missing the conversion bridge)

**Fix priority:** HIGH. Internal linking is one of the most underutilized on-page factors.

### 8. External Linking

**What to check:**
- 1-3 authoritative external links per page
- Links go to relevant, authoritative sources (manufacturer sites, industry associations, government agencies)
- External links open in new tab (target="_blank")
- No links to competitors
- No links to low-quality or spammy sites
- All external links are working (not 404 or redirected to irrelevant pages)

**Common problems:**
- Zero external links (pages look self-referential to search engines)
- Links to competitors' websites
- Links to low-authority or irrelevant sites
- Broken external links
- Too many external links diluting page authority

**Fix priority:** LOW-MEDIUM. Important for trust signals but not as impactful as internal linking.

### 9. URL Structure

**What to check:**
- Short and keyword-rich: /brake-repair or /brake-repair-raleigh
- Lowercase with hyphens between words
- No unnecessary words (no /our-services/brake-repair-service-page)
- No dates in URL for evergreen content
- No query parameters or session IDs
- HTTPS (not HTTP)
- Matches the site's URL hierarchy logically

**Common problems:**
- URLs with dates that make content look outdated
- Excessively long URLs with unnecessary words
- Uppercase letters or underscores
- Dynamic URLs with query parameters (?id=123&page=brake)
- HTTP pages on an HTTPS site (mixed content)

**Fix priority:** LOW for existing pages (changing URLs is risky and requires redirects). HIGH for new pages (get it right the first time).

**WARNING:** Never change an existing URL without implementing a 301 redirect from the old URL to the new one. Changing URLs without redirects destroys existing rankings and backlink value.

### 10. Schema Markup

**What to check:**
- Appropriate schema types present for the page type:
  - Service pages: Service + FAQ + LocalBusiness @graph (schema-templates.md Template 6)
  - Blog posts: Article + FAQ (schema-templates.md Templates 4 and 3)
  - FAQ pages: FAQPage (schema-templates.md Template 3)
  - Homepage: LocalBusiness with full properties (schema-templates.md Template 1)
- Schema validates in Google Rich Results Test (no errors)
- AggregateRating matches current GBP data exactly (rating and review count)
- Address, phone, hours match GBP exactly (GBP-Schema Sync Protocol in schema-templates.md)
- FAQ schema content matches visible FAQ content on the page word-for-word
- datePublished and dateModified present on Article schema

**Common problems:**
- No schema markup at all
- Schema present but has validation errors
- AggregateRating does not match current GBP data (stale values)
- FAQ schema does not match visible content (Google may penalize this)
- Address or phone mismatch between schema and GBP
- Missing FAQ schema on pages with FAQ sections

**Fix priority:** HIGH. Schema directly impacts rich results and AI search citation. See schema-templates.md for implementation.

### 11. Page Speed

**What to check:**
- Test at pagespeed.web.dev for both mobile and desktop
- LCP (Largest Contentful Paint): target under 2.5 seconds
- FID/INP (Interaction to Next Paint): target under 200ms
- CLS (Cumulative Layout Shift): target under 0.1
- Overall performance score: target 70+ mobile, 85+ desktop

**Common problems:**
- Uncompressed images (most common cause of slow LCP)
- Render-blocking JavaScript or CSS
- No browser caching configured
- Large page weight (2MB+ total)
- No lazy loading on below-the-fold images
- Layout shift from images without dimensions or dynamic content injection

**Fix priority:** MEDIUM-HIGH. Core Web Vitals are a confirmed ranking factor.

### 12. Mobile Responsiveness

**What to check:**
- Page displays correctly on mobile viewport (375px width)
- Text is readable without zooming
- Buttons and links are tap-friendly (minimum 44x44px touch targets)
- No horizontal scrolling
- Images resize properly
- Forms are usable on mobile
- Pop-ups do not cover content on mobile (Google penalizes intrusive interstitials)

**Common problems:**
- Content overflows on mobile (horizontal scroll)
- Text too small to read
- Touch targets too close together
- Full-width tables that do not scroll or collapse
- Pop-ups that block content on mobile

**Fix priority:** HIGH. Google uses mobile-first indexing. If the mobile version is broken, rankings suffer.

## On-Page Audit Report Template

```
# On-Page SEO Audit: [Page URL]
Date: [Date]
Auditor: [Name/AI]

## Page Overview
- Target Keyword: [keyword] (vol: X, KD: X)
- Current Position: [X] (from GSC data)
- Current Monthly Clicks: [X] (from GSC data)
- Page Type: [Service / Blog / FAQ / Location]
- Word Count: [X] (competitor avg: [X])
- Baseline Stored: [Yes/No] [filename if yes]

## Audit Results

| # | Element | Status | Issue | Priority | Action |
|---|---------|--------|-------|----------|--------|
| 1 | Title Tag | Pass/Fail | [description] | High/Med/Low | [fix] |
| 2 | Meta Description | Pass/Fail | [description] | High/Med/Low | [fix] |
| 3 | H1 Tag | Pass/Fail | [description] | High/Med/Low | [fix] |
| 4 | Heading Hierarchy | Pass/Fail | [description] | High/Med/Low | [fix] |
| 5 | Content Depth | Pass/Fail | [description] | High/Med/Low | [fix] |
| 6 | Images | Pass/Fail | [description] | High/Med/Low | [fix] |
| 7 | Internal Links | Pass/Fail | [description] | High/Med/Low | [fix] |
| 8 | External Links | Pass/Fail | [description] | High/Med/Low | [fix] |
| 9 | URL Structure | Pass/Fail | [description] | High/Med/Low | [fix] |
| 10 | Schema Markup | Pass/Fail | [description] | High/Med/Low | [fix] |
| 11 | Page Speed | Pass/Fail | [description] | High/Med/Low | [fix] |
| 12 | Mobile | Pass/Fail | [description] | High/Med/Low | [fix] |

## GEO Readiness Check
- [ ] Answer-first structure in sections
- [ ] Specific, quantifiable claims present
- [ ] Local references throughout
- [ ] Entity reinforcement (name, credentials, location)
- [ ] FAQ section with schema
- [ ] Author bio with credentials
- [ ] External authority citations
- [ ] dateModified current

## Score: [X/12 Passing]

## Priority Actions (Ordered by Impact)
1. [Highest impact fix]
2. [Second highest]
3. [Third highest]
```

## Pre-Audit Procedure

Before running the audit on any existing page:

1. **Pull current GSC data** for the page (impressions, clicks, CTR, average position over last 90 days)
2. **Pull current GA4 data** for the page (sessions, engagement rate, conversions over last 90 days)
3. **Store page-level baseline** if the page ranks positions 1-20 for any keyword (see audit-storage.md)
4. **Check if page is cited in any AI Overviews** for its target keywords (see geo-ai-optimization.md monitoring section)

If the page IS cited in AI Overviews: proceed with extreme caution. Minor improvements only. Do not restructure content that is actively being cited.

## Post-Audit Procedure

After implementing fixes:

1. **Test all changes** before going live (schema validation, link checks, mobile preview)
2. **Clear all caches** (plugin cache, CDN cache, browser cache)
3. **Submit URL** to Google Search Console for re-indexing
4. **Monitor within 48-72 hours** for any ranking changes
5. **Compare against baseline** at 7 days and 30 days post-change
6. **Record changes** in the audit log with date, what changed, and the baseline reference

If rankings drop after changes: compare current page against stored baseline to identify what changed and consider reverting specific modifications.

## Batch Audit Process

When auditing an entire site (not just one page):

1. **Start with the highest-traffic pages** (top 10 by organic sessions from GA4)
2. **Then audit pages ranking 4-20** for high-volume keywords (quick win opportunities from site-audit.md)
3. **Then audit service pages** not yet ranking
4. **Then audit blog posts** by traffic potential
5. **Record all findings** in a single batch audit spreadsheet
6. **Prioritize fixes** by: impact on traffic potential x ease of implementation
7. **Implement fixes** in priority order, one page at a time
8. **Wait 2-4 weeks** between major rounds of changes to isolate the impact of each change
