[Homegate Agency Scraper](https://apify.com/ducto/homegate-agency-scraper?fpr=data)

# 🏢 Homegate Agency & Realtor Leads Scraper (B2B)

Extract high-value B2B real estate leads directly from **Homegate.ch**.

While other scrapers only extract property listings, this Actor focuses entirely on **Real Estate Agencies and their staff**. It extracts the full agency directory, deep profile details (contact info, address), and lists every individual realtor (agent) working for them, including their direct email addresses and phone numbers.

Like our Property Scraper, this Actor utilizes **Direct API Extraction** for massive concurrency and speed, bypassing any browser automation overhead.

---

## ✨ Key Features

- **⚡ Blazing Fast B2B Lead Gen:** Extract hundreds of Swiss real estate agencies and their entire staff directory in seconds.
- **✉️ Direct Contact Extraction:** Retrieves master agency emails, primary phone numbers, and exact street addresses.
- **👔 Individual Staff / Realtor Data:** (Optional) Recursively fetches the individual staff directory for each agency, returning the names, job titles, direct emails, and mobile phones for individual brokers!
- **🎯 Smart Location Resolution:** Target specific cities, cantons, or zip codes (e.g., "Zurich", "Vaud", "8001") and the engine handles the internal mapping.
- **🏢 Direct Competitor Lookup:** If you already know the internal ID of a competitor (e.g., `schremzh`), you can bypass the location search and extract their profile directly.

> 💡 **Predictable, Flat-Rate Pricing**
> We charge a flat rate of **$4.00 per 1,000 Agencies**. Unlike other tools, we do **not** charge you extra for deep scraping. You get the agency's portfolio metrics, the master contact details, AND the individual realtors' direct emails and phone numbers all included in that single flat price!

---

## 🛠️ How to Use

1. **Set Locations:** Enter the areas you want to find agencies in (e.g., `Zurich`, `Geneva`).
2. **Toggle Deep Data:**

- `Extract Detailed Agency Profile` (Enabled by default): Fetches the agency's primary contact info (Email, Phone, Website).
- `Extract Individual Agents` (Enabled by default): Fetches the contact info for individual realtors.
3. **Run!**

## 📦 Output Data Structure

The scraper outputs rich, deeply merged JSON records. Each record represents a single Real Estate Agency and contains an array of their staff.

### Sample JSON Output:

```
{
  "agencyId": "w002",
  "agencyName": "Wincasa AG",
  "profilePage": "https://www.homegate.ch/agency/wincasa",
  "logoUrl": "https://media2.homegate.ch/...",
  "propertiesForRent": 145,
  "propertiesForBuy": 12,
  "isPremiumAgency": true,
  "services": ["Vermietung", "Bewirtschaftung"],
  "primaryEmail": "info@wincasa.ch",
  "primaryPhone": "+41 58 456 77 77",
  "primaryWebsite": "http://www.wincasa.ch",
  "street": "Grüzefeldstrasse 41",
  "postalCode": "8404",
  "city": "Winterthur",
  "country": "CH",
  "staff": [
    {
      "name": "Maria Muster",
      "jobTitle": "Immobilienbewirtschafterin",
      "email": "maria.muster@wincasa.ch",
      "phone": "+41 58 456 77 12",
      "mobile": null,
      "isPublic": true
    },
    {
      "name": "Lukas Huber",
      "jobTitle": "Broker",
      "email": "lukas.huber@wincasa.ch",
      "phone": "+41 58 456 77 15",
      "mobile": "+41 79 123 45 67",
      "isPublic": true
    }
  ],
  "scrapedAt": "2026-03-12T14:30:00Z"
}
```

---

## ⚙️ Proxy Configuration & Stability

Just like the Property Scraper, we **highly recommend** using **Apify Residential Proxies** pointing to Switzerland (`CH`) to avoid any errors or blocks from Homegate's API Gateway.

---

## 🏠 Looking for Property Listings?

If you are looking to scrape individual properties (apartments, houses, offices) for rent or sale instead of B2B agencies, use our companion Actor: **[Homegate Property Scraper](https://apify.com/ducto/homegate-property-scraper)** *(Link coming soon)*.