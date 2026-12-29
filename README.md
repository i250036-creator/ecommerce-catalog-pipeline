<img width="1918" height="904" alt="image" src="https://github.com/user-attachments/assets/7423ffca-9fdc-49fb-a3a2-937408e58ed5" />
<img width="1918" height="892" alt="image" src="https://github.com/user-attachments/assets/f24311fe-ec5c-4835-a5d3-07670b13fe1d" />
<img width="959" height="455" alt="image" src="https://github.com/user-attachments/assets/5911218b-6daf-4d20-8202-4e1ff27b71cf" />
# 🕷️ E-Commerce Catalog Data Pipeline

**Related case study** · [WooCommerce, QuickBooks and shipping sync](./case-studies/order-to-shipping.md)
[Python notebook](./catalog_pipeline.ipynb) · [n8n export](./catalog_pipeline.json)

A portfolio prototype for gathering product listings, normalizing fields and preparing a catalog update. The notebook uses a public demo storefront. The architecture below shows the intended hosted workflow.

> **Test in a sandbox.** The export references a `Change Detection` node that is absent from the JSON. It also includes a step that clears a catalog sheet. Keep writes disabled and use disposable sheets until the comparison stage and its outputs have been verified.

---

## 🎯 The Problem This Solves

E-commerce businesses with large product catalogs (hundreds or thousands of SKUs) face a recurring operational headache: **keeping their internal data in sync with their live storefront.** Product names need cleanup, categories need standardization, and someone needs to know the moment a product is added, removed, or repriced — without manually checking the website every day.

This pipeline automates the entire cycle: scrape the live catalog, clean and normalize it with AI, detect exactly what changed since the last run, and notify the team — all on a schedule or on-demand, with zero manual work.

---

## 🏗️ Target system architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GOOGLE CLOUD RUN                          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │   Python Scraper Service (Flask/FastAPI)              │    │
│  │   - Paginated catalog crawling                        │    │
│  │   - Extracts: name, price, images, SKU, category       │    │
│  │   - POSTs structured JSON to n8n webhook                │    │
│  └──────────────────────────────────────────────────────┘    │
└────────────────────────┬────────────────────────────────────┘
                          │ webhook POST
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                      N8N WORKFLOW                             │
│                                                                 │
│  [Webhook] → [Validate Input] ──true──→ [Split Products]      │
│        │                                       │               │
│      false                                     ▼               │
│        │                              [GPT-4o Normalize Name]  │
│        ▼                                       │               │
│  [Respond 400]                                 ▼               │
│                                       [Format Normalized Item]  │
│                                                 │               │
│                                                 ▼               │
│                                         [Merge Results]         │
│                                                 │               │
│                          ┌──────────────────────┤               │
│                          ▼                      ▼               │
│              [Get Previous Catalog]   [Current Catalog Data]    │
│                          └──────────┬───────────┘               │
│                                     ▼                            │
│                          [Change Detection Engine]               │
│                          - New products                          │
│                          - Removed products                      │
│                          - Price/field updates                   │
│                                     │                             │
│              ┌──────────────────────┼──────────────────────┐     │
│              ▼                      ▼                      ▼     │
│      [Clear Old Catalog]   [Write Change Log]    [Write Current  │
│      [Write New Catalog]                          Catalog]       │
│              └──────────────────────┼──────────────────────┘     │
│                                     ▼                             │
│                        [Slack — Notify Pipeline Complete]         │
│                                     │                             │
│                                     ▼                             │
│                          [Respond 200 OK]                         │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Tech Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| **Scraping** | Python + Requests/BeautifulSoup | Crawls paginated product catalog |
| **Deployment** | Google Cloud Run | Serverless, scalable scraper hosting |
| **Orchestration** | n8n | Connects every step of the pipeline |
| **AI Processing** | GPT-4o | Normalizes product names, standardizes categories, generates summaries |
| **Storage** | Google Sheets | Acts as lightweight database for current catalog + change log |
| **Notifications** | Slack | Real-time pipeline completion + change alerts |
| **Trigger** | Webhook | Connects scraper output directly into n8n |

---

## 📋 Pipeline Stage Breakdown

### Stage 1 — Cloud Run Scraper Service
The [notebook](./catalog_pipeline.ipynb) provides the Python example. The proposed hosted version would use a Cloud Run service that:
- Crawls the target catalog with full pagination support
- Extracts structured fields per product: `product_id`, `name`, `price`, `price_numeric`, `image_url`, `availability`, `rating`, `category`, `scraped_at`
- Sends the complete batch as JSON to the n8n webhook endpoint
- Designed to be re-triggered on demand or on a schedule (Cloud Scheduler compatible)

