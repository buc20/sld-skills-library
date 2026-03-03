# Risk Management & Penalty Avoidance

Link building safety is about understanding Google's manual action triggers and staying in the natural zone. This reference covers the 4 Safety Gates and how to audit for penalty risk.

## Understanding Google Manual Actions

A manual action is a penalty applied by Google after humans review a website. Manual actions for unnatural links typically result in:
- Loss of organic rankings (sometimes for months)
- Loss of visibility in local pack
- De-indexing of pages or entire site (rare but possible)

Manual actions are recoverable, but recovery requires months of clean link acquisition and a manual reconsideration request.

**The best strategy: Don't get penalized in the first place.**

---

## The 4 Safety Gates

Safety gates are checkpoints that prevent risky link building patterns. Run each gate after every 10 new backlinks, then monthly as a standard practice.

### Safety Gate 1: Link Source Diversity

**Rule:** No single source should account for >20% of backlinks.

**Example:** If a client has 50 total backlinks:
- Partner exchanges: 0-10 links (0-20%)
- Directory citations: 0-10 links (0-20%)
- News/editorial: 0-10 links (0-20%)
- Sponsorships: 0-10 links (0-20%)
- Associations: 0-10 links (0-20%)

**Why it matters:** If 30 of 50 links come from partner exchanges, Google sees an unnatural pattern of manual link acquisition. Diversity signals natural link earning.

**Check quarterly:**
```
For each link source type:
Source Link Count = COUNT backlinks from that source
Total Backlinks = COUNT all dofollow backlinks
% = (Source Link Count / Total Backlinks) × 100
Alert if any source > 20%
```

---

### Safety Gate 2: Anchor Text Distribution

**Rule:** Exact match anchors must stay below 5% of total backlinks. (See anchor-text-safety.md for full details.)

**Monthly check:**
```
Exact Match % = (Exact Match Count / Total Backlinks) × 100
Alert if Exact Match % > 5%
```

---

### Safety Gate 3: Reciprocal Links

**Rule:** Reciprocal links must stay below 30% of total backlinks.

Reciprocal = "We link to you, you link back to us"

