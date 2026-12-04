# Punjab local business websites study (November 2026)

Aggregate data from a study by [Geeks Crew](https://geekscrew.com), a software and web development company in Hoshiarpur, Punjab, India.

**Headline:** of 253 independent, top-ranked businesses on Google Maps in five Punjab cities, **57% had no proper website**.

Full write-up with charts and advice for business owners: https://geekscrew.com/blog/punjab-business-websites-study-2026

## Files

| File | What it holds |
|---|---|
| `data/by_business_type.csv` | Share of businesses with no proper website, by business type |
| `data/by_city.csv` | Share of businesses with no proper website, by city |
| `data/website_checks.csv` | What we found when we opened the websites that did exist |

## Method

We ran 20 Google Maps searches on 22 November 2026: "dentist", "restaurant", "beauty salon" and "IELTS coaching" in Ludhiana, Jalandhar, Amritsar, Patiala and Hoshiarpur. For each search we recorded the first 15 results, removing sponsored results, duplicates and listings whose details did not load. That left 293 listings. We excluded 40 branch pages of national or regional chains, which leaves 253 independent businesses.

For each listing we recorded the link shown under Website. We then opened every second website in alphabetical order (60 of 108) in Chrome, with "Always use secure connections" switched on, and recorded whether it loaded securely, whether it had tap-to-call and WhatsApp links, structured data, analytics, a meta description, and how long the page took to be ready.

"No proper website" means the Google listing links to nothing, to a social media page or chat link, or to a free subdomain such as name.grexa.site or name.netlify.app.

## Limitations

- The first 15 Maps results lean towards busier, better-reviewed businesses, so the true share without a website is probably higher.
- Results are a snapshot of one day.
- Load times come from one broadband connection, not a lab test.
- A site that would not open securely may be either HTTP-only or offline; we did not separate the two.
- No business is named.

## Licence and citation

The data is released under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You can use it in articles, reports and teaching. Please credit "Geeks Crew (2026), Punjab local business websites study" and link to https://geekscrew.com/blog/punjab-business-websites-study-2026.

For the full anonymised data or a comment, email contact@geekscrew.com.
