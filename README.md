# MASALEWALE — मसाल्यांची अस्सल दुनिया

A premium, Marathi-first storefront experience for discovering the MASALEWALE spice collection.

## Current experience

- Editorial storefront with responsive layouts for desktop and mobile.
- Six currently listed collection entries: हळद, लाल तिखट, धणे पावडर, गरम मसाला, गोडा मसाला and किचन किंग.
- Product search and Everyday / Signature collection filters.
- Dish Finder with curated masala pairing ideas. These are discovery suggestions, not validated recipes or dietary advice.
- Enquiry bag with quantity controls and browser-local persistence.
- WhatsApp enquiry text preparation. A merchant phone number has not yet been configured, so the link does not route directly to a verified business account.
- Marathi and English brand content, keyboard-accessible enquiry dialog with focus trapping and focus restoration, and reduced-motion support.
- Installable web app manifest, branded SVG icon, and conservative offline app-shell caching for repeat visits.
- Basic security response headers, crawler directives, and a sitemap.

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

The Supabase backend now provides the initial database foundation for profiles, admin membership, categories, products and customer enquiries. The website can save enquiry records when its public Supabase environment variables are configured. This is not a complete commerce backend.

Not implemented / not verified:
- Customer-facing sign-in/account screens and password reset UX.
- Checkout, payment processing, order persistence, stock reservation or shipment tracking.
- Admin dashboard and order fulfilment workflow.
- Merchant WhatsApp routing to a confirmed business number.
- Verified prices, pack sizes, ingredient declarations, product claims, certifications or customer reviews.
- Automated browser interaction tests, a formal accessibility audit or a confirmed production deployment of the latest source.
- Full offline catalogue imagery: third-party photography and web fonts still require an internet connection.

Do not treat an enquiry as an order: the database stores an enquiry only, and the visitor must still send the prepared WhatsApp message to contact the business. No payment is collected and no order is created.

Before enabling real sales, add verified business and product data, configure the merchant contact channel, select and approve a payment provider, and implement server-side validation, secure order storage, inventory handling, privacy terms and operational order management. Never place payment secrets or private API keys in frontend code.

## Content integrity

Product descriptions and dish pairings are introductory discovery copy. They must be reviewed by the business before being treated as authoritative product specifications, recipes or health/nutrition claims. Unknown business details are intentionally not fabricated.

## Supabase setup

The initial MASALEWALE database migration is applied to the separate MASALEWALE Supabase project. It creates:

- `profiles` and `admin_users` for account metadata and explicitly granted administrator membership.
- `categories` and `products` for catalogue management.
- `enquiries` for website enquiries.
- Row Level Security on every public table, with customer/admin access policies.

The six confirmed product names are inserted as **draft** catalogue records. Categories are inactive by default. No prices, pack sizes, ingredients, product images or claims are invented. Activate a category/product only after the business verifies its information.

### Frontend environment

Copy `.env.example` to `.env.local` and provide the Supabase project URL and **publishable** key:

```env
VITE_SUPABASE_URL=https://vxytcrsdzkyrydlzthlb.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_key
```

The publishable key is designed for browser use and is protected by RLS. Never use a Supabase secret/service-role key in a `VITE_*` variable or commit real credentials.

Set these same variables in the Vercel project before deploying the latest commit. The Vercel environment-variable API was unavailable during setup, so this configuration is not yet applied there.

### First administrator

After creating the owner's user in Supabase Authentication, grant admin access from the Supabase SQL Editor using that user's actual UUID:

```sql
insert into public.admin_users (user_id)
values ('REPLACE_WITH_AUTH_USER_UUID');
```

Do not let users assign themselves admin status. Only a trusted project owner should run this statement.

### Current backend limits

- Public enquiries are accepted without a customer account and do not create orders.
- Public anonymous insert is constrained by RLS and database validation, but production abuse/rate limiting and CAPTCHA still need to be added before high-volume public launch.
- The frontend enquiry integration uses the publishable key only. A failed database save is surfaced in the UI; it does not claim success.
- No payment provider, merchant phone number, inventory, stock or fulfilment workflow is configured.
