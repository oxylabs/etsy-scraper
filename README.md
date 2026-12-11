# Etsy Scraper

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/etsy-scraper/main/22-Etsy-scraper.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Etsy Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/etsy?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877) is a dedicated endpoint for collecting public Etsy data, reached through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877). This brief guide explains how the Etsy Scraper works and provides code examples you can run.

- [What does an Etsy scraper do?](#what-does-an-etsy-scraper-do)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What does an Etsy scraper do?

An Etsy scraper collects publicly available data from Etsy pages so you don't gather it by
hand. Give it a URL and it returns listing titles, prices, shop names, reviews and tags as HTML, parsed JSON or Markdown.

Etsy serves much of its content through JavaScript and blocks plain HTTP clients that request too
many pages, so a simple script stops working quickly. Oxylabs runs each request through a
residential proxy, renders the page and retries on failure, so you get the page content instead of
a block page. You send a URL for any shop, category and listing pages; the API returns the result.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877) instead.

### How it works

You can get Etsy results by providing your own URLs to our service. We can return the HTML for any Etsy page you like. Additionally, we can deliver structured (parsed) JSON output or Markdown format results for Etsy product pages.

#### Python code example

The example below illustrates how you can get a parsed Etsy product page result.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.etsy.com/listing/524233279/tiny-silver-forget-me-not-earrings',
    'geo_location': 'United States',
    'parse': True,
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```

Find code examples for other programming languages [**here**](https://github.com/oxylabs/etsy-scraper/tree/main/code%20examples)

#### Output Example
```json
{
    "results": [
        {
            "content": {
                "url": "https://www.etsy.com/listing/524233279/tiny-silver-forget-me-not-earrings?click_key=dee3e777ad5cc36010f708a8991825c7d84649b8:524233279&click_sum=2cca2059&ref=hp_rv-3&sts=1",
                "price": 29.48,
                "title": "Tiny silver Forget me Not earrings. Dainty sterling threader earrings with light blue enameled blossom. Threader Stud earring for her.",
                "images": [
                    "https://i.etsystatic.com/6401969/r/il/b84458/1226050351/il_75x75.1226050351_kvdw.jpg",
                    "https://i.etsystatic.com/6401969/c/1066/847/58/71/il/064963/1226057237/il_75x75.1226057237_q5jf.jpg",
                    "https://i.etsystatic.com/6401969/r/il/d68e0d/1226050373/il_75x75.1226050373_6u24.jpg",
                    "https://i.etsystatic.com/6401969/r/il/b71cfc/1226050549/il_75x75.1226050549_29un.jpg",
                    "https://i.etsystatic.com/6401969/r/il/fe8682/1178831922/il_75x75.1178831922_k9ny.jpg"
                ],
                "seller": {
                    "url": "https://www.etsy.com/shop/VillaSorgenfrei?ref=simple-shop-header-name&listing_id=524233279",
                    "title": "VillaSorgenfrei",
                    "rating": 4.8636,
                    "star_seller": true,
                    "reviews_count": 34115
                },
                "reviews": {
                    "count": 258
                },
                "currency": "USD",
                "shipping": {
                    "from": "Germany"
                },
                "categories": [
                    {
                        "title": "All categories"
                    },
                    {
                        "title": "Jewelry"
                    },
                    {
                        "title": "Earrings"
                    },
                    {
                        "title": "Stud Earrings"
                    }
                ],
                "product_id": "524233279",
                "stock_status": "Low in stock",
                "variation_count": 1,
                "parse_status_code": 12000
            },
            "created_at": "2022-11-17 14:45:28",
            "updated_at": "2022-11-17 14:45:33",
            "page": 1,
            "url": "https://www.etsy.com/listing/524233279/tiny-silver-forget-me-not-earrings?click_key=dee3e777ad5cc36010f708a8991825c7d84649b8:524233279&click_sum=2cca2059&ref=hp_rv-3&sts=1",
            "job_id": "6999019685052180481",
            "status_code": 200,
            "parser_type": "etsy_product"
        }
    ]
}
```

With our Etsy Scraper, you can effortlessly extract public data from any Etsy web page. Collect the required product information, such as price, reviews, or descriptions, to analyze the market and stay ahead of your competitors. If you have any questions, contact our support team via live chat or email us at support@oxylabs.io.

Also, check this tutorial on [pypi](https://pypi.org/project/etsy-scraper-api/)

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price monitoring | Current prices and discounts on the listings you track |
| Competitor research | What rival sellers list, at what price, and how often it changes |
| Product and market research | Which products appear for a search term, and in what order |
| Catalogue enrichment | Titles, images, descriptions and attributes for your own catalogue |
| Review and rating analysis | Ratings and review volume as signals of demand and quality |
| Trend spotting | New arrivals and category movement over time |

## Why choose Oxylabs?

- **Gets through anti-bot defenses:** Etsy pages come back as content instead of a block page.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Reliable success rates:** built to keep working as the target site's markup and anti-bot defenses change.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is it legal to scrape Etsy?

Scraping publicly available data is generally allowed, but it depends on your jurisdiction, the data
you collect and how you use it. Respect the site's terms, avoid personal data and get legal advice
for your specific project.

### What output formats can I get?

HTML, parsed JSON or Markdown. Markdown is the most convenient when the result goes into an LLM
prompt or a knowledge base.

### Can I get results for a specific country?

Yes. Set `geo_location` in the payload and the request is made from that country, so prices,
currency and availability match what a local shopper sees.

### Do I have to handle CAPTCHAs, proxies or retries?

No. Proxy rotation, CAPTCHA handling, JavaScript rendering and retries are part of the API. You send
a URL and get the result back.

### How many pages can I request at once?

The API is built for scale and the limit depends on your plan — see
[pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877). Requests run in parallel, and you are charged for
successful results.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877) — all parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877)

Other e-commerce scraping repositories: [Amazon Scraper](https://github.com/oxylabs/amazon-scraper), [eBay Scraper](https://github.com/oxylabs/ebay-scraper), [Etsy Scraper](https://github.com/oxylabs/etsy-scraper), [Shein Scraper](https://github.com/oxylabs/shein-scraper), [Walmart Scraper](https://github.com/oxylabs/walmart-scraper), [AliExpress Scraper](https://github.com/oxylabs/aliexpress-scraper), [Zara Scraper](https://github.com/oxylabs/zara-scraper)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=etsy-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
