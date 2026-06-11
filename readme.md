# AIO / GEO Implementation Guide — arogyamshop.com
# Arogyam's Allergy Rakshak Private Limited
# Prepared: June 2026

---

## Files in This Package

| File | Type | Deploy Where |
|---|---|---|
| robots.txt | Replace existing | Shopify Admin → Online Store → Preferences → robots.txt |
| llms.txt | New upload | Shopify Admin → Content → Files → then URL Redirect |
| llms-full.txt | New upload | Shopify Admin → Content → Files → then URL Redirect |
| humans.txt | New upload | Shopify Admin → Content → Files → then URL Redirect |
| schema-organization.json-ld.html | Inject into theme | theme.liquid → inside <head> |
| schema-product-allergy-rakshak.json-ld.html | Inject into theme | product.liquid → inside <head>, conditionally |
| schema-faqpage.json-ld.html | Inject into theme | about-us page template or homepage |

---

## Step 1 — robots.txt (Replace Existing)

Shopify allows robots.txt editing since 2021.

1. Go to: **Online Store → Themes → Edit code**
2. Find `config/robots.txt.liquid`
3. Replace entire contents with the content from `robots.txt` in this package
4. Save

> Important: Shopify's default robots.txt blocks many paths. Our version opens /products/ and /collections/ to AI crawlers while keeping /cart, /checkout, /account blocked.

---

## Step 2 — llms.txt, llms-full.txt, humans.txt

Shopify does not allow arbitrary files at the domain root. Use the redirect method:

### 2a. Upload files

1. Go to: **Content → Files**
2. Upload `llms.txt` → Copy the CDN URL Shopify gives you
3. Upload `llms-full.txt` → Copy its CDN URL
4. Upload `humans.txt` → Copy its CDN URL

### 2b. Create URL Redirects

1. Go to: **Online Store → Navigation → URL Redirects**
2. Create redirect:
   - From: `/llms.txt`
   - To: [CDN URL of llms.txt from step above]
3. Create redirect:
   - From: `/llms-full.txt`
   - To: [CDN URL of llms-full.txt]
4. Create redirect:
   - From: `/humans.txt`
   - To: [CDN URL of humans.txt]

> Note: As of May 2026, Shopify is natively generating /llms.txt → /agents.md for eligible stores. Check if this exists first. If it does, do NOT override it — instead supplement with /llms-full.txt for the detailed content.

---

## Step 3 — Organization Schema (Sitewide)

This schema goes on every page. Add to theme.liquid.

1. Go to: **Online Store → Themes → Edit code**
2. Open `layout/theme.liquid`
3. Paste the entire contents of `schema-organization.json-ld.html` just before the closing `</head>` tag
4. Save

---

## Step 4 — Product Schema (Product Pages)

Product schema should be on individual product pages. Shopify's default theme adds basic product schema, but it's incomplete. Enhance it.

1. Open `templates/product.liquid` (or `sections/main-product.liquid` depending on your theme)
2. At the top of the file, add a conditional block:

```liquid
{% if product.handle == 'allergy-raskshak-avaleha-ghee-combo' %}
  <!-- paste schema-product-allergy-rakshak.json-ld.html here -->
{% endif %}
```

3. For all other products, create a generic product schema using Liquid variables:

```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": {{ product.title | json }},
  "description": {{ product.description | strip_html | truncate: 500 | json }},
  "url": "{{ shop.url }}{{ product.url }}",
  "image": "{{ product.featured_image | img_url: 'master' }}",
  "brand": {
    "@type": "Brand",
    "name": "Arogyam Ayurveda"
  },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "INR",
    "price": "{{ product.price | money_without_currency | remove: ',' }}",
    "availability": {% if product.available %}"https://schema.org/InStock"{% else %}"https://schema.org/OutOfStock"{% endif %},
    "url": "{{ shop.url }}{{ product.url }}"
  }
  {% if product.metafields.reviews.rating %}
  ,"aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "{{ product.metafields.reviews.rating.value }}",
    "reviewCount": "{{ product.metafields.reviews.rating_count.value }}"
  }
  {% endif %}
}
</script>
```

---

## Step 5 — FAQPage Schema

### Option A: About Us page
1. Go to: **Online Store → Pages → About Us**
2. In the HTML editor, paste the contents of `schema-faqpage.json-ld.html` at the bottom

### Option B: Homepage
1. Open `templates/index.liquid` or `layout/theme.liquid`
2. Add the FAQ schema inside `<head>` conditionally:

```liquid
{% if template == 'index' or page.handle == 'about-us' %}
  <!-- paste schema-faqpage.json-ld.html here -->
{% endif %}
```

---

## Step 6 — Validation Checklist

After deploying, validate each:

1. **Schema validation:** https://validator.schema.org — paste each JSON-LD block
2. **Rich Results Test:** https://search.google.com/test/rich-results — test your homepage and product URLs
3. **robots.txt check:** https://arogyamshop.com/robots.txt — verify it loads correctly
4. **llms.txt check:** https://arogyamshop.com/llms.txt — verify the redirect works
5. **AI crawl test:** Submit arogyamshop.com/llms.txt URL in Perplexity or ChatGPT to verify it's read

---

## Step 7 — Ongoing Maintenance

| Task | Frequency |
|---|---|
| Update llms.txt when adding new products | Per product launch |
| Update llms-full.txt with new FAQs and product details | Monthly |
| Update Product schema prices/availability | When prices change |
| Add new reviews to aggregateRating counts | Quarterly |
| Check robots.txt for new AI bot user-agents to allow | Every 6 months |

---

## Priority Order (Do This Week)

1. Organization + Founder JSON-LD into theme.liquid — **highest GEO impact**
2. FAQPage JSON-LD on About Us page — **highest citation impact**
3. llms.txt + llms-full.txt upload + redirect — **Perplexity and ChatGPT discovery**
4. robots.txt update — **ensure AI bots aren't blocked**
5. Product schema enhancement — **AI shopping agent visibility**
