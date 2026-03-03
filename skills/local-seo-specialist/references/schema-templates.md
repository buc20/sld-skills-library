# Schema Markup Templates and Implementation

Ready-to-use JSON-LD schema templates for local service businesses. Copy, customize, and implement.

## Schema Priority Tiers

### Tier 1: Implement Immediately (Highest Impact)
- LocalBusiness (site-wide)
- Service (each service page)
- FAQ (service pages and blog posts with FAQs)
- AggregateRating (homepage and service pages)

### Tier 2: Implement Within First Month
- Article (all blog posts)
- BreadcrumbList (site-wide)
- HowTo (process/guide content)

### Tier 3: Implement When Relevant
- Event (for promotions or community events)
- AreaServed (multi-location or wide service area)
- Offer (for specific promotions)

## GBP-Schema Sync Protocol

This is critical. If your website schema says one thing and your Google Business Profile says another, search engines lose trust in both. Sync these fields exactly:

| Field | GBP Value | Schema Value | Must Match? |
|-------|-----------|-------------|-------------|
| Business Name | Legal name from GBP | name property | EXACT match |
| Address | GBP address | address property | EXACT match |
| Phone | GBP phone | telephone property | EXACT match |
| Star Rating | Current GBP rating | ratingValue | EXACT match |
| Review Count | Current GBP count | reviewCount | EXACT match |
| Hours | GBP hours | openingHoursSpecification | EXACT match |
| Categories | GBP categories | additionalType or hasOfferCatalog | Aligned |

**Sync frequency:** Monthly at minimum. After any GBP update, update schema within 48 hours.

**How to get current GBP data:**
1. Go to business.google.com
2. Record current rating and review count
3. Update schema ratingValue and reviewCount to match
4. Verify hours match

## Template 1: LocalBusiness (Homepage / Site-Wide)

This is the foundation. Every local business site needs this.

```json
{
  "@context": "https://schema.org",
  "@type": "AutoRepair",
  "@id": "https://example.com/#business",
  "name": "Mike's Auto Shop",
  "image": "https://example.com/images/mikes-auto-shop-exterior.jpg",
  "logo": "https://example.com/images/logo.png",
  "url": "https://example.com",
  "telephone": "+19195551234",
  "email": "info@mikesautoshop.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "1234 Capital Blvd",
    "addressLocality": "Raleigh",
    "addressRegion": "NC",
    "postalCode": "27604",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 35.7796,
    "longitude": -78.6382
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Saturday",
      "opens": "08:00",
      "closes": "14:00"
    }
  ],
  "priceRange": "$$",
  "currenciesAccepted": "USD",
  "paymentAccepted": "Cash, Credit Card, Debit Card",
  "areaServed": [
    {
      "@type": "City",
      "name": "Raleigh",
      "sameAs": "https://en.wikipedia.org/wiki/Raleigh,_North_Carolina"
    },
    {
      "@type": "City",
      "name": "Cary"
    },
    {
      "@type": "City",
      "name": "Durham"
    }
  ],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127",
    "bestRating": "5",
    "worstRating": "1"
  },
  "description": "Mike's Auto Shop provides professional auto repair services in Raleigh, NC. ASE-certified technicians specializing in brake repair, transmission service, engine diagnostics, and routine maintenance. Family-owned since 2005.",
  "foundingDate": "2005",
  "numberOfEmployees": {
    "@type": "QuantitativeValue",
    "value": "8"
  },
  "sameAs": [
    "https://www.facebook.com/mikesautoshop",
    "https://www.google.com/maps/place/?q=place_id:PLACE_ID_HERE"
  ],
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Auto Repair Services",
    "itemListElement": [
      {
        "@type": "OfferCatalog",
        "name": "Brake Services",
        "itemListElement": [
          {"@type": "Offer", "itemOffered": {"@type": "Service", "name": "Brake Pad Replacement"}},
          {"@type": "Offer", "itemOffered": {"@type": "Service", "name": "Rotor Resurfacing"}}
        ]
      },
      {
        "@type": "OfferCatalog",
        "name": "Engine Services",
        "itemListElement": [
          {"@type": "Offer", "itemOffered": {"@type": "Service", "name": "Engine Diagnostics"}},
          {"@type": "Offer", "itemOffered": {"@type": "Service", "name": "Oil Change"}}
        ]
      }
    ]
  }
}
```

