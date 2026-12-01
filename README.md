# VEIL — frontend storefront demo

A responsive sexual wellness storefront concept built with HTML, CSS, and vanilla JavaScript. No framework, package manager, API key, backend, or payment integration is used.

## Run locally

Open `index.html` directly in a modern browser, or serve the folder with any static file server. For example:

```sh
cd Projects/veil
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Included

- Responsive VEIL storefront with mobile navigation and custom-generated hero art (`assets/veil-hero.png`).
- Product catalogue with category filters, sorting, search, quick view, selectable options, wishlist, and load-more affordance.
- Cart drawer with quantity controls, remove-by-decrement, subtotal, complimentary delivery threshold, and demo code `VEIL10`.
- Browser-local cart, wishlist, account preferences, dismissed announcement, and newsletter entries.
- Product finder, FAQ, sexual wellness learning center, contact link, privacy/shipping copy, and customer account preview.
- A private, interactive fit guide using the supplied two-angle anatomical reference image, with length and circumference inputs, inch/cm conversion, a measurement-responsive visual, and a general snug/standard/roomier starting suggestion. Condom product quick views and cards let shoppers choose a fit, including a long-length option.
- Checkout and store preview modals that clearly indicate they do not place orders or expose admin data.
- Semantic landmarks, keyboard-dismissable overlays, labeled forms, reduced-motion support, responsive layouts, metadata, and a basic Store JSON-LD block.

Product names, prices, variants, sale prices, and the example nominal widths are illustrative sample data for the concept; replace them with the selected manufacturer's verified product specifications before launch. There are no customer reviews or testimonials in the demo. Public-health education is informational and links to CDC and Planned Parenthood resources. The fit guide is an educational starting point, not a sizing guarantee; manufacturer ranges differ.

## Functional limits

This is a frontend-only design demo. It cannot authenticate users, create or fulfill orders, verify age, provide live inventory, securely manage customer data, or accept payments. Account, wishlist, newsletter, and cart values are stored in the current browser's `localStorage`; this is not a secure customer account system. The checkout view is intentionally non-transactional and asks visitors not to enter payment details. Mobile Money, card, PayPal, and bank payment methods are not connected.

The “Store preview” link is a static design note, not an admin panel. Hiding an admin page in frontend code would not secure it.

## Requirements before a commercial launch

Connect a backend and database for catalog, inventory, order processing, customer accounts, age-appropriate access controls, and support workflows. Add server-side authentication and role-based authorization for admin routes, password hashing, input validation, CSRF protection, rate limiting, secure session handling, audit logging, and privacy/retention controls. Integrate a PCI-compliant payment provider through server-side endpoints and verify payment events server-side; never put provider secrets in browser code. Configure real shipping rules, neutral packaging operations, merchant billing descriptor practices, returns policy, legal terms, consent handling, email delivery, analytics/privacy choices, and accessible localization for applicable markets.

The placeholder `hello@veil.example` address and the sample promotional terms should be replaced before publication.
