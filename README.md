**[Adobe Stock Scraper](https://apify.com/dz_omar/adobe-stock-scraper?fpr=smcx63)** collects **every asset from any Adobe Stock search**: type a search term or paste any **stock.adobe.com search link** or **contributor page**, and get each photo, illustration, vector, video, template, 3D asset or audio track as structured data: **title, media type, contributor name and profile link, category, dimensions or duration, license types and prices, premium level, AI-generated flag, upload date (videos), preview and thumbnail links and the "find similar" link**. Turn on keywords and every asset also gets **its full keyword list**.

On top of the assets, every run writes two research records: **KEYWORD_TRENDS** (per search: Adobe Stock's total, its own facet counts by orientation, aspect ratio, shot size, AI, undiscovered and more, plus the mix of what you collected and the top keywords) and **CONTRIBUTORS** (per contributor: profile, portfolio size on Adobe Stock and what the run found of them).

It is built for **microstock contributors** researching what sells and which keywords the top assets use, **designers and agencies** building mood boards and shortlists, **marketers** checking what exists before a shoot, and **data teams** who need Adobe Stock catalogue data in bulk.

## What does Adobe Stock Scraper do?

- 🔎 **Every filter of the site**: asset type, sort (Relevance, Most Recent, Popularity, Downloads, Undiscovered), price (Standard, Premium, Free), generative AI (only / exclude), orientation, people (include / exclude), race / ethnicity, color, undiscovered, transparent and isolated backgrounds
- 🔗 **Any search link as-is**: set filters on stock.adobe.com, copy the link, paste it; every filter the site put in the link is kept, including the ones without an input field
- 👤 **Contributor portfolios**: paste a contributor page and get their whole portfolio (up to 10,000 assets per search)
- 🏷️ **Every keyword per asset** (option): the full keyword list the contributor gave each asset
- 📈 **Keyword trends**: Adobe Stock's total and facet counts for each search, the AI / premium / free share, top categories and top keywords of what you collected
- 🧑‍🎨 **Contributor stats**: portfolio size on Adobe Stock (option), media mix and how many of their assets each search returned

Running it on Apify also gives you **API access**, **scheduling**, **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from Adobe Stock?

| Group | Fields |
|---|---|
| 🆔 Asset | asset ID, title, asset page link, media type (Photo, Illustration, Vector, Video, Template, 3D, Music track), MIME type, file format |
| 👤 Contributor | contributor name, contributor ID, profile link, portfolio size (option) |
| 🗂️ Category | category ID and name |
| 📐 Size | width and height in pixels; videos: duration, frame rate, codec, bitrate, file size; audio: duration, tempo, moods, genres, album |
| 💳 License | license types offered, extended license price, premium level, premium / standard / free flags |
| 🤖 Content flags | AI-generated, Adobe Firefly generated, transparent, panoramic, illustrative, sensitive-content level |
| 📅 Dates | upload date for videos and some templates (Adobe Stock shows none for images) |
| 🖼️ Previews | thumbnails (360 px, 500 px, 1000 px, WebP), watermarked preview, video previews |
| 🏷️ Keywords (option) | every keyword of the asset |
| 🧭 Context | the search that found it, rank in that search, Adobe Stock's total for the search, "find similar" link, time of extraction |

### Why use Adobe Stock Scraper on Apify?

Adobe Stock shows 100 assets a page and no export. This Actor walks every page of a search (up to the 10,000 assets Adobe Stock lists per search), keeps the site's own order, removes duplicates across searches and adds the keywords and research records, so a keyword study or a contributor's portfolio is one run instead of hours of clicking.

## How to scrape Adobe Stock search results

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Type one or more **Search terms** (for example `coffee`, `mountain lake`), or paste **Adobe Stock links**: a search link with your filters or a contributor page.
3. For search terms, pick the **filters** you want: asset type, sort, price, generative AI, orientation, people, race / ethnicity, color, undiscovered, transparent, isolated.
4. Set **Maximum assets per search** (start with 100; Adobe Stock lists at most 10,000 per search).
5. Turn on **Add every keyword of each asset** for keyword research, and **Contributor portfolio size** for contributor stats.
6. Click **Start**, then download the results from the **Output** tab as JSON, CSV or Excel, or open the **KEYWORD_TRENDS** and **CONTRIBUTORS** records.

> 💡 A link keeps exactly the filters you set on the site; the filter fields apply to search terms. Need more than 10,000 assets on a topic? Split it into more specific searches or add filters.

## How much does it cost to scrape Adobe Stock?

This Actor uses **pay-per-event** pricing: you pay for assets delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the Actor runs on 2 GB, so 2 events = $0.02 per run) | $0.01 | $0.01 | $0.01 | $0.01 |
| Asset (full search record) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| Asset keywords add-on (per asset whose keywords were read) | $0.003 | $0.0027 | $0.0024 | $0.002 |

**Example costs on the FREE plan:**

- 1,000 assets: $0.02 + 1,000 × $0.001 = **$1.02**
- 100 assets with keywords: $0.02 + 100 × $0.004 = **$0.42**
- 10,000 assets: $0.02 + 10,000 × $0.001 = **$10.02**

The keywords add-on is charged only for assets whose keywords were read. The KEYWORD_TRENDS and CONTRIBUTORS records and the contributor portfolio size cost nothing extra. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
  "searchQueries": ["coffee"],
  "maxResults": 100,
  "generativeAi": "exclude",
  "includeKeywords": true,
  "contributorPortfolioSize": true
}
```

A contributor's newest uploads, from a link:

```json
{
  "startUrls": [{ "url": "https://stock.adobe.com/contributor/203434592/chayathon2000?order=creation" }],
  "maxResults": 500
}
```

### Output

A real asset row (keywords shortened to 8; licence detail objects left out here for space):

```json
{
  "content_id": 94143804,
  "title": "cup of coffee latte in coffee shop",
  "content_type": "image/jpeg",
  "media_type_label": "Photo",
  "asset_type": "Image",
  "content_original_width": 4928,
  "content_original_height": 3280,
  "author": "chayathon2000",
  "creator_id": 203434592,
  "category": { "id": 230, "name": "Coffee" },
  "premium_level_id": 0,
  "is_premium": false,
  "is_free": false,
  "is_gentech": false,
  "is_firefly_generated": false,
  "extended_license_price": "US$79.99",
  "thumbnail_url": "https://t3.ftcdn.net/jpg/00/94/14/38/360_F_94143804_QFuKnDxb29Crj61iuBClT9wQPErPfGsw.jpg",
  "content_thumb_extra_large_url": "https://as1.ftcdn.net/v2/jpg/00/94/14/38/1000_F_94143804_QFuKnDxb29Crj61iuBClT9wQPErPfGsw.jpg",
  "comp_file_path": "https://stock.adobe.com/Download/Watermarked/94143804",
  "content_url": "https://stock.adobe.com/images/cup-of-coffee-latte-in-coffee-shop/94143804",
  "keywords": ["hot drink", "latte", "art", "cafes", "drink", "hot", "cup", "espresso"],
  "_meta": {
    "type": "asset",
    "search": "\"coffee\"",
    "searchKeyword": "coffee",
    "rank": 1,
    "page": 1,
    "totalResults": 8305067,
    "contributorUrl": "https://stock.adobe.com/contributor/203434592/chayathon2000",
    "contributorPortfolioSize": 14817,
    "similarSearchUrl": "https://stock.adobe.com/search?similar_content_id=94143804&search_type=find-similar",
    "detailStatus": "ok",
    "scrapedAt": "2026-12-11T17:10:37.786Z"
  }
}
```

The **KEYWORD_TRENDS** record of the same run (shortened):

```json
[{
  "search": "\"coffee\"",
  "keyword": "coffee",
  "totalResults": 8305067,
  "reachableResults": 10000,
  "facets": {
    "orientation": { "horizontal": 151699, "vertical": 25086, "square": 21396, "panoramic": 6551 },
    "stock_undiscovered": { "true": 48532 },
    "shot_angle": { "eye_level": 77479, "high_angle": 49393, "top_down": 23672 }
  },
  "delivered": {
    "delivered": 120,
    "mediaTypes": { "Photo": 103, "Vector": 14, "Illustration": 2, "3D": 1 },
    "generativeAiShare": 0,
    "premiumShare": 0.092,
    "topCategories": [{ "name": "Drinks", "count": 54 }, { "name": "Coffee", "count": 30 }],
    "topKeywords": [{ "name": "hot drink", "count": 117 }, { "name": "drink", "count": 106 }, { "name": "cup", "count": 89 }]
  }
}]
```

Rows are delivered page by page as Adobe Stock answers, so you see results from the first minute. Rows with `_meta.type` `guidance` or `error` explain an input problem or a search Adobe Stock did not answer; they are never charged.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Google Ads Scraper](https://apify.com/dz_omar/google-ads-scraper?fpr=smcx63)** | Google Ads Transparency Center ads by advertiser or domain: creatives, regions & impressions |
| **[Yandex Reverse Image Search](https://apify.com/dz_omar/yandex-reverse-image-search?fpr=smcx63)** | File Upload, OCR & All Regions |
| **[Bing Copilot AI Mode Scraper](https://apify.com/dz_omar/bing-copilot-ai-mode-scraper?fpr=smcx63)** | Answers & Citations |
| **[Bing Reverse Image Search](https://apify.com/dz_omar/bing-reverse-image-search?fpr=smcx63)** | Similar Images, Pages & OCR |
| **[Bing Images Scraper](https://apify.com/dz_omar/bing-images-scraper?fpr=smcx63)** | Filters & 1,000s of Images per Search |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Adobe Stock?

The Actor reads only public pages that any visitor sees without an account: search results, contributor pages and asset pages. It downloads no licensed files, only the public watermarked previews' links. Check Adobe's terms and your local law for your use case; this is not legal advice.

### Do I need an Adobe account or API key?

No. No login, no cookies and no API key are needed.

### Do you get download counts, views or upload dates for images?

Adobe Stock's public pages show no download or view counts, and no upload date for images. The Actor delivers what the site shows: upload dates for videos (and some templates), and the Downloads and Undiscovered sort orders to rank assets by popularity.

### How many assets can one search return?

Adobe Stock lists up to 10,000 assets per search (100 pages of 100). For more, split a topic into more specific terms or add filters (asset type, orientation, color...).

### Which filters can I use?

Every filter in the input mirrors the site's own: asset type, sort, price, generative AI, orientation, people, race / ethnicity, color, undiscovered, transparent and isolated. Any other filter of the site (copy space, usage rights, video length...) works through a pasted search link.

### What is in the KEYWORD_TRENDS and CONTRIBUTORS records?

KEYWORD_TRENDS has, per search, Adobe Stock's total, its facet counts (orientation, aspect ratio, shot size and angle, AI, undiscovered, video resolution and more), related searches when the site gives them, and the mix of the assets you collected with top categories and top keywords. CONTRIBUTORS has, per contributor, name, profile link, portfolio size (option), media mix and how many assets each search returned. Both are in the run's key-value store (Output tab).

### Can I use it through the API or on a schedule?

Yes. Every run can be started over the Apify API, scheduled, or connected to Make, Zapier, n8n, Google Sheets and webhooks.

### What happens if a run stops part-way?

Assets are charged and saved page by page, so everything collected before a stop stays in your dataset; a search Adobe Stock did not answer gets an uncharged error row saying so.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor of stock.adobe.com, no login, no cookies, no API key.
- **No licensed content**: no stock file is downloaded; only public metadata and preview links.
- **Rate limiting**: a bounded number of requests at a time, with a growing pause before every retry.
- **Data protection**: contributor names are the public credits Adobe Stock shows; no other personal information is collected.
- **Commercial use**: suitable for market research, keyword research and catalogue analysis.
- No affiliation with or endorsement by Adobe is implied.

---

*Adobe Stock Scraper — by FlowExtract API. Turn any website into structured data.*
