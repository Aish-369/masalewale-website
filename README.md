# MASALEWALE — मसाल्यांची अस्सल दुनिया

A premium, Marathi-first storefront experience for discovering the MASALEWALE spice collection.

## Current experience

- Editorial storefront with responsive layouts for desktop and mobile.
- Six currently listed collection entries: हळद, लाल तिखट, धणे पावडर, गरम मसाला, गोडा मसाला and किचन किंग.
- Product search and Everyday / Signature collection filters.
- Dish Finder with curated masala pairing ideas. These are discovery suggestions, not validated recipes or dietary advice.
- Enquiry bag with quantity controls and browser-local persistence.
- WhatsApp enquiry text preparation. A merchant phone number has not yet been configured, so the link does not route directly to a verified business account.
- Marathi and English brand content, keyboard-accessible enquiry dialog with focus trapping and focus restoration, and reduced-motion support.\n- Installable web app manifest, branded SVG icon, and conservative offline app-shell caching for repeat visits.\n- Basic security response headers, crawler directives, and a sitemap.

## Tech stack

- React 18
- TypeScript
- Vite 6
- Lucide React

## Run locally

Requirements: Node.js 20 or later and npm.

```bash
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Project structure

```text
.
├── index.html
├── package.json
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
├── tsconfig.json
└── vite.config.ts
```

## Important scope and launch requirements

This repository currently contains a frontend storefront. It does **not** yet provide a production commerce backend.

Not implemented / not verified:
- Server-side product catalogue, inventory or stock reservation.
- Customer accounts, checkout, payment processing or order persistence.
- Admin dashboard, order fulfilment workflow or shipment tracking.
- Merchant WhatsApp routing to a confirmed business number.
- Verified prices, pack sizes, ingredient declarations, product claims, certifications or customer reviews.
- Automated browser interaction tests, a formal accessibility audit or a confirmed production deployment of the latest source.\n- Full offline catalogue imagery: third-party photography and web fonts still require an internet connection.

Do not treat the enquiry bag as an order: it is stored in the visitor's browser and only prepares an enquiry message. No payment is collected and no order is created.

Before enabling real sales, add verified business and product data, configure the merchant contact channel, select and approve a payment provider, and implement server-side validation, secure order storage, inventory handling, privacy terms and operational order management. Never place payment secrets or private API keys in frontend code.

## Content integrity

Product descriptions and dish pairings are introductory discovery copy. They must be reviewed by the business before being treated as authoritative product specifications, recipes or health/nutrition claims. Unknown business details are intentionally not fabricated.
