# Google Maps Business Contacts for Germany

Pull **contactable leads for German local businesses** — dentists, plumbers, electricians, tradespeople, restaurants, hair salons, car workshops, physiotherapists and more — straight from Google Maps, with the public contact details from each business's own website attached.

You get one structured record per business: **place data** (name, category, address, phone, website, rating, review count) **plus the contacts published on the business's website** — emails, phone numbers and social profile links. The input comes prefilled with a German-language search pack covering Berlin, Munich and Hamburg, and the proxy country is prefilled to **DE**, so categories and addresses render in German, the way a local buyer sees them.

Built for **agencies that sell to German local businesses** — web design, local marketing, booking systems, review management — and for anyone building a prospect list of German trades and services with working contact details.

## Quickstart

Default input — eight German trades/services across three cities; swap in your own terms and cities:

```json
{
  "searchTerms": [
    "Zahnarzt in Berlin",
    "Installateur in Berlin",
    "Elektriker in München",
    "Handwerker in München",
    "Restaurant in Hamburg",
    "Friseur in Hamburg",
    "Kfz-Werkstatt in Berlin",
    "Physiotherapie in München"
  ],
  "maxPlaces": 200,
  "extractContacts": true,
  "proxyCountry": "DE"
}
```

One trade + one city per term, written in German exactly as a local customer would type it into Maps. To cover several markets, duplicate the pack per city. To go deep on one trade (say, every dental practice in Bavaria), keep a single term and raise `maxPlaces`. Businesses are deduplicated by Google place ID across all terms, so overlapping terms never double-charge you.

**German search wording that works well on Maps:** `Zahnarzt` (dentist), `Installateur` (plumber), `Elektriker` (electrician), `Handwerker` (tradesperson), `Kfz-Werkstatt` (car workshop), `Friseur` (hair salon), `Restaurant`, `Physiotherapie` (physiotherapy), `Tischler` (carpenter), `Rechtsanwalt` (lawyer), `Reinigungsfirma` (cleaning company), `Klimaanlage` (air conditioning).

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Place scraped** | **$0.004 / business** | For every business record in the dataset |
| **Lead scraped** | **$0.10 / lead** | **Only** when the business's website yields at least one public email or phone (`contactFound: true`) |

No contact found → no lead charge. No website → no lead charge. You never pay the premium for an empty record.

## How it works

