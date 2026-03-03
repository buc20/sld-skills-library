# SERP Gap Analysis + Competitor Intelligence

Understand the competitive landscape, find exploitable gaps, and analyze what AI search is doing for your target keywords. This is Workflow 3 in the Research-to-Publish pipeline.

## Why Live SERP Analysis Is Non-Negotiable

Ahrefs data tells you what happened. Live SERP scraping tells you what is happening right now. AI Overviews, PAA boxes, featured snippets, and local pack results change frequently. If you only look at Ahrefs data, you miss the AI search layer that is increasingly where people get their answers. Always scrape the live SERP before making content decisions.

## Step 1: Identify Real Competitors

There are two types of competitors for local businesses, and you need to track both.

### Business Competitors
Shops that compete for the same customers in the same area. The client knows who these are.

**How to identify:**
- Ask the client: "Who do you compete with for customers?"
- Search "[service] + [city]" and note businesses in the map pack
- Check GBP "similar businesses" section
- Look at who shows up in local directories (Yelp, Angi, BBB)

### Organic Competitors
Sites that rank for the same keywords, even if they are not local businesses. These include Yelp pages, Angi listings, national chains, and content sites.

**How to identify using Ahrefs:**
Use `site-explorer-organic-competitors` with the client's domain to get a list ranked by keyword overlap. Filter to competitors with similar DR range (+/- 15 points) for realistic comparison.

**Competitor shortlist:** Select 5 business competitors and 3-5 organic competitors for analysis. Too many dilutes the analysis.

## Step 2: Domain Authority Comparison

**Using Ahrefs MCP tools:**

For the client and each competitor, pull:

Use `site-explorer-domain-rating` for each domain:
- Domain Rating (DR)
- Backlink count (via `site-explorer-backlinks-stats`)
- Referring domains count

Use `site-explorer-metrics` for each domain:
- Organic keywords count
- Organic traffic estimate

**Format as comparison table:**

| Domain | DR | Ref Domains | Backlinks | Organic Keywords | Est. Traffic |
|--------|-----|-------------|-----------|-----------------|-------------|
| Client | | | | | |
| Comp 1 | | | | | |
| Comp 2 | | | | | |
| Comp 3 | | | | | |
| Comp 4 | | | | | |
| Comp 5 | | | | | |

**What this tells you:**
- If client DR is significantly lower than competitors, link building is a priority
- If client has comparable DR but fewer organic keywords, content gaps exist
- If competitor has low DR but ranks well, their on-page SEO and content are strong (study and replicate)

## Step 3: Live SERP Scraping

This step is mandatory before any content creation. Scrape the actual Google results page for each primary keyword.

**Process:**
1. Open Chrome incognito mode
2. Search each primary keyword (start with top 5 money keywords)
3. Document everything you see on the results page

**Record for each keyword:**

### SERP Feature Map
| Feature | Present? | Details |
|---------|----------|---------|
| AI Overview | Yes/No | What sources are cited? What questions does it answer? |
| Local Pack (Map) | Yes/No | Which 3 businesses appear? Is client included? |
| Featured Snippet | Yes/No | What format (paragraph, list, table)? Which site owns it? |
| People Also Ask | Yes/No | List all questions shown (click to expand for more) |
| Knowledge Panel | Yes/No | What entity? |
| Sitelinks | Yes/No | Which site? |
| Images Pack | Yes/No | What type of images? |
| Video Results | Yes/No | YouTube? Which channels? |
| Ads (top) | Yes/No | How many? Which businesses? |
| Ads (bottom) | Yes/No | How many? |

### AI Overview Analysis (If Present)
This is critical for GEO strategy. When an AI Overview appears:

1. **Read the full AI Overview text.** What information does it include?
2. **Check cited sources.** Which websites does Google cite? Are they local businesses or national sites?
3. **Note the questions it answers.** These are the exact questions your content must answer.
4. **Compare against client's content.** Does the client's site cover the same information?
5. **Identify the gap.** What does the AI Overview include that the client's content does not?

**If client IS cited in AI Overview:** Document and protect. Do not make major changes to the cited content without Gate 3 approval.

**If client IS NOT cited but competitors are:** Analyze cited pages for structure, schema, and content depth. This is your blueprint for optimization.

**If no local businesses are cited:** This is an opportunity. Create the most comprehensive, locally-specific content for this topic with proper FAQ schema.

### Organic Results Analysis (Top 10)
For each of the top 10 organic results, note:
- URL and domain
- Title tag (exact text)
- Meta description (exact text)
- Whether it is a service page, blog post, directory listing, or something else
- Approximate word count (visit the page)
- Does it have FAQ schema?
- Does it have a clear heading structure?
- What topics does it cover that the client's page does not?

## Step 4: Content Gap Analysis

Compare the client's content against what ranks in the top 10 for each primary keyword.

**For each target keyword, answer:**

1. **Does the client have a page targeting this keyword?**
   - If no: content creation needed
   - If yes: compare against top rankers

2. **How does the client's content depth compare?**
   - Word count comparison (client vs. average of top 5)
   - Topics covered (list what top 5 cover that client does not)
   - FAQ coverage (do top rankers have FAQs the client lacks?)

3. **How does the client's on-page SEO compare?**
   - Title tag optimization
   - H1 and heading structure
   - Schema markup
   - Internal linking to/from the page

