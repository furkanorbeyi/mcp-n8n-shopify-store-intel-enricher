# Shopify Store Intelligence, Installed Apps & Contact Enricher — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.allbirds.com` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.015` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/shopify-store-intel-enricher
- **Apify Actor ID:** `furkan_orbeyi/shopify-store-intel-enricher`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-shopify-store-intel-enricher": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/shopify-store-intel-enricher"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "domain": "https://www.allbirds.com",
  "isShopify": true,
  "storeTitle": "Allbirds: Comfortable, Sustainable Shoes & Apparel",
  "description": "Allbirds: The world’s most comfortable shoes, flats, and clothing made with natural materials like merino wool and eucalyptus. FREE shipping & returns.",
  "catalogSampleCount": 250,
  "avgPrice": 82.24,
  "minPrice": 12,
  "maxPrice": 145,
  "vendors": [
    "Allbirds"
  ],
  "productTypes": [
    "Shoes",
    "Apparel",
    "Socks",
    "Gift Cards"
  ],
  "detectedApps": [
    "Attentive SMS",
    "Google Analytics / GTM",
    "Microsoft Clarity"
  ],
  "appsCount": 3,
  "emails": [
    "help@allbirds.com"
  ],
  "socials": {
    "instagram": "https://www.instagram.com/allbirds",
    "tiktok": "https://www.tiktok.com/@weareallbirds",
    "facebook": "https://www.facebook.com/weareallbirds",
    "twitter": "https://twitter.com/allbirds",
    "youtube": "https://www.youtube.com/channel/UCnGErLCau5qNJ0Xwe6uEyTw"
  },
  "extractedAt": "2026-12-11T16:06:17.181Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~shopify-store-intel-enricher/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
