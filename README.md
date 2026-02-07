# GlobalSources Products Scraper

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-blue)](https://apify.com/devcake/globalsources-products-scraper)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-blue)](https://www.python.org/)
[![B2B Scraping](https://img.shields.io/badge/purpose-b2b--scraping-orange)](#)

**Find profitable, low-MOQ products from verified manufacturers on GlobalSources.com.** Filter by MOQ, price, lead time & supplier verification to identify winning products for dropshipping and Amazon FBA.

---

## What is GlobalSources Products Scraper?

**GlobalSources Products Scraper** is a specialized tool for extracting **product data from GlobalSources.com**, the world's leading B2B platform with 10M+ verified suppliers. Stop wasting hours on manual supplier research - this high-speed scraper finds profitable products with verified suppliers, low MOQ options, and fast lead times perfect for dropshipping and Amazon FBA. Extract pricing, MOQ, lead times, and supplier verification data.

## Why Use GlobalSources Products Scraper?

### Business Use Cases:
- **New Dropshippers** - Testing products with MOQ ≤ 50
- **Amazon FBA Sellers** - Needing suppliers with lead times < 30 days
- **Private Label Brands** - Searching for manufacturers (not traders)
- **Product Researchers** - Validating supplier claims before ordering samples
- **Profit Hunters** - Calculating real landed costs before committing

This scraper extracts the EXACT data points you need:

| Your Need | What We Extract | Why It Matters |
|-----------|----------------|----------------|
| **Low MOQ** | `min_order` field | Find suppliers with MOQ as low as 1 |
| **Fast Shipping** | `lead_time_days` | Identify suppliers with fast fulfillment |
| **Verified Suppliers** | `verification_level` | Choose trustworthy suppliers (6-level system) |
| **Profit Calculations** | `price`, `fob_min` - `fob_max` | Get base product pricing |
| **Private Label Ready** | Supplier business types | Find manufacturers for custom branding |

## How to Find Winning Products

1. **Open the [GlobalSources Products Scraper on Apify](https://apify.com/devcake/globalsources-products-scraper)**
2. **Enter search keywords** (e.g., "wireless headphones", "phone case")
3. **Set filters** (optional) - Business type, location, verification level, MOQ, lead time
4. **Set max pages** (default: 2, 80 products/page)
5. **Click "Start"** and download your data

**Pro Tip**: Filter by business types "Manufacturer" and "Exporter" to find direct sources, and use verification level 3+ for reliable suppliers.

## Features

- **Product Fields** - Product ID, name, URL, image, price range, MOQ, lead time, FOB port, model number
- **Supplier Fields** - Name, location, verification level, business type, certifications, years on platform
- **Verification Flags** - `verified_manufacturer` (vmFlag), `verified_supplier` (vsFlag), `assessed_company` (acFlag)
- **Filter Options** - Filter by business type, location, MOQ, lead time, verification level, FOB price

## Pricing

**Pay-per-event pricing** for maximum cost efficiency:

| Event | Price |
|-------|-------|
| **Actor Start** | $0.01 |
| **Per Supplier** | $0.005 |

### Cost Examples
- Extract 100 suppliers: $0.51
- Extract 500 suppliers: $2.51
- Extract 1,000 suppliers: $5.01

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `keywords` | array | ✅ Yes | Product keywords to search |
| `businessTypes` | array | No | Filter by supplier type (Manufacturer, Exporter, etc.) |
| `supplierLocations` | array | No | Filter by location (China, Hong Kong, etc.) |
| `verifiedManufacturerOnly` | boolean | No | Only verified manufacturers |
| `minMoq` | integer | No | Minimum order quantity filter |
| `maxLeadTime` | integer | No | Max production lead time (days) |
| `minVerificationLevel` | integer | No | Min verification (0-6, 3+ recommended) |
| `fobPriceMin` | number | No | Minimum FOB price in USD |
| `fobPriceMax` | number | No | Maximum FOB price in USD |
| `maxPagesPerKeyword` | integer | No | Pages per keyword (80 products/page, default: 2) |
| `proxyConfiguration` | object | No | Proxy configuration (Apify Proxy recommended) |

### Input Examples

**Find Chinese Manufacturers:**
```json
{
  "keywords": ["electronics"],
  "businessTypes": ["Manufacturer"],
  "supplierLocations": ["China"],
  "minMoq": 500
}
```

**Find Verified Exporters with Fast Production:**
```json
{
  "keywords": ["wireless headphones"],
  "businessTypes": ["Exporter"],
  "supplierLocations": ["China"],
  "verifiedManufacturerOnly": true,
  "maxLeadTime": 21
}
```

## Output Example

```json
{
  "product_id": "1234567890",
  "product_name": "Wireless Bluetooth Headphones",
  "product_url": "https://www.globalsources.com/...",
  "image_url": "https://p.globalsources.com/...",
  "price": "US $28.50 - 29.50",
  "min_order": "500 Units",
  "lead_time_days": 25,
  "fob_port": "Shenzhen",
  "model_number": "BT-500",
  "supplier": {
    "name": "Shenzhen Tech Co., Ltd",
    "location": "China",
    "verification_level": 5,
    "business_type": ["Manufacturer", "Exporter"],
    "certifications": "ISO 9001:2015",
    "years_on_platform": "8"
  },
  "verification_flags": {
    "verified_manufacturer": true,
    "verified_supplier": true,
    "assessed_company": false
  }
}
```

## Related Actors

| Actor | Description | Pricing |
|-------|-------------|---------|
| [Alibaba Products Scraper](https://github.com/devcake/alibaba-products-scraper) | Find profitable products with low MOQ | $0.005/supplier |
| [Alibaba Supplier Scraper](https://github.com/devcake/alibaba-supplier-scraper) | Find verified suppliers & manufacturers | $0.005/supplier |
| [GlobalSources Supplier Scraper](https://github.com/devcake/globalsources-supplier-scraper) | 6-level verification data | $0.005/supplier |
| [1688.com Products Scraper](https://github.com/devcake/1688-com-products-scraper) | Find profitable products with low MOQ | $0.005/supplier |
[ [1688.com Supplier Scraper](https://github.com/devcake/devcake/1688-com-supplier-scraper) | Find verified suppliers | $0.005/supplier |

## FAQ

### What is lead time and why is it important?
Lead time is the time from order placement to shipment. This is crucial for inventory planning and ensuring products arrive when needed.

### How is GlobalSources different from Alibaba?
GlobalSources focuses on verified suppliers and export-ready products. Products listed are typically from established exporters rather than small manufacturers.

### What is FOB price?
FOB (Free On Board) price includes the cost of goods and transportation to the port of shipment. It's a standard pricing term in international trade.

### What is 6-level verification?
GlobalSources uses a 1-6 verification system. Level 6 is the highest (comprehensive on-site inspection), while level 0 includes all suppliers.

### Can I get product images?
Yes! The scraper extracts high-quality product image URLs for each product.

## Get it on Apify

[![Run on Apify](https://img.shields.io/badge/Run_on-Apify-informational?style=for-the-badge&logo=apify)](https://apify.com/devcake/globalsources-products-scraper)

**Start finding winning products in minutes!**

---

## Also by @devcake

Check out my other scraping tools:

### Pinterest Suite
- [Pinterest Search Scraper](https://github.com/devcake/pinterest-search-scraper) - Search Pinterest by keywords
- [Pinterest Board Scraper](https://github.com/devcake/pinterest-board-scraper) - Download complete boards
- [Pinterest Profile Scraper](https://github.com/devcake/pinterest-profile-scraper) - Extract user profiles with emails
- [Pinterest Pin Scraper](https://github.com/devcake/pinterest-pin-scraper) - Scrape pins with product data

### Other Tools
- [AlternativeTo Data Scraper](https://github.com/devcake/alternativeto-data-scraper) - Extract software alternatives with license filters

---

**License**: MIT | **Author**: [@devcake](https://apify.com/u/devcake)

[![GitHub stars](https://img.shields.io/github/stars/devcake/globalsources-products-scraper?style=social)](https://github.com/devcake/globalsources-products-scraper)
