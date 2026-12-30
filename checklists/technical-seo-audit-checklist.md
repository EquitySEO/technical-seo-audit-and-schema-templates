# Technical SEO Audit Checklist (2026)

A practical, prioritized checklist to diagnose crawl friction, structural issues, and indexation bottlenecks before scaling content or outreach.

## 1. Crawlability & Indexation
- [ ] Confirm all key revenue and service pages return HTTP `200 OK`.
- [ ] Verify `robots.txt` does not accidentally block important directories, CSS/JS assets, or search crawlers.
- [ ] Submit a clean XML sitemap in Google Search Console containing only canonical, indexable `200` URLs.
- [ ] Check for unintended `noindex` meta tags or `X-Robots-Tag` headers on live pages.
- [ ] Audit Google Search Console **Pages** report for `Crawled - currently not indexed`, soft 404s, and redirect chains.

## 2. URL Hygiene, Canonicals & Redirects
- [ ] Enforce a single preferred protocol and host (`https://` + `www` or non-`www`) with `301` redirects.
- [ ] Clean up messy or duplicate WordPress slugs (e.g., `/page-2-2/` or duplicate `/contact/` vs. `/contact-us/`).
- [ ] Ensure every indexable page has a self-referencing `<link rel="canonical">` tag.
- [ ] Fix internal links pointing to `301` redirects or `404` URLs directly at the source.

## 3. HTML Structure & On-Page Clarity
- [ ] Use **one** descriptive `<h1>` per page matching the page's primary search intent.
- [ ] Follow a logical heading hierarchy (`H1` → `H2` → `H3`) without skipping levels for styling.
- [ ] Write unique `<title>` tags (~50–60 chars) and meta descriptions (~140–155 chars) for every important URL.
- [ ] Give each core service its own dedicated landing page instead of grouping multiple commercial intents on one generic `/services/` URL.
- [ ] Replace generic internal anchor text (*"Learn more"*, *"Click here"*) with descriptive anchors.

## 4. Performance & Core Web Vitals (Mobile First)
- [ ] **LCP (Largest Contentful Paint):** Under `2.5s` (preload hero image, compress to WebP/AVIF, optimize server TTFB).
- [ ] **INP (Interaction to Next Paint):** Under `200ms` (minimize heavy third-party scripts and long main-thread tasks).
- [ ] **CLS (Cumulative Layout Shift):** Under `0.1` (set explicit `width`/`height` on images, ads, and embeds).
- [ ] Remove duplicate desktop/mobile navigation DOM markup where possible to reduce DOM size.

## 5. Structured Data & Entity Signals
- [ ] Implement `Organization` or `LocalBusiness` JSON-LD on the homepage with consistent NAP (Name, Address, Phone) and `sameAs` links.
- [ ] Add `Service`, `Article`, `BreadcrumbList`, or `FAQPage` schema only where matching content is visible on the page.
- [ ] Validate all JSON-LD blocks with Google's Rich Results Test and fix syntax warnings.

## 6. Local SEO & Trust Foundations
- [ ] Keep phone numbers, WhatsApp links, working hours, and business name consistent across header, footer, Contact page, and Google Business Profile.
- [ ] Verify Privacy Policy, Terms, and About pages resolve to clean URLs and real content.
- [ ] Include visible proof signals on key pages (case summaries, author/team info, and clear contact options).

---
*Maintained by [EquitySEO](https://equityseo.com/). Need a quick local listing check? Try the free [Google Business Profile Optimizer](https://equityseo.com/google-business-profile-optimizer/).*
