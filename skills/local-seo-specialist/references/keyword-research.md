# Keyword Research + PAA Mining

Find keywords customers search AND the exact questions they ask Google. This is Workflow 2 in the Research-to-Publish pipeline.

## Why PAA Mining Is Mandatory

People Also Ask boxes are free competitive intelligence straight from Google. They tell you the exact questions searchers ask about your client's services, in their own language. Every piece of content you create should be informed by PAA data. Skipping this step produces generic content that loses to competitors who answer the real questions.

## Step 1: Seed Keyword Development

Start with the client's core services and location. Build seed patterns using this formula:

**Pattern:** [service] + [location modifier]

**Location modifiers (use all that apply):**
- City name (e.g., "Raleigh")
- City + State (e.g., "Raleigh NC")
- "near me"
- Neighborhood names (e.g., "North Hills", "Downtown Raleigh")
- County name (e.g., "Wake County")

**Service modifiers (expand each core service):**
- Base service: "brake repair"
- Specific sub-services: "brake pad replacement", "rotor resurfacing", "brake fluid flush"
- Problem-based: "squealing brakes", "soft brake pedal", "brake warning light"
- Cost-based: "brake repair cost", "how much does brake repair cost"
- Comparison: "brake repair vs replacement"

**Example seed list for an auto repair shop in Raleigh:**
```
auto repair raleigh
auto repair raleigh nc
auto repair near me
brake repair raleigh
brake pad replacement raleigh nc
transmission repair raleigh
engine diagnostics raleigh nc
oil change raleigh
check engine light raleigh
ac repair auto raleigh
```

Generate 20-50 seed keywords covering all primary services plus location combinations.

## Step 2: Ahrefs Keyword Research

**Using MCP tools (preferred):**

Use `keywords-explorer-overview` with the seed keywords to pull:
- Search volume (monthly)
- Keyword Difficulty (KD)
- CPC (indicates commercial value)
- SERP features present (local pack, featured snippet, PAA, AI Overview)

Use `keywords-explorer-matching-terms` to expand the seed list with related keywords Google associates with your seeds.

Use `keywords-explorer-related-terms` to find "also rank for" keywords that top-ranking pages target.

**Key fields to capture for each keyword:**

| Field | What It Tells You |
|-------|------------------|
| Volume | Demand level |
| KD | How hard it is to rank |
| CPC | Commercial intent (higher CPC = more valuable) |
| Traffic Potential | Total traffic the #1 page gets for this cluster |
| Parent Topic | The broader topic this keyword belongs to |
| SERP Features | Local pack, PAA, AI Overview, featured snippet |

**Filtering criteria for local service businesses:**
- Volume: 10+ monthly (local keywords have lower volume than national)
- KD: Under 40 preferred for quick wins, up to 60 for competitive keywords
- CPC: Above $5 signals strong commercial intent worth targeting
- SERP features: Keywords with local pack are priority for local businesses

## Step 3: PAA Mining (Mandatory for Content Creation)

PAA mining feeds directly into FAQ schema, blog post structure, and AI search optimization. Do not skip this step.

**Method 1: Manual SERP Scraping (Most Accurate)**

1. Open Chrome incognito (prevents personalization bias)
2. Search each primary keyword (e.g., "brake repair raleigh")
3. Look for the "People Also Ask" box in results
4. Click each PAA question to expand it AND to trigger Google showing more questions
5. Record all questions shown (clicking questions reveals 2-4 more each time)
6. Repeat for each primary keyword

**Capture format:**
```
Seed Keyword: brake repair raleigh
PAA Questions Found:
1. How much does brake repair cost in Raleigh?
2. How long does brake repair take?
3. How do I know if my brakes need repair?
4. Is it safe to drive with grinding brakes?
5. What is the average cost of a brake job?
6. Should I replace all 4 brake pads at once?
7. How much does Midas charge for brake pads?
8. Can you drive with worn brake pads?
```

**Method 2: Ahrefs PAA Data**

Use `keywords-explorer-overview` and check if PAA is listed in SERP features for each keyword. Ahrefs also shows some PAA questions in keyword data.

Use `serp-overview` for specific keywords to see what SERP features appear, including PAA presence.

**Method 3: Cross-Reference Multiple Seeds**

The same PAA questions often appear across related keywords. Track which questions show up repeatedly because those are the highest-priority questions to answer on your site.

**PAA Mining Output:**
Organize all PAA questions into categories:

| Category | Questions | Content Target |
|----------|-----------|---------------|
| Cost/Pricing | "How much does X cost in [city]?" | Service pages, blog posts |
| Process/Timeline | "How long does X take?" | Service pages, FAQ sections |
| Signs/Symptoms | "How do I know if I need X?" | Blog posts, educational content |
| DIY vs Pro | "Can I do X myself?" | Blog posts (answer: here is when to call a pro) |
| Comparison | "X vs Y, which is better?" | Comparison blog posts |
| Safety | "Is it safe to drive with X?" | Blog posts, FAQ sections |

## Step 4: GSC Cross-Reference

Check what keywords the site already ranks for. This prevents targeting keywords where you already have traction (optimize existing pages instead of creating new ones).

**Using GSC data from site audit baseline:**
1. Compare Ahrefs keyword list against GSC query data
2. Mark keywords where the site already ranks positions 1-20
3. For keywords ranking 4-10: optimize existing page (do not create new content)
4. For keywords ranking 11-20: consider whether to optimize existing page or create new content
5. For keywords not ranking at all: these need new content

**Cross-Reference Decision Matrix:**

