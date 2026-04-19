# Maqmura - JSON Based E-commerce

This project is a standard e-commerce website built with Next.js using a JSON file as the only data source.

## Implemented Scope

- Two pages:
	- Home page (`/`)
	- Product page (`/products`)
- Home page features:
	- Navigation menu
	- Full-screen slider
	- Section-wise product blocks (Featured, New Arrivals, Best Sellers)
	- Promo banner with end date/countdown handling
	- Festival/campaign banner
- Product page features:
	- Category-wise, sub-category-wise, and brand-wise product presentation
	- Filtering by category, sub-category, and brand
- Pricing features:
	- Percentage discount support
	- Fixed discount support
	- Original and discounted price display

## Data Source

All editable data is in:

- `data/data.json`

This includes:

- `products`
- `categories` and `subCategories`
- `brands`
- `slider`
- `banners` (promo + festival)
- `homeSections`
- `discount` configuration inside each product

If you update values in `data/data.json`, the UI reflects those changes automatically.

## Run Locally

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`.

## Build and Validation

```bash
npm run lint
npm run build
```
