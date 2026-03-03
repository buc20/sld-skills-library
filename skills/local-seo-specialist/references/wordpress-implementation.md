# WordPress Implementation

WordPress-specific procedures for publishing SEO content, implementing schema, maintaining site health. This covers the publishing and maintenance side of the Research-to-Publish pipeline. For strategy, research, and content brief generation, see the other workflow documents.

## Workflow Context

This skill is **Workflow 5: WordPress Implementation** in the local-seo-specialist skill library.

**Previous workflows:**
- Workflow 1: Competitor Analysis (competitor-analysis.md)
- Workflow 2: Content Brief Generation (content-brief.md)
- Workflow 3: Content Creation (outsourced or in-house)
- Workflow 4: On-Page SEO Audit (on-page-audit.md)

**Related reference documents:**
- link-optimization.md (internal/external linking strategy)
- gbp-optimization.md (Google Business Profile data sync and schema linking)
- schema-templates.md (schema implementation templates and validation)
- geo-ai-optimization.md (content optimization for AI-powered search)

## Scope Boundary

**This skill handles:**
- WordPress admin access and management
- SEO plugin configuration (Yoast and RankMath)
- Content publishing workflows (blog posts, service pages, location pages)
- Schema implementation methods and troubleshooting
- Cache clearing and performance optimization
- WordPress maintenance and security
- Integrating with GBP data (sync protocol from gbp-optimization.md)
- Troubleshooting common WordPress SEO issues