1. **Maps phase (browser).** For each search term, the Actor opens `google.com/maps/search/<term>` in Chromium through Apify Proxy (residential by default, exit IP pinned to Germany unless you change `proxyCountry`), dismisses the EU consent dialog if shown, scrolls the results feed and harvests every result card. It then navigates to each place page directly and reads the detail panel. Places are deduplicated by Google place ID across all search terms.
2. **Contact phase (plain HTTP, no browser).** For every business with a website, the Actor fetches the homepage plus up to 3 likely contact pages (discovered from the homepage's own links — `/kontakt`, `/contact`, `/about`, `/impressum`, …) and extracts:
   - **emails** — `mailto:` links first, then a text pass with placeholder / image-filename / tracker-address filtering and light de-obfuscation (`name [at] domain [dot] com`);
   - **phones** — `tel:` links first, then a conservative text pass;
   - **social links** — Facebook, Instagram, LinkedIn, Twitter/X, YouTube profile URLs (share/intent/post URLs excluded).

   Websites shared by several locations (chains and franchises) are fetched once.

If Google serves its bot-detection "sorry" page for a search (rare through residential IPs), the Actor detects it, marks that term `BLOCKED_BY_GOOGLE` in the run metrics and finishes honestly with whatever it has — it does not crash or fabricate results.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `searchTerms` | string array | eight-term German pack (Berlin / Munich / Hamburg) | One trade + one city per term, in German, typed exactly as in Google Maps. |
| `maxPlaces` | integer | `200` | Cap on unique businesses across all terms (max 1000). |
| `extractContacts` | boolean | `true` | Turn off for place data only (no lead events are charged). |
| `proxyGroup` | string | `RESIDENTIAL` | Apify Proxy group for the Maps browser phase. Residential is strongly recommended. |
| `proxyCountry` | string | `DE` | Exit-IP country. Prefilled to Germany; change only when retargeting the pack to another German-speaking market (AT, CH). |
| `useApifyProxy` | boolean | `true` | Off only for local diagnostics. |

## Output — one record per business

| Field | Description |
|---|---|
| `name` | Business name. |
| `category` | e.g. "Zahnarzt", "Restaurant" (renders in the exit IP's Google UI language — German with `proxyCountry: DE`). |
| `address` | Address as shown on Maps. |
| `phone` | Phone as shown on Maps (website phones are in `_contact.phones`). Every record with a Maps listing phone is callable even without a website hit. |
| `website` | Website URL listed on Maps, or `null`. |
| `rating` / `reviewsCount` | Rating and review count from Maps — your prioritisation signal (a 4.9-star practice with 600 reviews is a different prospect from a 3.9 with 12). |
| `mapsUrl` | Link to the place on Google Maps. |
| `featureId` | Maps feature id (`0x…:0x…`). |
| `placeId` | Google `ChIJ…` place id — the deduplication key. |
| `searchTerm` | Which search produced this business. |
| `contactFound` | `true` when the website yielded ≥ 1 email or phone (the **lead** condition). |
| `_contact` | `{ website, emails[], phones[], socialLinks[], pagesFetched[] }`, or `null` when the business has no website. |

A run summary (businesses found, websites visited, contact and email hit rates, per-search states such as `RENDERED` / `BLOCKED_BY_GOOGLE`) is stored in the key-value store record `metrics` and printed at the end of the run log.

### Sample record (real output)

From the pre-publish test run (`Zahnarzt in Berlin`, 15-place cap): **14 businesses returned, 12 of them with a public contact found on their own website — an 86% contact rate.** One of the 14, verbatim:

```json
{
  "name": "MVZ Zahnzentrum Kudamm GmbH",
  "category": "Zahnarzt",
  "address": "Kurfürstendamm 33, 10719 Berlin",
  "phone": "030 81455310",
  "website": "https://www.dental21-kudamm.de/?utm_medium=directory&utm_source=google&utm_campaign=bookings_directory_google",
  "rating": 4.8,
  "reviewsCount": 1054,
  "mapsUrl": "https://www.google.com/maps/place/MVZ+Zahnzentrum+Kudamm+GmbH/data=!4m7!3m6!1s0x47a851c7c9ea6ba5:0xf05cac2a021273af!8m2!3d52.502979!4d13.324368!16s%2Fg%2F11rfrx04tg!19sChIJpWvqycdRqEcRr3MSAiqsXPA?authuser=0&hl=de&g_ep=EgoyMDI2MTEyMy4wIJJjKgBIAVAD&rclk=1",
  "featureId": "0x47a851c7c9ea6ba5:0xf05cac2a021273af",
  "placeId": "ChIJpWvqycdRqEcRr3MSAiqsXPA",
  "searchTerm": "Zahnarzt in Berlin",
  "contactFound": true,
  "_contact": {
    "website": "https://www.dental21-kudamm.de/?utm_medium=directory&utm_source=google&utm_campaign=bookings_directory_google",
    "emails": [
      "info@dental21-kudamm.de",
      "datenschutz@dental21.de",
      "medizinproduktesicherheit@patient21.com"
    ],
    "phones": [
      "+493081455310",
      "03081455310",
      "3310719",
      "030322923111"
    ],
    "socialLinks": [
      "https://www.facebook.com/dental21.de",
      "https://www.instagram.com/dental21_de",
      "https://de.linkedin.com/company/dental21"
    ],
    "pagesFetched": [
      "https://www.dental21-kudamm.de/?utm_medium=directory&utm_source=google&utm_campaign=bookings_directory_google",
      "https://www.dental21-kudamm.de/impressum"
    ]
  }
}
```

**Cost per lead, in plain numbers:** a 200-business run costs $0.80 in place events. At the test run's 86% contact rate, about 172 of those 200 would also carry the $0.10 lead charge ($17.20) — roughly $0.105 per usable lead, all-in. The lead charge applies only to businesses whose website yields a public contact. Every run's summary reports its actual hit rate, so you can price your client report or your resale list from real numbers, not promises.

## FAQ

**Chains and multi-location businesses — do I get duplicates?** Two kinds, two answers. The *same location* surfaced by several of your search terms is deduplicated by Google place ID before anything is pushed or charged — you never pay twice for one business. *Different locations* of a chain are separate records on purpose: each location has its own phone, its own reviews and its own manager, and for local outreach the location is the buying unit. If several locations share one chain website, that site is fetched once and its public contact may appear on each location's record — filter by website domain if you want one row per chain.

**Do you charge for duplicates?** No. Deduplication by place ID happens before pushing and charging.

**What if a business has no website?** You get the place record (with the Maps phone, if listed) and pay only the $0.004 place event. For web-design agencies, those records are often the best prospects of all — a busy tradesperson with no website is a pitch waiting to happen.

**Can I use it from the API / n8n / Make / Zapier?** Yes — like every Apify Actor it runs via the Apify API and the official integrations. Send the input JSON, read the default dataset when the run finishes. Run it on a schedule to rebuild a city's trade list monthly and diff against last month's for new businesses and closed ones.

**Which countries are supported?** Anywhere Google Maps has listings. This pack is tuned for Germany (German terms, `proxyCountry: DE`, `/kontakt` page discovery); for another German-speaking market, change the cities in the terms and the `proxyCountry` code to match (AT, CH).

## Limitations (stated plainly)

- **DOM-based extraction.** Google Maps changes its markup regularly; the Actor leans on the most stable hooks available (`div[role="feed"]`, `data-item-id` attributes, the panel `h1`), but a field coming back `null` usually means a selector drifted, not that the data does not exist. Report it and it gets fixed.
- **Website fetching is plain HTTP.** A minority of sites block datacenter IPs or hide contacts behind JavaScript; those come back with empty `_contact` arrays and are **not** charged as leads.
- **Text-derived phones can include false positives.** `tel:`-link phones are reliable; treat text-only numbers as unverified.
- **Public data only — and your responsibility under German law.** The Actor collects contact details that businesses publish on Google Maps and on their own websites. It does not access private data. Business contact details published for commercial purposes are public data, but **cold outreach to German businesses is regulated** (UWG §7 — unsolicited advertising emails to businesses require prior consent or an existing business relationship in most cases; the Impressum email is not a consent to marketing mail). Use the output for research, enrichment and consented outreach, and take your own legal advice before running cold email campaigns in Germany.

## Support

Questions, trade-pack requests, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor saved you a morning of manual list-building, please leave a review — it helps other German-market agencies find it.*

---

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Dentist Leads](https://github.com/Apitory/google-maps-dentist-leads) — run it on Apify: https://apify.com/apitory/google-maps-dentist-leads

- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads

- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads

- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads

- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads

- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads

- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads

- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads

- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
