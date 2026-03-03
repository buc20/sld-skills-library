# Google Business Profile Optimization

Gate 2 of the Research-to-Publish pipeline. This skill covers all GBP optimization activities including profile setup, ranking factor prioritization, photo strategy, posts, Q&A management, and monitoring. For GBP creation (brand new profiles), see the setup-gbp skill.

## Gate 2: GBP-Schema Sync Protocol

**MANDATORY before publishing a service page or homepage with schema markup.**

When you publish schema markup (LocalBusiness, AggregateRating, Service schema), the values MUST match the live Google Business Profile exactly:

| Schema Field | Must Match GBP Field | Sync Protocol |
|--------------|----------------------|---------------|
| name | Business name | Exact match |
| address | Full address (street, city, state, zip) | Exact match |
| telephone | Phone number | Exact match (formatted identically) |
| aggregateRating value | Average rating (Google calculates; pull from GBP) | Exact match |
| aggregateRating reviewCount | Total review count | Exact match |
| description | About section (first 2-3 sentences) | Use GBP text directly |
| url | Website in GBP | Exact match |
| openingHoursSpecification | Business hours on GBP | Exact match (same days/times) |
| image | Photo in GBP (use the main profile photo) | Same image |

**How to execute:**
1. Pull the live GBP data (name, address, phone, hours, rating, review count)
2. Insert exact values into schema markup
3. Validate in Google Rich Results Test (no warnings about mismatches)
4. Store the schema markup date alongside the GBP data as the "sync date"
5. Set a quarterly reminder to re-sync (GBP data changes, schema may go stale)

**Consequence of mismatch:** Google may suppress rich results, leading to lower CTR in local search. AI models may flag inconsistencies, reducing citation likelihood.

## GBP Ranking Factors (Ranked by Impact)

These 8 factors determine where a GBP profile ranks in the local Map Pack (top 3 results for "service near me" queries).

### Factor 1: Primary Category (Highest Impact)

The single most important GBP ranking factor. Choosing the wrong primary category is a common mistake that tanks rankings.

**Rule:** Choose the primary category that EXACTLY matches the customer's search intent for your #1 keyword.

For a dog walking service with keyword "dog walking Raleigh":
- Correct: "Dog Walking Service"
- Incorrect: "Pet Sitting Service" (different service, different customer intent)
- Incorrect: "Pet Store" (wrong business type entirely)

For an auto repair shop with keyword "brake repair near me":
- Correct: "Auto Repair"
- Incorrect: "Tire Shop" (too specific to one service)
- Incorrect: "Car Dealership" (fundamentally different business)

**How to verify:**
1. Go to your GBP profile
2. Click "Edit profile" → "Business information" → "Business category"
3. Search for the category that matches your primary keyword
4. If no exact match exists, choose the closest parent category
5. Check if competitors rank in Map Pack and what their primary categories are

**If the wrong primary category is set:**
1. Change it immediately (this is not a risky change like URL changes)
2. Google will re-index the profile within 1-2 weeks
3. You should see ranking movement within 30 days

### Factor 2: Reviews (Quantity + Recency + Keywords)

Not just the star rating, but quantity of reviews, recency (recent reviews weighted more), and review text keywords.

**Quantity benchmark:**
- Competitive markets: 20+ reviews required to compete
- Average markets: 10+ reviews to rank
- New profiles: Even 5-10 recent reviews can outrank older profiles with stale reviews

**Recency matters:**
A profile with 3 reviews from this month outranks a profile with 30 old reviews from 2024.

**Review keyword impact:**
When customers review with your target keyword in the text, it signals relevance to Google. Example reviews:
- "Great dog walking service" (includes keyword)
- "They really helped my dog's behavior" (vague, no keyword)

The first review signals stronger relevance for "dog walking" searches.

