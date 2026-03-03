# Anchor Text Safety & Distribution

Safe anchor text practices prevent manual actions and keep the link profile natural. This reference covers anchor text types, distribution targets, and how to identify risky patterns.

## Anchor Text Categories

There are 8 anchor text types. A healthy backlink profile uses all of them in appropriate ratios.

| Category | Example | % of Profile | Notes |
|----------|---------|--------------|-------|
| Branded | "HVAC repair in Denver" + brand name | 30-50% | Safety net. Always safe. Use naturally. |
| Generic | "click here", "learn more", "read more" | 10-20% | Very safe. Filler text. |
| Naked URL | "example.com" or "www.example.com" | 5-15% | Safe. Natural in citations and mentions. |
| Partial Match | "Denver HVAC repair" (includes keyword but not exact) | 15-25% | Safe. Most common in natural links. |
| Entity | Company name, person name, location name | 5-15% | Safe. Business mentions. |
| Exact Match | "HVAC repair Denver" (exact target keyword) | 0-5% | RISKY if >5%. Red flag. Use sparingly. |
| Image | Alt text from images | 5-10% | Safe. Natural on blogs/news. |
| Topical | Related keywords ("furnace installation", "heating system") | 5-10% | Safe. Contextually relevant. |

**Golden Rule:** No single anchor text type should exceed its safe upper limit. Exact match is the most watched metric by Google. Exceeding 5% signals artificial linking.

---

## Anchor Text Distribution by Link Type

Safe anchor text ratios vary by link type. Directory links allow more branded anchors. Contextual editorial links allow more partial match.

| Link Type | Branded | Generic | Naked URL | Partial Match | Entity | Exact Match | Image | Topical |
|-----------|---------|---------|-----------|---------------|--------|------------|-------|---------|
| Directory citation | 50-70% | 5-10% | 10-20% | 5-10% | 5-15% | 0-2% | 0% | 0-5% |
| Chamber/Association | 40-60% | 10-15% | 5-10% | 10-20% | 10-20% | 0-3% | 0-5% | 0-5% |
| Partner link exchange | 30-40% | 5-10% | 5-10% | 25-35% | 5-10% | 0-5% | 5-10% | 5-15% |
| Sponsorship link | 50-70% | 10-15% | 5-10% | 10-15% | 5-10% | 0-2% | 5-10% | 0-5% |
| News/Editorial | 20-30% | 10-15% | 0-5% | 30-40% | 10-20% | 0-5% | 10-15% | 10-20% |
| Resource page | 25-35% | 10-15% | 5-10% | 25-35% | 5-15% | 0-5% | 5-10% | 10-15% |
| Broken link replacement | 20-30% | 5-10% | 0-5% | 35-45% | 10-15% | 0-5% | 5-10% | 10-20% |

**Rule:** Directory and sponsorship links can be heavily branded (safe). Editorial and broken link links should be diverse, with heavy partial match and topical (natural).

---

## Safety Gate 2: Anchor Text Distribution Check

**Frequency:** After every 10 new backlinks. Then quarterly for full audits.

**Step 1: Export Backlinks**
- Use Ahrefs site-explorer-all-backlinks with target as client domain
- Export: anchor_text, position (homepage, category page, service page)
- Filter: dofollow links only

**Step 2: Calculate Distribution**

```
Exact Match Count = COUNT WHERE anchor text = target keyword
Total Backlinks = COUNT ALL dofollow backlinks
Exact Match % = (Exact Match Count / Total Backlinks) × 100
```

**Step 3: Risk Assessment**

| Exact Match % | Risk Level | Action |
|---------------|-----------|--------|
| 0-3% | Safe | Continue. Monitor. |
| 3-5% | Monitor | Watch closely. Start diversifying. |
| 5-8% | Warning | Begin immediate diversification. Audit for pattern. |
| 8-10% | High Risk | Stop exact match links. Diversify aggressively. |
| 10%+ | Critical | Manual action risk. Diversify immediately. Consider disavow. |

**Step 4: Anchor Text Diversification Strategy**

If exact match is creeping above 5%:

1. **Stop all exact match links immediately.** No new exact match anchors for 30 days.
2. **Target partial match & topical** in all new outreach. "Denver HVAC repair" instead of "HVAC repair Denver".
3. **Convert recurring links** (partner exchanges, sponsor links) to branded or generic anchors.
4. **Request anchor text changes** from past 3-5 exact match links (if relationship exists).

**Step 5: Monitor Going Forward**

- Calculate exact match % monthly
- Alert if exact match exceeds 5%
- Alert if any single anchor text appears 5+ times (repetition is risky)

---

## Anchor Text Strategy by Tactic

### Tactic 1: Directory Citations
- Anchor: Business name only, or business name + city
- Example: "Mike's Auto Repair" or "Mike's Auto Repair, Denver"
- Safety: Very safe. Directories expect branded anchors.