### Stage 2 — Webhook Intake & Validation
n8n receives the scraped payload via webhook, validates that the `products` array is present and non-empty, and routes invalid payloads to a structured `400` error response.

### Stage 3 — AI Normalization (GPT-4o)
Each product is processed individually through GPT-4o with a strict system prompt that returns only structured JSON:
```json
{
  "normalized_name": "<clean, properly capitalized product name>",
  "category_standardized": "<standardized category name>",
  "description_summary": "<one sentence summary>"
}
```
This step cleans up inconsistent naming conventions and produces standardized categories — critical when source data comes from inconsistent or multi-language listings.

### Stage 4 — Item Reconstruction & Merge
Each normalized result is paired back to its original scraped product (using n8n's `itemMatching` for reliable lineage tracking — not fragile index-based matching), then all items are merged into a single structured catalog array.

### Stage 5 — Change Detection Engine (design only)
The core intelligence of the pipeline. A custom JavaScript function compares the current scrape against the previously stored catalog (pulled from Google Sheets) and classifies every product into:
- **New** — present now, absent before
- **Removed** — present before, absent now
- **Updated** — price or key fields changed
- **Unchanged** — no action needed

### Stage 6 — Sync & Logging
- Clears and rewrites the "current catalog" sheet with fresh data
- Appends a permanent audit trail to a "change log" sheet (every new/removed/updated event, timestamped)

### Stage 7 — Notification
Posts a summary to Slack: total products processed, count of new/removed/updated items, and pipeline run timestamp — so the team always knows the catalog state without checking manually.

---

## 🔍 Change Detection Logic (Sample)

```javascript
const previousIds = new Set(previousProducts.map(p => p.product_id));
const currentIds = new Set(currentProducts.map(p => p.product_id));

const newProducts = currentProducts.filter(p => !previousIds.has(p.product_id));
const removedProducts = previousProducts.filter(p => !currentIds.has(p.product_id));
const updatedProducts = currentProducts.filter(p => {
  const old = previousProducts.find(op => op.product_id === p.product_id);
  return old && parseFloat(old.price_numeric) !== parseFloat(p.price_numeric);
});
```

This produces a clean diff object every single run — no duplicate entries, no stale data, no manual comparison needed.

---

## 🧪 Testing

### Sample Webhook Payload
```bash
curl -X POST https://your-n8n.com/webhook-test/catalog-pipeline \
  -H "Content-Type: application/json" \
  -d '{
    "products": [
      {
        "product_id": "BOOK-1-001",
        "name": "A Light in the Attic",
        "price": "£51.77",
        "price_numeric": 51.77,
        "image_url": "https://example.com/image.jpg",
        "availability": "In stock",
        "rating": "Three",
        "category": "Books",
        "scraped_at": "2026-06-30T06:48:56Z"
      }
    ],
    "total_count": 1,
    "scrape_timestamp": "2026-06-30T08:14:22Z"
  }'
```

**Expected Response:**
```json
{ "status": "success", "message": "Catalog pipeline processed" }
```

**Test dataset used:** [books.toscrape.com](https://books.toscrape.com) — a public scraping sandbox, used here to demonstrate the pipeline end-to-end without exposing any real business data.

---

## 🔐 Credentials Required

| Service | Purpose |
|---------|---------|
| Google Cloud Run | Hosts the Python scraper service |
| OpenAI API Key | GPT-4o normalization step |
| Google Sheets OAuth2 | Catalog storage + change log |
| Slack OAuth2 | Pipeline completion notifications |

---

## Review the example safely

1. Open [catalog_pipeline.ipynb](./catalog_pipeline.ipynb) and review the sample data and webhook destination before running cells. The repository contains a notebook, not a deployable Cloud Run service.
2. Download [catalog_pipeline.json](./catalog_pipeline.json) and import it into an inactive n8n workflow. Use test credentials and a private notification channel.
3. Inspect the product list and normalization output before enabling spreadsheet writes. The comparison code above illustrates the intended logic. Connect a comparison stage and verify its `full_catalog` output before `Split For Sheets Write`.
4. In disposable sheets, test a new item, a price change, a removal and an unchanged product. Confirm the final catalog and change log against a saved copy of the input. Keep the original catalog intact until the replacement is validated.

## Related projects

- [Lead qualification with HubSpot](https://github.com/i250036-creator/ai-sales-lead-automation)
- [Post-call automation with Twilio](https://github.com/i250036-creator/ai-voice-receptionist)

---

**[Abdullah Feroz](https://github.com/i250036-creator)** · [Portfolio](https://abdullah-feroz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/abdullah-feroz-465126379/) · [Upwork](https://www.upwork.com/freelancers/~01df000fe1bec0fc1f)