**Why the cap?** Reciprocal links are the easiest to do at scale, so Google watches for them. A healthy link profile has mostly one-way links (you get a link but don't give one back).

**Check monthly:**
```
Reciprocal Link Count = COUNT where you also link back to that domain
Total Backlinks = COUNT all dofollow backlinks
Reciprocal % = (Reciprocal Count / Total Backlinks) × 100
Alert if Reciprocal % > 30%
```

---

### Safety Gate 4: Link Velocity & Pattern Anomalies

**Rule:** No sudden spikes in link acquisition. Growth should be gradual.

**Why it matters:** 0 links in January, then 50 links in February looks artificial. Google flags sudden changes.

**Healthy growth pattern:**
- Month 1: 5-10 new backlinks
- Month 2: 5-10 new backlinks
- Month 3: 5-10 new backlinks
- Ongoing: 3-8 per month

**Red flags:**
- Jumping from 2 links/month to 20 links/month in one month
- Sudden shift in anchor text distribution (20% exact match → 40% exact match)
- Sudden shift in link source type (previously 80% directories, now 50% directories + 30% exact-match partner links)

**Check monthly:**
```
Plot new backlinks per month (last 3-6 months)
Alert if:
- New backlinks increase >200% month-over-month
- Anchor text distribution shifts >5% in any category
- Link source distribution shifts >10% in any category
```

---

## Red Flag Patterns That Trigger Manual Actions

| Red Flag | Example | Risk | Fix |
|----------|---------|------|-----|
| Exact match > 5% | "HVAC repair Denver" on 15 of 200 links | CRITICAL | Stop exact match links for 30 days. Diversify aggressively. |
| Single anchor repeats 10+ times | Same phrase in 10+ different backlinks | CRITICAL | Request anchor text changes from top 5 instances. Audit for pattern. |
| All links from one tactic | 80% of links from partner exchanges | HIGH | Start using 5-6 tactics. Diversify source types. |
| Reciprocal > 30% | 70 of 200 links are reciprocal | HIGH | Stop reciprocal link outreach for 30 days. Focus on one-way links. |
| Link spike | 0 links month 1, 40 links month 2 | HIGH | Spread links over longer time period. Return to 5-10/month. |
| Money keywords only | All anchors are "HVAC near me", "cheap HVAC", "best HVAC" | MEDIUM | Introduce branded, generic, topical anchors. No all-keyword anchors. |
| Branded anchor = 0% | No brand name used as anchor text | MEDIUM | Add branded anchors to 30-50% of new links. |
| Links from unrelated industries | HVAC company gets links from gambling sites, forex sites | CRITICAL | Disavow immediately. Audit for PBN involvement. |

---

## Pre-Launch Audit Checklist

Before building any links, audit the existing backlink profile for patterns:

### Step 1: Export Current Backlinks
- Use Ahrefs site-explorer-all-backlinks
- Export: source domain, anchor text, link type (dofollow/nofollow), page type

### Step 2: Run All 4 Safety Gates
- **Gate 1:** Check link source diversity (no >20%)
- **Gate 2:** Check anchor text distribution (exact match <5%)
- **Gate 3:** Check reciprocal links (reciprocal <30%)
- **Gate 4:** Check link velocity (no sudden spikes in last 3-6 months)

### Step 3: Manual Review
- Spot-check 10-20 backlinks for:
  - Spam indicators (keyword-stuffed, unrelated content)
  - PBN indicators (thin content, multiple domains on same IP)
  - Foreign language spam links
  - Adult/gambling/pharmaceutical content
  - Links from known bad neighborhoods

### Step 4: Risk Assessment
| Finding | Action |
|---------|--------|
| All 4 gates clear + manual review clean | Safe to build. Proceed. |
| 1-2 gate warnings | Cautious. Address flagged issues before aggressive building. |
| Multiple gate violations | Red alert. This profile may already be at risk. Consider disavow strategy before building new links. |
| Obvious spam or PBN involvement | Critical. Consider disavow immediately. Audit for manual action risk. |

---

## Recovery from Over-Optimization

**If exact match > 5%, reciprocal > 30%, or link velocity spiked:**

### Immediate Actions (Week 1)
1. **Stop the risky tactic immediately.** No more exact match, reciprocal, or bulk links.
2. **Document the issue.** Record the date, metrics, and pattern.
3. **Plan correction.** Decide whether to request anchor text changes or disavow bad links.

### Short-Term Actions (Weeks 2-4)
1. **Shift all new outreach to safe tactics.** 100% branded, generic, topical, and partial match anchors.
2. **Request anchor text changes** from 5-10 high-impact exact match links (if relationships allow).
3. **Monitor closely.** Check metrics weekly.

### Medium-Term Actions (Months 2-3)
1. **Build diverse links gradually.** 5-10 new links per month from different sources.
2. **Never repeat the pattern.** Keep exact match <5%, reciprocal <30%, velocity smooth.
3. **Monthly audits.** Run all 4 gates monthly.

### Long-Term Actions (Months 3-12)
1. **If no manual action received:** Continue safe link building. Monitor growth rates.
2. **If manual action received:** Begin recovery process:
   - Fix all violations (lower exact match, reciprocal, anchor diversity)
   - Consider disavowing low-quality links
   - Wait 2-3 months of clean link acquisition
   - File manual reconsideration request
   - Recovery typically takes 3-6 months

---

## When to Disavow Links

Disavow links in these cases:

1. **Confirmed low-quality links:**
   - Links from obvious spam sites
   - Links from PBNs or link farms
   - Links from unrelated industries (e.g., HVAC company linked from casino site)
   - Links with keyword-stuffed anchor text you didn't create

2. **After link buying or PBN use:**
   - If client previously bought links or used PBNs
   - Identify all known bad sources
   - Create disavow list immediately
   - Do NOT build new links until disavow is processed (2-4 weeks)

3. **Over-optimization recovery:**
   - Only if manually actionable violations exist
   - Use disavow as last resort to show Google good faith
   - Most over-optimization recovers through natural diversification, not disavow

**Warning:** Disavow is a nuclear option. Use sparingly and only when clear benefit outweighs risk.

---

## Monthly Risk Checklist

Run this checklist every month to stay ahead of penalties:

- [ ] Export backlinks from Ahrefs
- [ ] Run all 4 Safety Gates (diversity, anchor text, reciprocal, velocity)
- [ ] Spot-check 10-20 backlinks for spam indicators
- [ ] Review new links added this month (source, anchor, quality)
- [ ] Alert if any gate triggered (exact match >5%, reciprocal >30%, source >20%, velocity spike >200%)
- [ ] Document findings in risk tracking spreadsheet
- [ ] Take corrective action if needed (shift tactics, request changes, etc.)

---

## Tools for Risk Management

| Tool | Use | Cost |
|------|-----|------|
| Ahrefs site-explorer-all-backlinks | Export backlink data for gate checks | Subscription |
| Spreadsheet | Track metrics over time, identify trends | Free |
| Google Search Console | Monitor for manual actions | Free |
| Disavow tool | Upload disavow list if needed | Free (in GSC) |

---

## Philosophy

Link building safety is not about avoiding links—it's about building links in a way that mimics natural, earned links. Google wants to see:
- Diverse anchor text (not all keywords)
- Diverse link sources (not all the same tactic)
- Diverse link targets (homepage, service pages, blog)
- Gradual growth (not sudden spikes)
- Relevance to industry (not random links)

If you follow these rules, you'll stay safe and build a resilient link profile that ranks well for years.