### Tactic 2: Chamber of Commerce
- Anchor: Business name + city, or generic
- Example: "Mike's Auto Repair Denver" or "Member Profile"
- Safety: Safe. Mix branded with generic.

### Tactic 3: Industry Association
- Anchor: Business name, or industry title + location
- Example: "Mike's Auto Repair" or "ASE Certified Repair Shop"
- Safety: Safe. Entity anchors (certifications) are natural here.

### Tactic 4: Partner Link Exchange
- Anchor: Partial match, topical, or generic
- Example: "Denver auto repair shop" or "trusted local mechanic"
- Safety: AVOID exact match. These links look intentional. Partial match and topical are safer.

### Tactic 5: Sponsorship Links
- Anchor: Business name or generic call-to-action
- Example: "Mike's Auto Repair" or "Sponsor Profile"
- Safety: Safe. Branded is appropriate for sponsor links.

### Tactic 6: News/PR
- Anchor: Partial match, topical, or generic
- Example: "Denver auto repair expert" or "learn more"
- Safety: Safe. News links naturally have diverse anchors.

### Tactic 7: Resource Pages
- Anchor: Partial match, topical, business name, or generic
- Example: "best auto repair in Denver" or "Mike's Auto Repair"
- Safety: Safe. Resource pages show natural, diverse anchors.

### Tactic 8: Broken Link Replacement
- Anchor: Partial match or topical to match original broken link context
- Example: If broken link was "Denver auto repair", use "Denver auto repair service"
- Safety: Safe if anchor matches context. Better to vary slightly than exact duplicate.

### Tactic 9: Events/Workshops
- Anchor: Business name, generic, or event title
- Example: "Mike's Auto Repair" or "Learn More"
- Safety: Safe. Event links have natural, branded anchors.

### Tactic 10: Case Studies/Data
- Anchor: Natural editorial anchor based on context
- Example: "auto repair cost study" or "Mike's research on Denver repairs"
- Safety: Safe. Earned links have natural anchors.

---

## Red Flags: Anchor Text Patterns That Trigger Manual Actions

| Red Flag | Example | Risk |
|----------|---------|------|
| Exact match > 5% | All links use "HVAC repair Denver" | CRITICAL |
| Single anchor repeats 10+ times | Same phrase in 10+ backlinks | CRITICAL |
| All anchors from same tactic | All links are partner exchanges with same anchor | CRITICAL |
| Money keywords only | Only "HVAC near me", "cheap HVAC", "best HVAC" | HIGH |
| Sudden anchor spike | Sudden shift from branded (50%) to exact match (30%) | HIGH |
| Branded anchor never used | 0% branded anchors in profile | MEDIUM |
| Unnatural diversification | Every link has different anchor (no pattern) | MEDIUM |

---

## Anchor Text Recommendations by Page Target

Link anchors should match the page being targeted.

| Target Page | Safe Anchor Examples | % of Links |
|-------------|---------------------|-----------|
| Homepage | Business name, branded, generic, naked URL | 60-70% |
| Main service page | Partial match ("Denver HVAC repair"), topical ("heating installation"), entity | 50-60% |
| Specific service page | Partial match or topical related to that service | 30-40% |
| Blog/resource page | Generic, topical, partial match | 40-50% |
| Contact/about page | Business name, branded, generic | 70-80% |
| Testimonials/reviews page | Business name, generic | 80-90% |

**Rule:** Homepage and about pages should get more branded anchors. Service pages should get more partial match and topical. Blog/resource pages are flexible.

---

## Monitoring Anchor Text

### Monthly Tasks
- Count exact match anchors
- Identify most common anchor text (should be business name, not keyword)
- Check for sudden changes in anchor distribution
- Alert if exact match > 5% OR single anchor repeats 5+ times

### Quarterly Deep Audit
- Full anchor text distribution analysis (use Ahrefs export)
- Compare to safety thresholds
- Identify which tactics contributed to any risky anchors
- Plan diversification if needed

### Tools
- Ahrefs site-explorer-all-backlinks (export, filter by anchor text)
- Spreadsheet (track distribution over time)
- Manual review (spot-check suspicious anchors)

---

## When to Diversify Anchors

**Immediate diversification needed if:**
- Exact match > 5%
- Single anchor text appears 5+ times
- All anchors from one tactic type
- Manual action received

**How to diversify:**

1. **Stop the risky pattern immediately.** No more exact match links for 30+ days.
2. **Target alternate anchors in new outreach.** Use partial match, topical, branded, generic instead.
3. **Request changes on high-impact links.** Email top 5 exact match links asking for anchor text change.
4. **Gradually redistribute.** Over 60-90 days, build new diverse anchors to dilute risky ones.
5. **Monitor closely.** Track weekly until issue is resolved.

Anchor text diversity is not just safe—it's a sign of natural, earned links. Keep it balanced and you'll stay out of trouble.
