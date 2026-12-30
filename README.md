# Technical SEO Audit Checklist & Schema.org JSON-LD Templates

An open-source collection of practical **Technical SEO audit checklists** and clean, copy-paste **Schema.org JSON-LD templates** maintained by [EquitySEO](https://equityseo.com/) (a unit of Safe Services).

Built for developers, SEO specialists, and small business owners who want clear technical priorities instead of bloated spreadsheets.

## What's Inside

| Resource | Path | Use Case |
| :--- | :--- | :--- |
| **Technical SEO Audit Checklist** | [`checklists/technical-seo-audit-checklist.md`](checklists/technical-seo-audit-checklist.md) | Crawlability, indexation, heading hierarchy, redirects, Core Web Vitals, and local SEO checks |
| **Organization Schema** | [`schemas/organization.json`](schemas/organization.json) | Brand entity, parent organization, contact details, and `sameAs` links |
| **LocalBusiness Schema** | [`schemas/local-business.json`](schemas/local-business.json) | Physical or service-area businesses targeting Google Maps and local search |
| **Service Schema** | [`schemas/service.json`](schemas/service.json) | Dedicated commercial service landing pages |
| **FAQPage Schema** | [`schemas/faq-page.json`](schemas/faq-page.json) | Structured Q&A blocks on service and guide pages |

## How to Use These Templates

1. Open the JSON-LD file you need inside the `/schemas` folder.
2. Replace all placeholder values (`YOUR_...`) with your verified live business data.
3. Wrap the JSON inside `<script type="application/ld+json"> ... </script>` and place it in your page `<head>` or footer.
4. Validate your markup before publishing using the [Google Rich Results Test](https://search.google.com/test/rich-results) and [Schema.org Validator](https://validator.schema.org/).

## Free Companion Tools & Guides

If you are auditing a site or optimizing a local listing, these free resources pair directly with this repository:

- **Google Business Profile Optimizer:** [equityseo.com/google-business-profile-optimizer/](https://equityseo.com/google-business-profile-optimizer/) — Review and tighten local profile completeness.
- **Free SEO Tools:** [equityseo.com/free-tools/](https://equityseo.com/free-tools/) — Browser-based SEO utilities for quick foundational checks.
- **SEO Insights & Guides:** [equityseo.com/insights/](https://equityseo.com/insights/) — Practical walkthroughs on technical, content, and local SEO.
- **Ethical Link Building Approach:** [equityseo.com/link-building/](https://equityseo.com/link-building/) — How research and useful assets earn relevant mentions.

## Contributing

Pull requests and issues are welcome. If you spot a Schema.org property update, want to add a new template (such as `Article`, `BreadcrumbList`, or `Product`), or improve a checklist item:

1. Fork this repository
2. Create a feature branch (`git checkout -b add-breadcrumb-schema`)
3. Validate any JSON-LD changes with a JSON linter and Schema.org Validator
4. Open a Pull Request describing your change

## License

Released under the [MIT License](LICENSE). Free to use and adapt for personal or commercial projects.
