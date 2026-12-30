<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=dlgamer-scraper"><img src="images/banner.png" alt="DLGamer Scraper API by Piloterr – scrape DLGamer data as JSON" width="100%"></a>
</p>

# DLGamer Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr DLGamer Scraper API** lets you extract public data from DLGamer as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **DLGamer Product API** — Get a DLGamer product from its SKU or URL: name, price, currency, stock status, publisher, platforms, release date and images.
- **DLGamer Search API** — Search DLGamer by keyword or marketplace URL and get game titles, prices, stock status, cover images, product links and pagination.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [DLGamer Product API](#dlgamer-product-api) | `/v2/dlgamer/product` | 100 | Get a DLGamer product from its SKU or URL |
| [DLGamer Search API](#dlgamer-search-api) | `/v2/dlgamer/search` | 100 | Search DLGamer by keyword or marketplace URL and get game titles, prices, stock status, cover images, product links and pagination. |

## Table of contents

- [How it works](#how-it-works)
- [DLGamer Product API](#dlgamer-product-api)
- [DLGamer Search API](#dlgamer-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## DLGamer Product API

Get a DLGamer product from its SKU or URL: name, price, currency, stock status, publisher, platforms, release date and images.

`GET | POST https://api.piloterr.com/v2/dlgamer/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | DLGamer SKU or product URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/dlgamer/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "DL6947",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DlgamerProduct = {
  id?: string;
  dlc?: boolean;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  images?: string[];
  license?: unknown;
  currency?: string;
  in_stock?: boolean;
  platforms?: string[];
  description?: string;
  release_date?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "DL6947",
});

const response = await fetch(`https://api.piloterr.com/v2/dlgamer/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DlgamerProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/dlgamer/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "DL6947"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "DL6947",
  "dlc": false,
  "url": "https://www.dlgamer.com/en/product/DL6947",
  "name": "Resident Evil",
  "brand": "Microsoft",
  "image": "https://medias.cld.eu/a/2/3/e/a23ede581ebf6403f645ab72a21d6145bd8ed9e0_portrait_51960.jpg",
  "price": 19.99,
  "images": [
    "https://medias.cld.eu/a/2/3/e/a23ede581ebf6403f645ab72a21d6145bd8ed9e0_portrait_51960.jpg"
  ],
  "license": null,
  "currency": "EUR",
  "in_stock": false,
  "platforms": [
    "Xbox ONE"
  ],
  "description": "If you thought the remake looked good, wait until you see the HD version! This is the game that defined the survival-horror genre and lau…",
  "release_date": "2015-06-05",
  "price_display": "19.99€"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | SKU of the product. |
| `dlc` | boolean | True for downloadable content, or null when not listed. |
| `url` | string | URL of the product page. |
| `name` | string | Product name. |
| `brand` | string | Publisher or brand, or null. |
| `image` | string | Main image URL, or null. |
| `price` | number | Price shown on the page. |
| `images` | string[] | Up to 8 image URLs. |
| `license` | null | Licence information, or null. |
| `currency` | string | ISO currency code. |
| `in_stock` | boolean | Availability declared by the page, or null. |
| `platforms` | string[] | Platforms shown on the page. |
| `description` | string | Product description, or null. |
| `release_date` | string | Release date as YYYY-MM-DD, or null. |
| `price_display` | string | Price text with its symbol. |

## DLGamer Search API

Search DLGamer by keyword or marketplace URL and get game titles, prices, stock status, cover images, product links and pagination.

`GET | POST https://api.piloterr.com/v2/dlgamer/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a DLGamer marketplace URL. |
| `page` | number | — | Page number, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/dlgamer/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "resident evil",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DlgamerSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    in_stock?: boolean;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "resident evil",
});

const response = await fetch(`https://api.piloterr.com/v2/dlgamer/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DlgamerSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/dlgamer/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "resident evil"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "DL1265",
      "url": "https://www.dlgamer.com/en/product/DL1265/capcom-co-ltd-resident-evil-4-2005",
      "name": "resident evil 4 (2005)",
      "image": "https://medias.cld.eu/cdn-cgi/image/format=webp,width=200,height=300,quality=75,fit=pad,background=%23121212/9/0/d/e/90deb0a3b65b4bbfbb57…",
      "price": 19.99,
      "in_stock": false,
      "price_display": "€19.99"
    },
    {
      "id": "DL6947",
      "url": "https://www.dlgamer.com/en/product/DL6947/microsoft-resident-evil",
      "name": "Resident Evil",
      "image": "https://medias.cld.eu/cdn-cgi/image/format=webp,width=200,height=300,quality=75,fit=pad,background=%23121212/a/2/3/e/a23ede581ebf6403f645…",
      "price": 19.99,
      "in_stock": false,
      "price_display": "€19.99"
    }
  ],
  "pagination": {
    "next": "https://www.dlgamer.com/en/marketplace?q=resident+evil&page=2",
    "page": 1,
    "per_page": 32,
    "total_pages": 2,
    "total_results": 49
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Items of the page: id (SKU), name, url, price, price_display, image and in_stock. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].in_stock` | boolean |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the next page or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — DLGamer plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape DLGamer?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/dlgamer/product` **100**, `/v2/dlgamer/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper) for plans.

### What data does the DLGamer API return?

Each endpoint returns structured JSON: **DLGamer Product** — `id`, `dlc`, `url`, `name`, `brand`, `image`; **DLGamer Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate DLGamer results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=dlgamer-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=dlgamer-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=dlgamer-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>DLGamer is a trademark of its respective owner. This repository is not affiliated with or endorsed by DLGamer. Examples are released under the MIT license.</sub>