**How to improve:**
- Actively request reviews from recent customers
- Encourage reviewers to include the service name in their review ("I loved the dog walking service")
- Do NOT ask customers to use specific keywords (feels inauthentic; Google may flag)
- Respond to all reviews (positive and negative) within 3 days
- Mention the service in your response to reinforce the keyword

### Factor 3: Proximity (Distance from Search)

When a customer searches "dog walking near me," Google primarily shows the 3 closest results.

For customers searching from downtown, a dog walker 2 miles away ranks above a dog walker 5 miles away (if other factors are equal).

**You cannot control proximity**, but you can expand your service area:
- Add service areas to your GBP profile (see GBP Profile Optimization section)
- Document all neighborhoods and cities you serve
- Create location pages for each service area (these help with ranking for "dog walking in [neighborhood]" searches)

### Factor 4: Website SEO

Google Maps pulls ranking signals from your website. A site ranking well in organic Google Search also ranks well in Map Pack.

**Direct ranking factors:**
- Domain Authority / Domain Rating (authority of your site)
- Relevant service pages (does your website have a dog walking page?)
- Backlinks (authority sites linking to you)
- Page speed (fast sites rank better)

**This is why on-page SEO and backlink building matter for Maps.** A GBP profile alone cannot outrank all competitors—the website must also be strong.

**How to improve:**
- Create service pages matching your GBP services
- Optimize each service page (see on-page-audit.md)
- Build backlinks to your website (see link-building-outreach skill)
- Improve page speed (see on-page-audit.md Point 11)

### Factor 5: Profile Completeness

Google prioritizes profiles with all fields filled out. A 100% complete profile outranks 80% complete profiles, all else equal.

**Completeness score factors:**
- Business name (required)
- Address (required)
- Phone (required)
- Website (highly weighted)
- Hours (very important)
- Photos (very important; 25+ photos significantly improves ranking)
- Description / About section (weighted)
- Services list (weighted)
- Attributes (minor impact)

**How to achieve 100% completion:**
1. Go to your GBP profile
2. Click "Manage profile"
3. Check each section for "Recommended info" — fill these out
4. Add 25+ quality photos (see Photo Strategy section)
5. Write a detailed About description (150-250 words)
6. List all services offered
7. Add business hours, accept online appointments if applicable

### Factor 6: Activity (Posts + Q&A Updates)

Google ranks more "active" profiles higher. Activity signals indicate a business is current and engaged.

**Activity factors:**
- GBP Posts (weekly posts rank higher than monthly)
- Q&A responses (answering customer questions quickly)
- Photo uploads (recent photos signal active profile)
- Review responses (answering reviews shows engagement)

**How to improve:**
- Post at least 1-2 GBP Posts weekly (see GBP Posts Strategy section)
- Answer Q&A within 24 hours (see Q&A Optimization section)
- Upload new photos monthly
- Respond to reviews same-day if possible

### Factor 7: Citations & NAP Consistency

"Citation" = a mention of your business name, address, and phone (NAP) on external websites (directories, review sites, social media).

Consistent NAP across all citations signals legitimacy to Google.

**Where citations matter most:**
1. Google Business Profile (primary)
2. Apple Maps, Bing Maps (major search indexes)
3. Industry-specific directories (e.g., NHTSA for auto repair, AKC for dog training)
4. General directories (Yelp, Yellow Pages, Better Business Bureau)
5. Social media (Facebook, Instagram business pages)
6. Your website (NAP should appear on every page, usually in footer)

**Common issues that hurt rankings:**
- Inconsistent phone number (555-1234 vs (555) 123-4567)
- Business name variations ("Mike's Auto Repair" vs "Mikes Auto Shop")
- Address variations ("123 Main St" vs "123 Main Street" vs "123 Main Street, Suite 100")

**How to fix:**
- Run a NAP consistency audit (see on-page-audit.md for link-optimization references)
- Update all citations to match your GBP profile exactly
- For directories you cannot edit, request correction
- Update your website footer NAP to match

### Factor 8: Behavioral Signals (Call, Direction, Website Clicks)