| Current Position | Volume | Action |
|-----------------|--------|--------|
| 1-3 | Any | Protect. Do not change without Gate 3 approval |
| 4-10 | 100+ | Optimize existing page (title, content, schema) |
| 4-10 | Under 100 | Low priority optimization |
| 11-20 | 500+ | High priority: optimize or create new content |
| 11-20 | Under 500 | Medium priority: optimize existing if page exists |
| Not ranking | 500+ | Create new content targeting this keyword |
| Not ranking | 100-499 | Create content if it fits content calendar |
| Not ranking | Under 100 | Only target as secondary keyword on existing pages |

## Step 5: Keyword Categorization

Sort all keywords into three buckets. This determines what kind of content each keyword needs.

### Money Keywords (Commercial / Transactional Intent)
The searcher wants to buy or hire someone.

**Signals:** CPC above $5, includes "repair", "service", "cost", "price", "near me", "best"
**Examples:** "brake repair raleigh", "transmission service near me", "best auto mechanic raleigh nc"
**Content target:** Service pages, landing pages

### Content Keywords (Informational Intent)
The searcher wants to learn something. These build authority and feed the top of funnel.

**Signals:** Lower CPC, includes "how to", "why", "what is", "signs of", "vs"
**Examples:** "how to know if brakes need replacement", "signs of transmission problems", "synthetic vs conventional oil"
**Content target:** Blog posts, guides, educational content

### FAQ Keywords (Question-Based)
Direct questions sourced from PAA mining. These are goldmines for FAQ schema and AI search citation.

**Signals:** Full question format, directly from PAA boxes
**Examples:** "How much does brake repair cost in Raleigh?", "How long does an oil change take?"
**Content target:** FAQ sections on service pages, dedicated FAQ posts, FAQ schema markup

## Step 6: Competitive Keyword Gap Analysis

Find keywords competitors rank for that your client does not.

**Using Ahrefs MCP tools:**

Use `site-explorer-organic-competitors` to identify the client's actual organic competitors (not just business competitors).

Use `site-explorer-organic-keywords` for each top competitor to see what they rank for.

Compare competitor keyword lists against client keyword list. Keywords where competitors rank and client does not = content gaps.

**Prioritize gaps by:**
1. Volume (higher volume = more traffic potential)
2. Competitor position (if competitor ranks 5-20, you can potentially outrank them)
3. Commercial value (higher CPC = more valuable traffic)
4. Content effort (can you create better content than what currently ranks?)

## Step 7: Keyword Prioritization Matrix

Score each keyword opportunity on a 1-5 scale across four factors:

| Factor | 1 (Low) | 3 (Medium) | 5 (High) |
|--------|---------|------------|----------|
| Volume | Under 50/mo | 50-500/mo | 500+/mo |
| Commercial Value | CPC under $3 | CPC $3-$10 | CPC $10+ |
| Rankability | KD 60+ | KD 30-59 | KD under 30 |
| Business Relevance | Tangential service | Secondary service | Primary service |

**Total score (max 20) determines priority:**
- 16-20: Immediate priority. Create or optimize content now.
- 11-15: High priority. Schedule for this month.
- 6-10: Medium priority. Add to content calendar.
- Under 6: Low priority. May not be worth the effort.

## Step 8: Keyword-to-Page Mapping

Assign every priority keyword to a specific page (existing or planned).

**Rules:**
- One primary keyword per page (the main target in title tag and H1)
- 2-5 secondary keywords per page (used in H2s, body content, meta description)
- FAQ keywords map to FAQ sections on the most relevant page
- Never target the same primary keyword on two different pages (causes cannibalization)

**Mapping format:**
```
Page: /brake-repair (existing)
  Primary: brake repair raleigh (vol: 880, KD: 32)
  Secondary: brake pad replacement raleigh nc, brake service raleigh, brake repair cost raleigh
  FAQ: How much does brake repair cost in Raleigh?, How long does brake repair take?, How do I know if my brakes need repair?
  Status: Optimize existing page

Page: /blog/signs-brakes-need-repair (new)
  Primary: signs brakes need replacement (vol: 1,200, KD: 25)
  Secondary: when to replace brake pads, brake wear symptoms, grinding noise when braking
  FAQ: Is it safe to drive with grinding brakes?, Should I replace all 4 brake pads at once?
  Status: Create new blog post
```

## Output: Keyword Research Brief

The final deliverable from this workflow feeds into content creation (Workflow 5) and competitor analysis (Workflow 3).

```
# Keyword Research Brief: [Business Name]
Date: [Date]

## Primary Money Keywords (Top 10 by Priority Score)
| Keyword | Volume | KD | CPC | Priority | Target Page |
|---------|--------|-----|-----|----------|-------------|

## Content Keywords (Top 10 Opportunities)
| Keyword | Volume | KD | Intent | Target Content |
|---------|--------|-----|--------|----------------|

## PAA Questions by Service Category
### [Service 1]
1. [question]
2. [question]

### [Service 2]
1. [question]
2. [question]

## Quick Win Keywords (Currently Ranking 4-20)
| Keyword | Current Position | Volume | Target Page | Action |
|---------|-----------------|--------|-------------|--------|

## Competitive Gaps (Keywords Competitors Rank For, Client Does Not)
| Keyword | Volume | Top Competitor | Their Position | Opportunity |
|---------|--------|---------------|---------------|-------------|

## Keyword-to-Page Map
[Full mapping as described in Step 8]
```

Store this brief alongside the audit baseline for reference during content creation.