## Template 2: Service (Per-Service Page)

Use on every service page. This tells search engines what specific service you offer and where.

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "@id": "https://example.com/brake-repair/#service",
  "name": "Brake Repair Service",
  "description": "Professional brake repair in Raleigh, NC. We handle brake pad replacement, rotor resurfacing, brake line repair, and full brake system diagnostics. All work guaranteed.",
  "provider": {
    "@type": "LocalBusiness",
    "@id": "https://example.com/#business",
    "name": "Mike's Auto Shop"
  },
  "areaServed": [
    {
      "@type": "City",
      "name": "Raleigh"
    },
    {
      "@type": "City",
      "name": "Cary"
    }
  ],
  "serviceType": "Automotive Repair",
  "url": "https://example.com/brake-repair/",
  "image": "https://example.com/images/brake-service.jpg",
  "offers": {
    "@type": "Offer",
    "priceCurrency": "USD",
    "price": "200-800",
    "priceValidUntil": "2026-12-31",
    "availability": "https://schema.org/InStock",
    "url": "https://example.com/brake-repair/"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "42",
    "bestRating": "5",
    "worstRating": "1"
  }
}
```

## Template 3: FAQ (Service Pages / Blog Posts)

Use on any page that answers common questions. AI models heavily weight FAQ schema for citation.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How much does brake repair cost in Raleigh?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Brake repair in Raleigh typically costs $150 to $800 per axle, depending on vehicle type, wear severity, and whether rotors need resurfacing or replacement. For a standard sedan with moderate pad wear, expect $200 to $350 per axle using quality aftermarket parts."
      }
    },
    {
      "@type": "Question",
      "name": "How often should brake pads be replaced?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Brake pads typically last 25,000 to 70,000 miles depending on driving habits and vehicle type. City driving with frequent stops wears pads faster than highway driving. Listen for squealing sounds or check pad thickness quarterly."
      }
    },
    {
      "@type": "Question",
      "name": "Can I drive with worn brake pads?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Driving with severely worn brake pads reduces stopping power, damages rotors, and creates safety hazards. Once pads reach 2mm thickness, they should be replaced immediately. Worn brakes are a top cause of accidents."
      }
    }
  ]
}
```

## Template 4: Article (Blog Posts)

Use on all blog posts. Combines Article schema with FAQ for maximum AI citation potential.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "@id": "https://example.com/brake-repair-guide/#article",
  "headline": "Complete Guide to Brake Repair in Raleigh: Costs, Timeline, and When to Replace",
  "description": "Everything Raleigh drivers need to know about brake repair: what it costs, how long it takes, warning signs, and how to choose a repair shop.",
  "image": "https://example.com/images/brake-repair-guide.jpg",
  "author": {
    "@type": "Person",
    "name": "Mike Johnson",
    "description": "ASE-certified master mechanic with 20 years of auto repair experience in Raleigh, NC. Specializes in brake systems and transmission repair."
  },
  "publisher": {
    "@type": "Organization",
    "@id": "https://example.com/#business",
    "name": "Mike's Auto Shop",
    "logo": "https://example.com/images/logo.png"
  },
  "datePublished": "2026-02-15",
  "dateModified": "2026-02-20",
  "wordCount": 1850,
  "articleBody": "Article content goes here...",
  "mainEntity": {
    "@type": "FAQPage",
    "mainEntity": [
      {
        "@type": "Question",
        "name": "How much does brake repair cost in Raleigh?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Brake repair costs $150 to $800 per axle..."
        }
      }
    ]
  }
}
```

## Template 5: HowTo (Process/Guide Content)

Use when describing how-to processes or step-by-step guides. Great for DIY or educational content.

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to Check If Your Brakes Need Replacement",
  "description": "Step-by-step guide to inspecting your brake pads and determining if replacement is needed.",
  "image": "https://example.com/images/howto-brake-check.jpg",
  "author": {
    "@type": "Person",
    "name": "Mike Johnson"
  },
  "estimatedCost": {
    "@type": "PriceSpecification",
    "priceCurrency": "USD",
    "price": "0"
  },
  "totalTime": "PT15M",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "Remove the Wheel",
      "text": "Safely jack up your vehicle and remove the wheel to access the brake assembly. Use jack stands for safety.",
      "image": "https://example.com/images/howto-step1.jpg"
    },
    {
      "@type": "HowToStep",
      "position": 2,
      "name": "Measure Pad Thickness",
      "text": "Use a ruler or caliper to measure the thickness of the friction material on the brake pad. If under 2mm, replacement is needed soon.",
      "image": "https://example.com/images/howto-step2.jpg"
    },
    {
      "@type": "HowToStep",
      "position": 3,
      "name": "Listen for Warning Signs",
      "text": "Drive slowly and apply brakes gently. A squealing sound indicates the wear indicator is contacting the rotor, meaning pads are near end of life.",
      "image": "https://example.com/images/howto-step3.jpg"
    }
  ]
}
```

