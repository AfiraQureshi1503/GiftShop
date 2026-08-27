# Diffuso Gift Shop

A polished, responsive gift-shop storefront built from the supplied Diffuso assets.

## Included

- Responsive homepage with hero, categories, collection, promise, reviews and contact sections
- Working navigation and mobile menu
- Product search and category filters
- Product detail dialog
- Shopping bag with add, remove and quantity controls
- Shopping bag persistence with `localStorage`
- Inquiry-style checkout flow without pretending a payment backend exists
- Contact form validation and success state
- Neutral contact section without the incorrect template map

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Product names, descriptions and demonstration prices are in `app.js`. Replace those values with the shop's real catalog before publishing.