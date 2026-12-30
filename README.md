<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniqlo-scraper"><img src="images/banner.png" alt="Uniqlo Scraper API by Piloterr – scrape Uniqlo data as JSON" width="100%"></a>
</p>

# Uniqlo Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Uniqlo Scraper API** lets you extract public data from Uniqlo as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Uniqlo Product API** — Read one Uniqlo product from the UK or French store: price, sale price, colors, sizes, rating, composition and care.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Uniqlo Product API](#uniqlo-product-api) | `/v2/uniqlo/product` | 100 | Read one Uniqlo product from the UK or French store |

## Table of contents

- [How it works](#how-it-works)
- [Uniqlo Product API](#uniqlo-product-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Uniqlo Product API

Read one Uniqlo product from the UK or French store: price, sale price, colors, sizes, rating, composition and care.

`GET | POST https://api.piloterr.com/v2/uniqlo/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product id with its three digit suffix, such as E494543-000, or a uniqlo.com product URL. |
| `country` | string | — | UK or FR. A URL on /uk/ or /fr/ selects the market itself. |
| `return_page_source` | boolean | — | Return the raw JSON text of the Uniqlo product service in result instead of the parsed product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/uniqlo/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.uniqlo.com/uk/en/products/E465185-000/00",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type UniqloProduct = {
  id?: string;
  url?: string;
  care?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  sizes?: string[];
  colors?: {
    code?: string;
    name?: string;
    image?: string;
  }[];
  gender?: string;
  rating?: number;
  country?: string;
  currency?: string;
  composition?: string;
  description?: string;
  promo_price?: number;
  rating_count?: number;
  price_display?: string;
  promo_price_display?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.uniqlo.com/uk/en/products/E465185-000/00",
});

const response = await fetch(`https://api.piloterr.com/v2/uniqlo/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as UniqloProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/uniqlo/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.uniqlo.com/uk/en/products/E465185-000/00"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "E465185-000",
  "url": "https://www.uniqlo.com/uk/en/products/E465185-000/00",
  "care": "Machine wash up to 40 degrees, gentle cycle, Dry Clean, Not suitable for tumble-drying.",
  "name": "AIRism Cotton Oversized Crew Neck T-Shirt",
  "brand": "Uniqlo",
  "image": "https://image.uniqlo.com/UQ/ST3/gb/imagesgoods/465185/item/gbgoods_66_465185_3x4.jpg",
  "price": 19.9,
  "sizes": [
    "XS",
    "S"
  ],
  "colors": [
    {
      "code": "66",
      "name": "BLUE",
      "image": "https://image.uniqlo.com/UQ/ST3/gb/imagesgoods/465185/item/gbgoods_66_465185_3x4.jpg"
    },
    {
      "code": "00",
      "name": "WHITE",
      "image": "https://image.uniqlo.com/UQ/ST3/gb/imagesgoods/465185/item/gbgoods_00_465185_3x4.jpg"
    }
  ],
  "gender": "unisex",
  "rating": 4.8,
  "country": "UK",
  "currency": "GBP",
  "composition": "53% Cotton, 30% Polyester - Recycled Fiber, 17% Elastomultiester",
  "description": "- Relaxed design with half-length sleeves, dropped shoulders, and an oversized cut.",
  "promo_price": null,
  "rating_count": 6885,
  "price_display": "£19.90",
  "promo_price_display": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Product id. |
| `url` | string | Product page address. |
| `care` | string | Washing instructions. |
| `name` | string | Product name in the language of the store. |
| `brand` | string | Always Uniqlo. |
| `image` | string | Picture of the first color. |
| `price` | number | Base price. |
| `sizes` | string[] | Size labels. |
| `colors[]` | object[] | Colors with code, name and image. |
| `colors[].code` | string |  |
| `colors[].name` | string |  |
| `colors[].image` | string |  |
| `gender` | string | Gender category given by the store. |
| `rating` | number | Average customer rating. |
| `country` | string | Store read: UK or FR. |
| `currency` | string | Currency code, GBP or EUR. |
| `composition` | string | Materials. |
| `description` | string | Long description without HTML, or null. |
| `promo_price` | number | Reduced price lower than the base price, or null. |
| `rating_count` | integer | Number of ratings. |
| `price_display` | string | Base price with its currency sign. |
| `promo_price_display` | null | Reduced price with its currency sign, or null. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product |
|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) |
| PHP | [`product`](examples/php/product.php) |
| C# | [`product`](examples/csharp/Product.cs) |
| Go | [`product`](examples/go/product.go) |
| Java | [`product`](examples/java/ProductExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Uniqlo plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Uniqlo?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/uniqlo/product` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper) for plans.

### What data does the Uniqlo API return?

Each endpoint returns structured JSON: **Uniqlo Product** — `id`, `url`, `care`, `name`, `brand`, `image`.

### Can I target a specific country or language?

Yes, use `country` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniqlo-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniqlo-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniqlo-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Uniqlo is a trademark of its respective owner. This repository is not affiliated with or endorsed by Uniqlo. Examples are released under the MIT license.</sub>