4. **What unique angle can the client provide?**
   - Local expertise (specific to their city/neighborhood)
   - Real experience (case studies, before/after, specific job stories)
   - Data the competitors do not have (pricing specific to their market, local statistics)
   - Author credentials (ASE certification, years of experience)

**Content Gap Output Format:**

```
Keyword: brake repair raleigh (880/mo, KD 32)

Client Page: /brake-repair (exists, 780 words)
Top 5 Average Word Count: 1,850 words
Content Depth Gap: 1,070 words short

Topics Client Is Missing:
- Brake repair cost breakdown by vehicle type
- How to choose between repair and replacement
- Signs brake rotors need replacement (separate from pads)
- Seasonal considerations for brake maintenance

FAQ Questions Not Covered:
- How much does brake repair cost at a dealership vs independent shop?
- Can I drive with the brake warning light on?
- How often should brakes be inspected?

Schema Gap:
- Client: Service schema only
- Top ranker #1: Service + FAQ + LocalBusiness @graph
- Top ranker #3: Service + FAQ + HowTo

Recommended Actions:
1. Expand content to 2,000+ words covering missing topics
2. Add FAQ section with 5-8 questions from PAA mining
3. Add FAQ schema and upgrade to @graph pattern
4. Add cost comparison table (high value for featured snippet)
```

## Step 5: Backlink Gap Analysis

Find where competitors get their backlinks and identify opportunities the client can replicate.

**Using Ahrefs MCP tools:**

Use `site-explorer-referring-domains` for top 3 competitors to see their backlink sources.

**Classify competitor backlinks:**

| Source Type | Examples | Replicable? |
|-------------|---------|-------------|
| Local directories | Yelp, BBB, Angi, Chamber of Commerce | Yes, submit client to same directories |
| Industry associations | ASE, AAA approved, manufacturer programs | Yes, if client qualifies |
| Local news/media | Local newspaper features, community blogs | Yes, through outreach |
| Sponsorships | Local sports teams, events, charities | Yes, through community involvement |
| Guest posts | Industry blogs, local business blogs | Yes, through content outreach |
| Resource pages | "Best auto repair in [city]" roundups | Yes, through outreach |
| Social profiles | Facebook, LinkedIn, Instagram | Yes, create and optimize |

**Prioritize backlink opportunities by:**
1. Relevance (local and industry-relevant links carry more weight)
2. Authority (higher DR domains pass more value)
3. Effort (low-effort opportunities first: directories, profiles, existing relationships)
4. Client capability (does the client have the resources/credentials for this?)

For external link BUILDING and outreach execution, hand off to the **link-building-outreach** skill. This workflow identifies the opportunities; that skill executes the campaigns.

## Step 6: GBP Competitor Analysis

Compare the client's GBP against competitors in the map pack.

**For each map pack competitor, record:**

| Element | Client | Competitor 1 | Competitor 2 | Competitor 3 |
|---------|--------|-------------|-------------|-------------|
| Rating | | | | |
| Review Count | | | | |
| Primary Category | | | | |
| Secondary Categories | | | | |
| Photos Count | | | | |
| Post Frequency | | | | |
| Response to Reviews | | | | |
| Services Listed | | | | |
| Q&A Present | | | | |

**What to look for:**
- Review gap: If competitors have 200+ reviews and client has 50, review generation is priority
- Category advantage: Are competitors using secondary categories the client is not?
- Photo advantage: Competitors with 50+ photos often rank higher than those with 10
- Post frequency: Active posting signals a maintained business to Google
- Response pattern: Competitors who respond to all reviews build more trust

## Step 7: Weakness Identification and Strategy

Synthesize all findings into an actionable competitive strategy.

**Identify competitor weaknesses you can exploit:**

1. **Thin content pages** ranking for valuable keywords = create deeper content
2. **No FAQ schema** on pages that rank with PAA questions = add FAQ schema to your pages
3. **Low review count** from a map pack competitor = aggressive review generation can displace them
4. **No AI Overview citation** for any local business = first-mover advantage for GEO optimization
5. **Outdated content** (published 2+ years ago, never updated) = fresh content with dateModified schema
6. **No local specificity** in national/directory content = hyper-local content beats generic
7. **Missing schema markup** on competitor pages = implement comprehensive schema before they do

## Output: Competitive Intelligence Report

```
# Competitive Intelligence Report: [Business Name]
Date: [Date]

## Domain Authority Landscape
[Comparison table from Step 2]

## SERP Feature Opportunities
| Keyword | AI Overview | Featured Snippet | Local Pack | Client Position |
|---------|-------------|-----------------|------------|----------------|

## Top 3 Content Gaps (Highest Impact)
1. [Keyword] - [What is missing and what to create]
2. [Keyword] - [What is missing and what to create]
3. [Keyword] - [What is missing and what to create]

## Backlink Opportunities (Top 10 Replicable Sources)
| Source | Type | Competitor Has | Client Has | Action |
|--------|------|---------------|------------|--------|

## GBP Competitive Position
[Table from Step 6]

## Competitor Weaknesses to Exploit
1. [Weakness] - [How to exploit it]
2. [Weakness] - [How to exploit it]
3. [Weakness] - [How to exploit it]

## Recommended Priority Actions
1. [Highest impact action]
2. [Second highest]
3. [Third highest]
```

Store this report alongside the site audit baseline for reference during content creation and link building campaigns.