## Template 6: Combined @graph Schema

For pages that need multiple schema types (most service pages need Service + FAQ + LocalBusiness reference).

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "AutoRepair",
      "@id": "https://example.com/#business",
      "name": "Mike's Auto Shop",
      "telephone": "+19195551234",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "1234 Capital Blvd",
        "addressLocality": "Raleigh",
        "addressRegion": "NC",
        "postalCode": "27604"
      },
      "aggregateRating": {
        "@type": "AggregateRating",
        "ratingValue": "4.8",
        "reviewCount": "127"
      }
    },
    {
      "@type": "Service",
      "name": "Brake Repair Service",
      "provider": {"@id": "https://example.com/#business"},
      "description": "Professional brake repair in Raleigh, NC.",
      "areaServed": {"@type": "City", "name": "Raleigh"}
    },
    {
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "How much does brake repair cost in Raleigh?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Brake repair in Raleigh costs $150 to $800 per axle depending on vehicle and severity."
          }
        }
      ]
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/"},
        {"@type": "ListItem", "position": 2, "name": "Services", "item": "https://example.com/services/"},
        {"@type": "ListItem", "position": 3, "name": "Brake Repair", "item": "https://example.com/brake-repair/"}
      ]
    }
  ]
}
```

## Implementation Methods

### Method 1: SEO Plugin (Yoast / RankMath)
Best for Article and basic LocalBusiness schema. Both plugins auto-generate some schema. Configure in plugin settings first, then customize per page.

### Method 2: Custom HTML Block in WordPress
For FAQ, HowTo, and Service schema. Add a Custom HTML block at the bottom of the content, paste the JSON-LD `<script>` tag.

### Method 3: Theme Header (Site-Wide Schema)
For LocalBusiness schema that appears on every page. Use "Insert Headers and Footers" plugin or edit theme header.php.

### Method 4: Schema Pro Plugin
For automated schema across page types. Map fields to schema properties in the plugin settings.

See references/wordpress-implementation.md for detailed WordPress procedures.

## Testing and Validation

### Before Publishing
1. Copy your JSON-LD
2. Paste into Google's Rich Results Test: https://search.google.com/test/rich-results
3. Fix any errors (red)
4. Review warnings (yellow) and address if possible
5. Verify data matches GBP (rating, review count, address)

### After Publishing
1. Check the live URL in Rich Results Test
2. Clear any caching (plugin cache, CDN)
3. Verify in Google Search Console under Enhancements
4. Monitor for schema errors in GSC over the next week

### Common Validation Errors
- **Missing required field:** Check the schema type's required properties
- **Invalid value for field:** Check data types (string vs number, date format)
- **URL not found:** Ensure all referenced URLs are live and accessible
- **Mismatched data:** Schema rating/reviews don't match GBP (sync issue)

## Maintenance Schedule

**Monthly:**
- Sync AggregateRating with current GBP data (rating and review count)
- Update dateModified on any pages with content changes
- Check GSC for new schema errors

**Quarterly:**
- Full schema audit across all key pages
- Test all schema with Rich Results Test
- Update business hours if seasonal changes apply
- Review and update service descriptions and pricing

**After Any GBP Change:**
- Update corresponding schema within 48 hours
- Test affected pages with Rich Results Test