The lowest-impact factor, but still tracked: how often people click your phone number, request directions, or visit your website from the GBP profile.

This is tracked in GBP Insights. High click-through rates (CTR) signal that your profile is attracting genuine interest.

**How to improve:**
- Optimize your GBP profile description to make it compelling (customers want to click)
- Respond to reviews (builds trust, increases CTR)
- Add new photos monthly (attracts visual interest)
- Run targeted ads that drive traffic to your GBP profile
- Make your phone number prominent and clickable

## GBP Core Profile Optimization

### Business Name

**Rule: Do not include service keywords in the business name field.**

Incorrect: "Mike's Dog Walking and Training Service Raleigh"
Correct: "Mike's Dog Walking"

Why? Google will penalize the profile if the name doesn't match the actual legal business name registered with the state. If your legal name is "Mike's Dog Walking," you can use it. If your legal name is "Michael Smith DBA Mike's Dog Walking," the GBP name should be the exact legal name.

**Update frequency:** Change business name only if it legally changes. GBP name changes can cause ranking drops if not done carefully.

### Business Categories

**Primary category:** Choose ONE category that matches your primary service and highest-volume keyword.

**Secondary categories (up to 9 total):** Add 2-3 additional categories if they represent services you actually offer.

Example for a multi-service auto repair shop:
- Primary: "Auto Repair"
- Secondary: "Brake Service" (if brakes are 30%+ of business)
- Secondary: "Transmission Repair" (if transmissions are 30%+ of business)
- Do NOT add: "Tire Shop" (unless you sell tires)
- Do NOT add: "Car Dealership" (different business model)

### Address & Service Areas

**Physical address:** Your actual business location (required if you have a storefront or physical office).

**Service area:** If you're a mobile service (dog walker, plumber, HVAC), add the areas you serve.

**How to add service areas:**
1. Go to GBP profile → Edit profile → "Service Area"
2. Add all cities and neighborhoods you serve
3. Be specific: "Raleigh, Durham, Chapel Hill" (not "North Carolina")
4. Add up to 20 service areas

**Impact on ranking:**
- Service areas expand where you appear in Map Pack results
- A dog walker serving "Downtown Raleigh, North Raleigh, East Raleigh" will rank for location-specific searches like "dog walking downtown raleigh"
- This is why location pages on your website matter (see on-page-audit.md)

### Phone Number

**Rule: Use the phone number customers should call.** Usually your main business line, not a personal cell.

**Format consistency:** Use the same format everywhere (with or without parentheses, with or without dashes).

**Update frequency:** Change only if your phone number actually changes. Do NOT add multiple phone numbers unless you have separate business lines (rare).

### Website

Link to your homepage. Ideally, the website should have a service page matching your GBP primary category.

If your GBP is "Dog Walking Service" and your website has no dog walking page, this is a gap. Create a /dog-walking page and update the GBP profile.

### Business Hours

**Rule: Accuracy is critical.** Mismatched hours hurt both rankings and user experience.

**How to add hours:**
1. Go to GBP profile → "Business Information" → "Hours"
2. Add each day of the week
3. If you're closed on a day, mark it as "Closed"
4. If hours vary by season (e.g., extended summer hours), update quarterly

