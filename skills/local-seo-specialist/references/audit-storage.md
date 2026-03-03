# Audit Baseline Storage System

Store, retrieve, and compare SEO audit data across time so progress is measurable and regressions are catchable.

## Why This Exists

Without stored baselines, every audit starts from zero. You cannot prove ROI, catch ranking drops early, or show a client that the work is working. This system fixes that.

## Storage Location

All baselines are stored as structured data in the project's working directory or a designated data store.

**Default path:** `/sessions/[session-id]/seo-baselines/`

**File naming convention:** `[client-slug]-[audit-type]-[YYYY-MM-DD].json`

**Examples:**
- `mikes-auto-shop-full-audit-2026-02-20.json`
- `mikes-auto-shop-gbp-baseline-2026-02-20.json`
- `mikes-auto-shop-page-baseline-brake-repair-2026-02-20.json`

## Baseline Types

### 1. Full Site Baseline
Captured during initial audit or quarterly re-audit. Contains everything.

```json
{
  "type": "full_site_baseline",
  "client": "Mike's Auto Shop",
  "domain": "mikesautoshop.com",
  "date": "2026-02-20",
  "ga_data": {
    "period": "last_90_days",
    "total_sessions": 4250,
    "organic_sessions": 2890,
    "organic_percentage": 68,
    "top_pages": [
      {"path": "/brake-repair", "sessions": 620, "engagement_rate": 0.72},
      {"path": "/", "sessions": 580, "engagement_rate": 0.65}
    ]
  },
  "gsc_data": {
    "period": "last_90_days",
    "total_impressions": 45000,
    "total_clicks": 2890,
    "average_ctr": 6.4,
    "average_position": 14.2,
    "top_queries": [
      {"query": "brake repair raleigh", "impressions": 3200, "clicks": 410, "position": 4.2},
      {"query": "auto repair raleigh nc", "impressions": 5800, "clicks": 320, "position": 8.7}
    ],
    "quick_win_keywords": [
      {"query": "transmission repair raleigh", "position": 12.3, "impressions": 1800}
    ]
  },
  "ahrefs_data": {
    "domain_rating": 28,
    "referring_domains": 142,
    "total_backlinks": 890,
    "organic_keywords": 340,
    "organic_traffic_estimate": 2100
  },
  "gbp_data": {
    "rating": 4.8,
    "review_count": 127,
    "primary_category": "Auto Repair Shop",
    "secondary_categories": ["Brake Shop", "Transmission Shop"],
    "completeness_percentage": 85,
    "last_post_date": "2026-02-15",
    "photo_count": 34
  },
  "map_pack": {
    "keyword": "auto repair raleigh",
    "position": 2,
    "screenshot_path": "screenshots/map-pack-2026-02-20.png"
  },
  "schema_status": {
    "homepage": {"types": ["LocalBusiness", "Organization"], "issues": []},
    "brake_repair": {"types": ["Service"], "issues": ["missing FAQ schema"]},
    "blog_posts": {"types": ["Article"], "issues": ["no FAQ schema on any post"]}
  },
  "technical_health": {
    "ahrefs_health_score": 78,
    "critical_errors": 3,
    "warnings": 12,
    "core_web_vitals": {
      "mobile": "needs_improvement",
      "desktop": "good"
    }
  }
}
```

### 2. Page-Level Baseline
Captured before modifying any specific page. Required by Gate 1.

```json
{
  "type": "page_baseline",
  "client": "Mike's Auto Shop",
  "page_url": "/brake-repair",
  "date": "2026-02-20",
  "reason": "Pre-optimization baseline before title tag and content update",
  "ga_metrics": {
    "period": "last_90_days",
    "sessions": 620,
    "users": 540,
    "engagement_rate": 0.72,
    "avg_engagement_time": "2m 14s",
    "conversions": 18
  },
  "gsc_metrics": {
    "period": "last_90_days",
    "impressions": 8400,
    "clicks": 620,
    "ctr": 7.4,
    "avg_position": 5.8,
    "ranking_keywords": [
      {"query": "brake repair raleigh", "position": 4.2, "clicks": 410},
      {"query": "brake pad replacement raleigh nc", "position": 6.1, "clicks": 89},
      {"query": "brake service near me", "position": 11.3, "clicks": 42}
    ]
  },
  "current_seo": {
    "title_tag": "Brake Repair Raleigh NC | Mike's Auto Shop",
    "meta_description": "Professional brake repair in Raleigh...",
    "h1": "Brake Repair Services",
    "word_count": 780,
    "schema_types": ["Service"],
    "internal_links_in": 4,
    "internal_links_out": 3,
    "external_links": 1
  }
}
```

### 3. GBP Baseline
Captured before any GBP changes. Required by Gate 2.