**This skill does NOT handle:**
- Content creation or editing (that's Workflow 3)
- Detailed on-page optimization strategy (that's Workflow 4: on-page-audit.md)
- WordPress plugin development
- Full WordPress administration (only SEO-related admin tasks)
- Server/hosting configuration (only site-level optimization)

## WordPress Admin Access

### Prerequisites

Before publishing any content:

1. **Verify access level.** You need Editor or Administrator role in WordPress to:
   - Publish posts/pages
   - Edit published content
   - Access Yoast or RankMath premium features
   - Manage redirects
   - Clear cache

2. **Check for 2FA.** If WordPress has two-factor authentication enabled, you'll need:
   - Access to the email address registered with the account
   - Or backup authentication codes
   - Or a trusted device/session already logged in

3. **Verify WordPress version.** Block editor (Gutenberg) was introduced in WordPress 5.0 (2018). If the site is running a much older version, content editing experience will be different.

### Login Procedure

1. Navigate to `https://[domain]/wp-admin/` or `https://[domain]/wp-login.php`
2. Enter username/email and password
3. Complete 2FA if prompted
4. You're in the WordPress dashboard (if using an older version, you may see the classic "post list" instead of the block editor)

### Common Admin Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Cannot access wp-admin | IP blocked, or password wrong | Check login credentials; ask site owner about IP restrictions |
| 404 on wp-admin | WordPress not installed correctly or site moved | Check WordPress address in Settings > General |
| Slow dashboard | Too many plugins or auto-draft cleanup needed | Deactivate unused plugins; clear old auto-drafts |
| Lost password | User doesn't remember password | Use "Lost your password?" link on login page to reset |

## SEO Plugin Setup

### Yoast SEO Configuration

Yoast SEO is one of the two primary WordPress SEO plugins. It's simpler than RankMath but less feature-rich for advanced use cases.

#### Installation and Activation

1. In WordPress dashboard, go to **Plugins > Add New**
2. Search for "Yoast SEO"
3. Click **Install Now**, then **Activate**
4. Complete the onboarding wizard (or skip and configure manually)

#### Core Configuration

**Dashboard > Yoast SEO > Site Features:**

- **General > Site representation:** Choose "Company" or "Person" and fill in name
- **General > Site language:** Set to English (or appropriate language)
- **Readability > Cornerstone content:** Enable (marks important content for priority focus)
- **Advanced > XML sitemaps:** Enable (automatic sitemap generation)
- **Advanced > Ask feedback:** Disable (reduces clutter)

**Dashboard > Yoast SEO > Integrations:**

- **Google Search Console:** Connect to view GSC data in WordPress
- **Google Analytics:** Connect to view GA4 data in WordPress

**Dashboard > Yoast SEO > Tools > Site audit:**

- Run quarterly to identify on-page issues
- Review critical and warnings sections

#### Publishing Workflow with Yoast

When editing a post or page:

1. **Write content** using the block editor
2. **Scroll to Yoast SEO metabox** (bottom of editor)
3. **Set focus keyword:** Enter the primary target keyword
4. **Review readability:** Yoast checks sentence length, passive voice, transition words
5. **Review SEO evaluation:** Yoast scores keyword usage, internal links, external links, content length, etc.
6. **Configure snippet preview:** Edit the title and meta description as they appear in search results
7. **Add internal links:** Use Yoast's "Internal links" suggestion feature
8. **Publish or schedule**

Aim for green indicators (no issues). Orange or red indicates something to fix before publishing.

#### Yoast Limitations

- Internal link suggestions are automated; not always perfect
- Does not track content gaps or competitor analysis
- Does not handle advanced schema beyond basic article/product types
- Limited schema customization without coding

### RankMath Configuration

RankMath is more advanced than Yoast and offers better schema support, content gap analysis, and AI-powered suggestions.

#### Installation and Activation

1. In WordPress dashboard, go to **Plugins > Add New**
2. Search for "Rank Math"
3. Click **Install Now**, then **Activate**
4. Complete setup wizard (choose "Advanced Setup" for more control)

#### Core Configuration

**Dashboard > Rank Math > Settings > General:**

- **Site representation:** Select Company and fill in details
- **Site identity:** Company name, logo, contact info
- **Site language:** English (or appropriate)

**Dashboard > Rank Math > Settings > Search Console:**

- Connect Google Search Console account
- Select property
- Sync GSC data

**Dashboard > Rank Math > Settings > Google Analytics:**

- Connect GA4 account
- Select property

**Dashboard > Rank Math > Settings > Integrations:**

- **SEMrush:** (if available in your RankMath plan) Connect for keyword research in editor
- **WooCommerce:** Enable if using WooCommerce for e-commerce

**Dashboard > Rank Math > Settings > Schema:**

- **JSON-LD method:** Leave as "Structured Data Markup" (RankMath's default)
- **Homepage schema:** Recommend "Organization" with LocalBusiness markup
- **Local SEO:** Enable if serving specific geographic areas

#### Publishing Workflow with RankMath

When editing a post or page:

1. **Write content** using block editor
2. **Scroll to Rank Math metabox** (right sidebar or at bottom)
3. **Set focus keyword:** Enter primary target keyword (or let RankMath suggest)
4. **Review Content Score:** RankMath shows green (optimized), orange (needs work), red (issues)
5. **Check Content AI:** RankMath's AI suggests improvements (requires RankMath Pro)
6. **Configure SEO title and meta description:** Rank Math shows character counts and preview
7. **Review schema:** RankMath auto-detects page type (article, product, etc.) and shows schema preview
8. **Check internal link suggestions:** More sophisticated than Yoast's suggestions
9. **Publish or schedule**

#### RankMath Advantages

- Better schema customization and support
- Content gap analysis (compare against competitor content)
- AI writing assistant (requires Pro)
- More granular control over on-page elements

#### RankMath Limitations

- More complex setup (more options to configure)
- Pro version required for advanced features
- Can be slower on sites with large content libraries

### Choosing Between Yoast and RankMath

| Factor | Yoast | RankMath |
|--------|-------|----------|
| Ease of setup | Simple | More complex |
| Readability analysis | Good | Good |
| Schema support | Basic | Advanced |
| Content gap analysis | No | Yes (Pro) |
| AI features | No | Yes (Pro) |
| Price | Free tier good | Free tier basic, Pro $70-200/yr |
| Best for | Small sites, simple optimization | Advanced SEO, detailed schema control |

**Recommendation:** If the client is running a small local service site and needs simple SEO checks, Yoast is sufficient. If they need advanced schema, content gap analysis, or expect growth, RankMath is worth the investment.

## Content Publishing Workflow

### Blog Post Publishing

#### Step 1: Prepare Content

1. Open the blog post draft in WordPress editor
2. Review against the on-page-audit.md checklist (12 points)
3. Ensure all formatting, links, images are in place
4. Confirm baseline has been recorded if updating an existing post (see on-page-audit.md Gate 1)

#### Step 2: Configure SEO Elements (Yoast Example)

1. Scroll to **Yoast SEO metabox**
2. Enter **Focus Keyword:** The primary target keyword for this post
3. Review **Readability score:** Aim for green
4. Review **SEO evaluation:** Check for:
   - Keyword in title
   - Keyword in first paragraph
   - Internal link count (minimum 2-3)
   - External links (1-2 recommended)
   - Content length (compare to competitors)
   - Transition words
5. **Configure snippet preview:**
   - Title should be 50-60 characters
   - Meta description should be 150-160 characters
   - Include primary keyword in both
6. Click **Publish** to go live (or **Schedule** for future publish)

#### Step 3: Post-Publish Tasks

1. **Clear cache.** (See Cache Clearing section below)
2. **Submit to Google Search Console.**
   - Go to Google Search Console
   - Select property
   - Click **URL Inspection**
   - Paste the post URL
   - Click **Request Indexing**
3. **Update internal linking plan.** If this blog post should link TO service pages:
   - Edit blog post
   - Add 2-3 internal links to relevant service pages
   - Update link-optimization.md with completion status
4. **Monitor for 48-72 hours.** Check GSC for any indexing errors or crawl issues.

#### Blog Post Publishing Checklist

- [ ] Content reviewed against on-page-audit.md 12-point checklist
- [ ] Focus keyword set in SEO plugin
- [ ] Title tag: 50-60 characters with keyword
- [ ] Meta description: 150-160 characters with keyword and CTA
- [ ] H1 matches intent and contains keyword
- [ ] Heading hierarchy correct (H1 > H2 > H3, no skipped levels)
- [ ] 2-3 internal links to service pages with descriptive anchor text
- [ ] 1-2 external links to authoritative sources
- [ ] All images have alt text
- [ ] All links tested and working
- [ ] Mobile preview checked
- [ ] Featured image set
- [ ] Published (or scheduled)
- [ ] Cache cleared
- [ ] URL submitted to GSC
- [ ] Baseline recorded if updating existing post

### Service Page Publishing

Service pages are the "money pages" for local service websites. Follow the same general procedure as blog posts, but with additional attention to conversion elements.

#### Service Page Specific Checklist

- [ ] Business name, city, and service in H1
- [ ] FAQ section with 5-8 relevant questions
- [ ] FAQ schema markup present (see schema-templates.md)
- [ ] Internal links to blog posts supporting this service (minimum 3)
- [ ] Call-to-action button/link to contact or booking page
- [ ] Service area coverage (city neighborhoods or nearby cities)
- [ ] Before/after images (if applicable)
- [ ] Customer testimonial or review quote (if available)
- [ ] E-E-A-T elements (author bio, credentials, years in business)
- [ ] External links to authoritative sources (safety data, manufacturer info, etc.)
- [ ] LocalBusiness schema with Service schema (see schema-templates.md)
- [ ] Pricing information (if available)

### Location Page Publishing

For businesses serving multiple cities/areas, location pages are critical for local SEO.

#### Location Page Template

Each location page should follow this structure:

```
[City] [Service] | [Business Name]

[Service] in [City]

[Intro paragraph with business name, years, service area, testimonial]

## Why Choose [Business Name] for [Service] in [City]?

[Unique value prop for this location, local experience, team members, etc.]

## [Service] Services in [City]

[Details of what service includes, process, timeline]

## Service Areas Near [City]

[List 2-3 nearby cities with links to their location pages]

## FAQ

[5-8 location-specific questions, e.g., "What are the most common [service] issues in [City]?"]

## Contact [Business Name] in [City]

[Call-to-action with phone, form, or booking link]
```

#### Location Page SEO Checklist

- [ ] City/area in title tag and H1
- [ ] Unique content (not just copied from other location pages)
- [ ] Local references throughout (neighborhoods, landmarks, local weather patterns, local regulations)
- [ ] Links to nearby location pages (cross-linking between locations)
- [ ] Link to main service pages
- [ ] FAQ with location-specific questions
- [ ] Service area map (optional but recommended)
- [ ] LocalBusiness schema with accurate address/phone/hours for that location (see schema-templates.md)
- [ ] Internal links from blog posts mentioning this city
- [ ] Unique meta description with city name and keyword
- [ ] 150+ words of unique content (not thin or duplicate)

## Schema Implementation Methods

Schema markup tells search engines what type of content is on the page. Six methods, from simplest to most control:

### Method 1: Yoast/RankMath Auto-Generation (Easiest)

- **What it does:** SEO plugin auto-generates schema based on page type
- **Setup:** Install Yoast or RankMath, select page type in editor
- **Best for:** Simple pages, blogs, basic articles
- **Control level:** LOW (plugin decides schema structure)
- **Pro:** Minimal setup, automatic updates when you change content
- **Con:** Limited customization, may not capture all details you want to highlight

**How to use:**
1. In RankMath/Yoast metabox, ensure page type is correctly detected (Article, Product, etc.)
2. Publish the page
3. Schema is auto-generated based on plugin rules

### Method 2: Yoast/RankMath Manual Schema Settings (Easy)

- **What it does:** Configure schema fields directly in plugin interface
- **Setup:** In RankMath/Yoast settings, fill in schema fields (e.g., FAQPage questions, review rating, etc.)
- **Best for:** FAQPages, reviews, prices, ratings
- **Control level:** MEDIUM
- **Pro:** More control than auto-generation; still simple UI
- **Con:** Not all possible schema options available through UI

**How to use (RankMath example):**
1. Edit the page/post
2. In RankMath metabox, scroll to "Schema"
3. Expand the appropriate schema type (e.g., "FAQ")
4. Fill in required fields (questions, answers)
5. Publish

### Method 3: RankMath Schema Builder (Medium)

- **What it does:** Visual schema editor with drag-and-drop interface
- **Setup:** RankMath Pro feature; requires Premium ($70-200/year)
- **Best for:** Complex schema, multiple schema types on one page
- **Control level:** MEDIUM-HIGH
- **Pro:** Visual interface, advanced validation, template library
- **Con:** Requires paid plugin; steeper learning curve

**How to use:**
1. In RankMath metabox, click "Add Schema"
2. Select schema type (Organization, Product, Service, etc.)
3. Fill in available fields
4. Use "Add More" to stack multiple schema types
5. Publish

### Method 4: Code Snippets Plugin (Medium-Advanced)

- **What it does:** Paste JSON-LD directly into WordPress via "Custom HTML" blocks or plugin like "Insert Headers and Footers"
- **Setup:** Copy JSON-LD code from schema-templates.md and paste into Custom HTML block
- **Best for:** One-off complex schema, full control needed
- **Control level:** HIGH
- **Pro:** Complete control; can implement any schema structure
- **Con:** Requires understanding JSON-LD syntax; not automatically updated

**How to use:**
1. Get JSON-LD from schema-templates.md
2. In block editor, add "Custom HTML" block at bottom of page
3. Paste the JSON-LD code
4. Publish

### Method 5: Functions.php Hook (Advanced)

- **What it does:** Add schema programmatically via WordPress functions.php file
- **Setup:** Add code to theme's functions.php (or child theme)
- **Best for:** Site-wide schema (e.g., LocalBusiness on every page)
- **Control level:** HIGH
- **Pro:** Automatic on all pages; can be conditional based on page type
- **Con:** Requires PHP coding knowledge; risky if done wrong

**How to use:**
1. Connect to site via FTP or file manager
2. Navigate to `/wp-content/themes/[theme-name]/functions.php`
3. Add schema code at the end of the file
4. Save and test with Google Rich Results Test

Example (Organization schema in header of all pages):
```php
add_action( 'wp_head', function() {
    echo '<script type="application/ld+json">' . json_encode( array(
        '@context' => 'https://schema.org',
        '@type' => 'Organization',
        'name' => 'Mike\'s Auto Shop',
        'url' => 'https://mikeautoshop.com',
        'telephone' => '+1-919-555-0123',
        'address' => array(
            '@type' => 'PostalAddress',
            'streetAddress' => '123 Main St',
            'addressLocality' => 'Raleigh',
            'addressRegion' => 'NC',
            'postalCode' => '27601'
        )
    ) ) . '</script>';
} );
```

### Method 6: Headless Schema Management (Advanced)

- **What it does:** Store schema in a separate management system (Airtable, CMS, API) and pull into WordPress dynamically
- **Setup:** Custom development; requires API knowledge
- **Best for:** Large sites with dynamic content, multi-site setups
- **Control level:** HIGHEST
- **Pro:** Centralized management; highly scalable
- **Con:** Requires custom development; most complex to set up

**How to use:**
1. Store schema data in external database (Airtable, Firebase, custom API)
2. Use WordPress plugins or custom code to fetch and render schema on pages
3. Requires custom plugin development or significant customization

---

### Recommended Approach by Site Type

| Site Type | Recommended Method | Reasoning |
|-----------|-------------------|-----------|
| Small local service (1-5 pages) | Method 2: Yoast/RankMath UI | Simple, no coding needed |
| Local service with blog (10-30 pages) | Method 3: RankMath Schema Builder | More control while still visual |
| Large site with dynamic content | Method 4: Code snippets + Method 5: Functions.php | Balance of control and maintainability |
| Enterprise/Multi-site setup | Method 6: Headless | Centralized, scalable |

## Schema Validation and Testing

After implementing any schema markup, validate it:

### Using Google Rich Results Test

1. Go to https://search.google.com/test/rich-results
2. Enter the page URL or paste HTML/schema code
3. Click **Test URL** or **Test Code**
4. Review results:
   - Green checkmark = Valid schema
   - Orange warning = Non-critical issue
   - Red error = Schema syntax error (fix before publishing)

### Using Schema.org Validator

1. Go to https://validator.schema.org/
2. Paste schema JSON-LD code
3. Check for validation errors

### Using SEO Plugin Validators

- **RankMath:** Built-in validation in schema editor
- **Yoast:** Built-in validation in metabox
- Both show validation status immediately as you edit

### Common Schema Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Missing required property "name"` | Schema type requires a name field | Add `"name": "..."` to schema |
| `Invalid value for property "url"` | URL not in correct format | Ensure URL starts with `http://` or `https://` |
| `Unexpected token` | JSON syntax error | Check for missing commas, quotes, or brackets |
| `Invalid date format` | Date not in ISO 8601 format | Use `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SSZ` |
| `Circular reference` | Schema references itself | Remove circular reference or use `@id` correctly |

## Cache Clearing

Caching stores copies of pages to serve them faster. After publishing new content or making changes, clear cache so visitors see the new version immediately.

### Browser Cache

Users' browsers cache pages. You can't directly clear this, but:
1. Tell users to do a "hard refresh" (Ctrl+F5 on Windows, Cmd+Shift+R on Mac)
2. Or tell them to clear browser cache in settings

### WordPress Plugin Cache

Most WordPress caching plugins cache pages in the plugin storage. Common caching plugins:
- **WP Super Cache:** Settings > WP Super Cache > Delete Cache
- **W3 Total Cache:** Performance > Purge All Caches
- **LiteSpeed Cache:** LiteSpeed Cache > Purge All
- **Autoptimize:** Autoptimize > Clear Cache

### CDN Cache

If the site uses a CDN (Cloudflare, BunnyCDN, AWS CloudFront, etc.), clear the CDN separately:
- **Cloudflare:** Caching > Purge Cache > Purge Everything
- **BunnyCDN:** Account > Purge Cache (select URLs or purge all)
- **AWS CloudFront:** Create invalidation with path `/*`

### Server-Level Cache

Some servers use server-side caching (Redis, Memcached). Ask hosting provider for commands to clear.

### Clear Cache Checklist

After publishing new content:

1. [ ] Clear WordPress plugin cache (if installed)
2. [ ] Clear CDN cache (if using CDN)
3. [ ] Clear server cache (if available)
4. [ ] Wait 30-60 seconds for cache to rebuild
5. [ ] Test page in incognito window (bypasses browser cache)
6. [ ] Verify changes are visible

## WordPress Maintenance and Security

### Weekly Tasks

**Run automated backups:**
- Most hosting providers offer automatic daily backups
- Or use plugin like **UpdraftPlus** or **Backup Migration** to create weekly backups
- Store backups off-site (Google Drive, Dropbox, AWS S3)

**Check for plugin updates:**
- Go to Dashboard > Plugins
- If updates are available, update before Friday (time for testing before weekend)
- Never update directly on a live site without a backup

**Monitor site performance:**
- Check PageSpeed Insights scores
- Review Google Search Console for crawl errors or indexing issues
- Look for unusual traffic spikes or drops

### Monthly Tasks

**Full site audit:**
1. Run Yoast/RankMath site audit feature
2. Fix high-priority issues
3. Check for broken links (Broken Link Checker plugin or Screaming Frog)
4. Verify schema markup on top pages (Rich Results Test)
5. Check Google Business Profile data sync (see gbp-optimization.md Gate 2)

**Security check:**
1. Review WordPress user accounts (Dashboard > Users) — remove unused accounts
2. Check plugin list for unused plugins — deactivate and delete them
3. Verify WordPress core, plugins, and theme are up to date
4. Check file permissions (644 for files, 755 for directories)

**Content review:**
1. Review blog posts with high impressions but low CTR in Google Search Console
2. Update meta descriptions or titles to improve click-through rate
3. Fix any underperforming pages (positions 10-20) with on-page improvements
4. Monitor AI Overview citations (see geo-ai-optimization.md)

### Quarterly Tasks

**Deep site audit:**
- Run full on-page-audit.md on top 10 pages by traffic
- Run link audit (link-optimization.md)
- Compare current performance against baseline from previous quarter
- Identify and fix technical SEO issues

**Backup and recovery test:**
1. Verify latest backup is available
2. Test restore process in a staging environment (never on live site)
3. Document backup location and restore procedure

**Update inventory:**
1. Update content inventory spreadsheet with new pages published
2. Reconcile schema implementation across site
3. Check for thin or duplicate content pages

### Quarterly Maintenance Schedule

| Month | Focus | Tasks |
|-------|-------|-------|
| Month 1 | Performance | Page Speed audit; Image optimization; Cache config review |
| Month 2 | Content Quality | On-page audit top pages; Content gap analysis; Update meta descriptions |
| Month 3 | Technical | Schema audit; Link audit; Security audit; Backup test |

## Troubleshooting Common WordPress SEO Issues

### Post Not Showing in Search Results

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Not indexed | Check Google Search Console > Pages report | Submit URL for indexing via GSC URL Inspection |
| Blocked by robots.txt | Check if page URL matches `disallow:` pattern in robots.txt | Edit robots.txt to allow the page (Settings > Yoast > Tools > File Editor) |
| Marked as noindex | Check page meta robots tag | Edit page and uncheck "Discourage search engines" in SEO plugin |
| Canonicalized to wrong URL | Check canonical tag in page source | Fix canonical URL in SEO plugin or meta tags |
| Too new | Post published less than 1 week ago | Wait and resubmit to GSC if no indexing after 7 days |

### Title Tag or Meta Description Not Showing in Search Results

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Title too long | Check character count in GSC | Edit title to 50-60 characters |
| Meta description missing | Check page source for meta description tag | Add meta description in SEO plugin metabox |
| Google auto-generates title/description | Check search result in actual Google Search | Google sometimes rewrites for better relevance; only fix if consistently wrong |

### Low Click-Through Rate (CTR)

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Weak title or meta description | Check search result copy | A/B test new title/description in GSC; Aim for benefit or curiosity |
| Low position (6+) | Check current position in GSC | Optimize on-page content to improve ranking |
| Competing results are stronger | Check top 3 results | Differentiate with unique angle or stronger value prop |

### Broken Links Detected

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Page URL changed | Check if old URL redirects correctly | Ensure 301 redirect is in place (Redirection plugin) |
| External site went down | Check if external URL is responding | Use Broken Link Checker to identify and remove/update link |
| Typo in link | Check URL spelling in page editor | Fix typo and republish |

### Schema Markup Invalid

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| JSON syntax error | Use Google Rich Results Test | Check for missing quotes, commas, brackets; use JSON validator |
| Missing required field | Check Rich Results Test error message | Add required field (e.g., `"name"` for all schema types) |
| Wrong schema type | Check if schema type matches content | Change schema type in SEO plugin or code |
| Stale data | Schema rating doesn't match current GBP data | Update schema with current GBP data (see gbp-optimization.md Gate 2) |

### Page Speed Issues

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Large images | Check PageSpeed report for "Properly size images" | Compress images with WP Smush or Imagify plugin |
| Render-blocking CSS | Check PageSpeed report | Defer non-critical CSS (Autoptimize plugin or WP Rocket) |
| Too many plugins | Check installed plugins list | Deactivate and delete unused plugins |
| No caching | Check if caching plugin is installed | Install WP Super Cache or W3 Total Cache |

## WordPress Plugin Recommendations

### Essential Plugins

| Plugin | Purpose | Free Tier? | Notes |
|--------|---------|-----------|-------|
| Yoast SEO OR RankMath | On-page SEO, schema | Yes (limited) | Choose one, not both |
| Broken Link Checker | Find broken links | Yes | Run monthly |
| Redirection | 301 redirects | Yes | Essential if changing URLs |
| WP Super Cache | Page caching | Yes | Improves page speed |
| Autoptimize | Minify CSS/JS | Yes | Improves page speed |

### Recommended Plugins (if budget allows)

| Plugin | Purpose | Cost | Value |
|--------|---------|------|-------|
| RankMath Pro | Advanced SEO, AI writing | $70-200/yr | Good ROI for content-heavy sites |
| WP Rocket | Advanced caching and optimization | $39-299/yr | Excellent for page speed |
| All in One SEO | Full-featured alternative to Yoast/RankMath | $99-199/yr | Comprehensive; fewer reviews than Yoast |
| MonsterInsights | GA4 integration with dashboard | $99-299/yr | Better GA4 integration than free plugins |

### Plugins to Avoid

- **Keyword density checkers** (outdated, encourage keyword stuffing)
- **Automatic posting tools** (often violate platform ToS)
- **Private network plugins** (risky for site reputation)
- **Heavy page builder plugins** (slow and difficult to maintain)

### Plugin Evaluation Checklist

Before installing a plugin, verify:

- [ ] Last update within last 6 months (not abandoned)
- [ ] Active install count: 10,000+ (popular and well-supported)
- [ ] Rating: 4.0+ stars (quality plugin)
- [ ] No known security issues (check WordPress security mailing list)
- [ ] Compatible with current WordPress version
- [ ] No conflicting plugins already installed
- [ ] Minimal performance impact (check if plugin increases page load time)

## Integration with Other Workflows

### Before Publishing

1. **Content Brief (Workflow 2):** Content should be written against the brief
2. **On-Page Audit (Workflow 4):** Run 12-point audit before publishing
3. **Link Optimization (link-optimization.md):** Internal link plan should be in place before publishing
4. **GBP Sync (gbp-optimization.md):** If publishing service pages, ensure schema will match GBP data

### After Publishing

1. **Link Optimization:** Implement blog-to-service links immediately after publishing blog post
2. **GBP Optimization:** Ensure schema on service pages matches current GBP data
3. **Monitoring (geo-ai-optimization.md):** Track if page gets cited in AI Overviews

## Publishing Checklist (All Page Types)

- [ ] Content meets word count target (compared to competitors)
- [ ] All 12 points of on-page-audit.md passed
- [ ] Internal links added (2-3 for blogs, 3+ for service pages)
- [ ] External links to authoritative sources (1-3 per page)
- [ ] All images have alt text and are optimized
- [ ] Schema markup present and validated
- [ ] Title tag: 50-60 characters with keyword
- [ ] Meta description: 150-160 characters with keyword and CTA
- [ ] H1 contains keyword and matches page intent
- [ ] Heading hierarchy correct (no skipped levels)
- [ ] Mobile preview checked
- [ ] Page speed acceptable (70+ mobile, 85+ desktop on PageSpeed)
- [ ] All links tested (no broken internal or external links)
- [ ] Featured image set
- [ ] Category and tags assigned (if using)
- [ ] Baseline recorded if updating existing page
- [ ] Published to live site (not draft)
- [ ] Cache cleared (plugin, CDN, server)
- [ ] URL submitted to Google Search Console
- [ ] Monitoring set up (GSC, GA4, AI Overview tracking)

## Reference Links

- Schema.org: https://schema.org
- Google Search Central: https://developers.google.com/search
- Google Rich Results Test: https://search.google.com/test/rich-results
- WordPress Codex: https://codex.wordpress.org
- Yoast SEO Documentation: https://yoast.com/wordpress/plugins/seo/
- RankMath Documentation: https://rankmath.com/kb/