**Special hours:** You can add holiday hours, but they should override normal hours clearly (customers shouldn't be confused).

### Business Description / About Section

**Length:** 750-1,500 characters (roughly 150-250 words).

**Content structure:**
1. First sentence: What you do and where
2. Key services: List 2-3 main services
3. Unique value: What sets you apart
4. Call to action: "Call us for a free consultation"

**Example for dog walking:**
"Mike's Dog Walking provides daily dog walking and pet care services in Raleigh, Durham, and Chapel Hill. We specialize in walking dogs of all ages and energy levels, from senior dogs needing gentle exercise to high-energy breeds. With 15 years of experience and certifications in pet first aid and behavior, we ensure every walk is safe and enjoyable. We also offer daily drop-in visits, pet sitting, and dog training consultations. Call us today for a free consultation!"

**Keyword inclusion:** You can naturally include keywords, but do NOT stuff the description with keywords. It should read naturally.

### Services List

List all services you offer. Google will match these to customer searches.

**Example for auto repair:**
- Brake Repair
- Transmission Service
- Oil Changes
- Engine Diagnostics
- Wheel Alignment
- General Maintenance

**Impact:** Customers searching "transmission repair near me" will see your profile if you've listed transmission service.

## GBP Photo Strategy

**Minimum standard:** 25+ high-quality photos.

Profiles with 25+ photos rank higher than profiles with 5-10 photos.

### Photo Categories (Organize Your Upload)

**Category 1: Storefront / Exterior (3-5 photos)**
- Wide-angle of the front of your building
- Entrance with clear signage
- Street-facing view showing parking
- Evening shot showing lighting

**Category 2: Interior / Office (3-5 photos)**
- Reception area
- Waiting room
- Service area (if visible)
- Staff workspace

**Category 3: Team (3-5 photos)**
- Individual staff member photos (professional headshots)
- Team photo
- Staff at work (show personalities)

**Category 4: Services in Action (5-10 photos)**
- For dog walking: photos of dogs being walked, happy dogs, different breeds
- For auto repair: mechanics working, brake service, transmission work, diagnostic equipment
- For HVAC: technician installing units, checking systems, in customer homes
- Action shots make the business feel real and trustworthy

**Category 5: Before/After (3-5 photos)**
- If applicable: car before and after repair, dog before and after grooming, home before and after service
- Powerful trust signals

**Category 6: Certifications / Awards (1-3 photos)**
- Industry certifications
- Awards and recognitions
- Licenses displayed on wall

**Category 7: Customer Reviews / Testimonials (Optional, 0-2 photos)**
- Some profiles add photos of positive reviews
- Lower priority than other categories

### Photo Quality Standards

**Format:** JPEG or PNG, minimum 720px width (larger is better, up to 4096px)

**File size:** 1-5 MB per photo (compress if larger)

**Content:** Professional, clear, well-lit (avoid blurry or dark photos)

**Branding:** Consistent colors, filters, or style across photos

**Do NOT upload:**
- Stock photos (customers can tell)
- Photos with people's faces that aren't your staff (privacy issue)
- Logo-only images
- Photos with competing businesses visible
- Offensive or unprofessional content

### Upload Cadence

- **Initial setup:** Upload all 25+ photos at once
- **Ongoing:** Add 2-4 new photos monthly to keep the profile "active"
- **Seasonal:** Update photos seasonally if appearance changes

## GBP Posts Strategy

Posts show up below your profile information in the Map Pack and on your GBP profile. Posts drive traffic to your website and signal profile activity.

**Post frequency:** 1-2 posts per week (more frequent = higher activity signal).

**Post lifespan:** Posts stay live for 7 days, then archive. This is why frequency matters—older posts disappear.

### Post Types & Cadence

**Type 1: Update Posts (Weekly, Mon-Wed)**

Announcements about your business. Examples:
- "New service launched: Premium dog walking with training"
- "We're hiring! Join our team of experienced dog walkers"
- "Celebrating 10 years in Raleigh"

**Type 2: Offer Posts (Bi-weekly, Thu)**

Limited-time promotions. Examples:
- "First-time customers: 20% off first walk"
- "New year special: 5-pack dog walking sessions at $99 (save $15)"
- "Spring maintenance special: Oil change + tire rotation for $49"

**Type 3: Event Posts (As applicable)**

Upcoming events. Examples:
- "Join us for Dog Walking 101 webinar: Saturday, March 15 at 2pm"
- "Pet health fair this weekend at the downtown park"

**Post content structure:**
1. Headline (short, attention-grabbing)
2. Description (1-2 sentences)
3. Call to action (Call / Book / Learn More button)
4. Image (photo of the service, product, or team)

**Post image specs:** 1200x628px minimum, high quality

## Q&A Optimization

Customers can ask questions on your GBP profile. Your answers appear publicly and influence rankings.

**Response SLA:** Answer within 24 hours (ideally same day).

**Answer quality:**
- Direct and specific (not generic)
- Include relevant keywords naturally
- Show expertise
- Encourage follow-up by leaving a call to action

**Example Q&A:**

**Q:** "Do you offer dog walking for anxious dogs?"
**Bad Answer:** "Yes, we do many services."
**Good Answer:** "Absolutely. We specialize in dog walking for anxious and reactive dogs. Our certified dog trainer, Mike, has 10+ years experience working with fear-based behaviors. We start with a free consultation to understand your dog's specific needs and build a customized walking plan. Call us at 555-1234 to schedule."

## GBP Monthly Audit Checklist

Run this audit monthly (use a calendar reminder).

### Profile Completeness
- [ ] Business name matches legal name
- [ ] Primary category matches primary keyword
- [ ] Address is current and accurate
- [ ] Phone number is working and correct
- [ ] Website URL is current
- [ ] Hours are accurate for the season
- [ ] About description is compelling and current
- [ ] Services list is complete
- [ ] Photo count is 25+
- [ ] Profile photo (first image) is high quality

### Activity
- [ ] Posted 1-2 posts this week
- [ ] Responded to Q&A (0 unanswered questions older than 24 hours)
- [ ] Responded to all reviews from past 7 days
- [ ] Uploaded new photos (at least 1 this month)

### Data Accuracy
- [ ] NAP (name, address, phone) matches website
- [ ] NAP matches top 3 citations (Yelp, Apple Maps, Yellow Pages)
- [ ] Hours match website
- [ ] Services list matches website service pages
- [ ] Review count matches actual Google count (not stale)
- [ ] Rating is current (schema sync check)

### Performance
- [ ] Check GBP Insights: views, actions (calls, directions, website clicks)
- [ ] Compare to previous month (trending up or down?)
- [ ] Check Map Pack rankings for primary keyword ("service near me" variation)
- [ ] Identify top-performing post from past month (replicate themes)

## GBP Monitoring Cadence

### Weekly (Every Monday)
- Check for unanswered Q&A questions
- Review this week's review activity
- Plan next week's posts

### Monthly (First Monday of Month)
- Run the full GBP Monthly Audit Checklist above
- Compare GBP Insights to previous month (views, actions, click-through rate)
- Check if schema markup still synced (GBP-Schema Sync Protocol)
- Add new photos (at least 2)

### Quarterly (Every 3 Months: Jan 1, Apr 1, Jul 1, Oct 1)
- Full NAP consistency audit across all citations
- Update business hours if seasonal hours changed
- Re-sync schema markup if any GBP data changed
- Analyze top reviews for keyword themes to inform on-page content
- Check if primary category still matches search intent

### Annually (January 1st)
- Full GBP profile refresh (photos, description, services list)
- Competitor benchmark (are competitors' GBP profiles stronger?)
- Website SEO audit to ensure website supports GBP ranking
- Review Map Pack rankings for all service keywords

## Integration with Other Workflows

**Gate 2 connects to:**
- **on-page-audit.md** (Schema markup sync, website SEO supports Map Pack)
- **link-building-outreach.md** (Website authority drives Map Pack rankings)
- **schema-templates.md** (LocalBusiness schema must match GBP exactly)
- **geo-ai-optimization.md** (GBP data influences AI overview citations)

**Inputs to GBP optimization:**
- Current GBP data (from the live profile)
- Top competitors' GBP profiles (benchmarking)
- Website keyword strategy (service pages should match GBP services)

**Outputs from GBP optimization:**
- Optimized GBP profile (ready for schema sync)
- Photo library (for website use + GBP)
- Monitoring cadence (ongoing management requirements)
- Content themes (review keywords inform blog topics)