```json
{
  "type": "gbp_baseline",
  "client": "Mike's Auto Shop",
  "date": "2026-02-20",
  "reason": "Pre-optimization baseline before secondary category update",
  "map_pack_position": {
    "keyword": "auto repair raleigh",
    "position": 2,
    "screenshot_path": "screenshots/map-pack-2026-02-20.png"
  },
  "profile_snapshot": {
    "rating": 4.8,
    "review_count": 127,
    "primary_category": "Auto Repair Shop",
    "secondary_categories": ["Brake Shop", "Transmission Shop"],
    "description": "Mike's Auto Shop provides professional auto repair...",
    "services_listed": 8,
    "photo_count": 34,
    "last_post_date": "2026-02-15"
  },
  "risk_level": "HIGH",
  "risk_reason": "Currently in map pack position 2. Any changes require explicit approval."
}
```

### 4. Keyword Tracking Baseline
Snapshot of keyword rankings for ongoing monitoring.

```json
{
  "type": "keyword_tracking",
  "client": "Mike's Auto Shop",
  "date": "2026-02-20",
  "keywords": [
    {"keyword": "auto repair raleigh", "position": 8.7, "page": "/", "change_from_last": -1.2},
    {"keyword": "brake repair raleigh", "position": 4.2, "page": "/brake-repair", "change_from_last": 0.5},
    {"keyword": "transmission repair raleigh", "position": 12.3, "page": "/transmission", "change_from_last": "new"}
  ]
}
```

## Storage Operations

### Storing a Baseline

1. Gather all required data (see baseline type above)
2. Format as JSON
3. Save to storage location with proper naming convention
4. Log the storage event:
```
[2026-02-20] Stored full_site_baseline for Mike's Auto Shop
  File: mikes-auto-shop-full-audit-2026-02-20.json
  Key metrics: DR 28, 127 reviews, 4.8 rating, map pack #2
```

### Retrieving a Baseline

When running a comparison or follow-up audit:
1. Check storage location for most recent baseline of same type
2. Load the JSON
3. Compare current metrics against stored metrics
4. Flag any significant changes (positive or negative)

### Comparison Report

When comparing current state to a stored baseline, generate a delta report:

```
# SEO Progress Report: Mike's Auto Shop
Baseline Date: 2026-01-15
Current Date: 2026-02-20
Period: 36 days

## Key Metric Changes
| Metric | Baseline | Current | Change | Status |
|--------|----------|---------|--------|--------|
| Domain Rating | 26 | 28 | +2 | Improving |
| Organic Sessions (90d) | 2,400 | 2,890 | +20.4% | Improving |
| Average Position | 15.8 | 14.2 | +1.6 | Improving |
| Review Count | 118 | 127 | +9 | On Track |
| Map Pack Position | 3 | 2 | +1 | Improving |

## Keyword Movement
| Keyword | Was | Now | Change |
|---------|-----|-----|--------|
| brake repair raleigh | 5.8 | 4.2 | +1.6 positions |
| auto repair raleigh nc | 9.4 | 8.7 | +0.7 positions |
| transmission repair raleigh | not ranking | 12.3 | NEW |

## Flags
- POSITIVE: Organic traffic up 20% in 36 days
- POSITIVE: Map pack improved from #3 to #2
- WATCH: transmission repair page still on page 2, needs content expansion
- ACTION: 9 new reviews added, keep momentum going
```

## Integration with Workflows

### During Site Audit (Workflow 1)
After completing the audit, always store a full site baseline. This becomes the reference point for all future work.

### Before Page Changes (Gate 1)
Before touching any existing page, store a page-level baseline. This is non-negotiable. If you skip this and rankings drop, there is no way to diagnose what happened.

### Before GBP Changes (Gate 2)
Before any GBP modification, store a GBP baseline with map pack screenshot. If the client is in positions 1-3, flag as HIGH RISK.

### Monthly Check-ins
Pull fresh data and compare against the most recent full site baseline. Generate a comparison report. Store new keyword tracking baseline.

### Quarterly Re-Audits
Run full site audit and compare against previous full baseline. This is the comprehensive health check that shows cumulative progress.

## Retention Policy

Keep all baselines indefinitely. Storage is cheap. The ability to show a client their 6-month or 12-month trajectory is worth more than disk space.

At minimum, retain:
- All full site baselines (quarterly)
- All page-level baselines (before any change)
- All GBP baselines (before any change)
- Monthly keyword tracking snapshots

## Troubleshooting

**Problem:** No baseline exists for a page about to be modified.
**Solution:** Stop. Create the baseline first. This is Gate 1 and it cannot be skipped.

**Problem:** Baseline data is incomplete (missing GA or GSC data).
**Solution:** Document what is missing and why. If access to a tool is unavailable, note it in the baseline and gather what you can. Partial baseline is better than no baseline.

**Problem:** Client's map pack position dropped after GBP change.
**Solution:** Pull the pre-change GBP baseline. Compare what changed. Revert the specific change. Re-check position in 48 hours. Document the incident.
