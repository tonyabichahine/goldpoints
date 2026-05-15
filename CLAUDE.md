# GoldPoints — Loyalty Program Platform

## What this project is
GoldPoints is a fully self-contained, single-file web app (`index.html`) that lets multiple merchants run their own customer loyalty programs. There is no backend, no database, and no build step — everything runs in the browser using `localStorage`.

## How to run it
Double-click `index.html` in any browser. No server needed.

## Default admin login
- **Username:** `admin`
- **Password:** `admin123`

Change this in the browser's `localStorage` key `goldpoints_db` under `users[0]`.

## Architecture — single file
All HTML, CSS, and JavaScript lives in `index.html`. There are no external dependencies or CDN imports.

### Data model (stored in `localStorage` key: `goldpoints_db`)
```json
{
  "users": [
    { "id": 1, "username": "admin", "password": "admin123", "role": "admin", "displayName": "Admin" },
    { "id": 1716000000000, "username": "merchant1", "password": "...", "role": "merchant", "storeName": "Store Name", "platform": "Shopify", "displayName": "Store Name" }
  ],
  "customers": {
    "<merchantId>": [
      { "id": 1716000000001, "name": "Jane Smith", "email": "jane@email.com", "phone": "", "points": 350, "joined": "5/15/2026" }
    ]
  }
}
```

## Roles

### Admin (Tony)
- Creates and deletes merchant accounts
- Assigns platform type (Shopify, WooCommerce, Square, BigCommerce, Other)
- Sees a full platform overview: total merchants, members, points issued, Gold members
- Each merchant's data is completely isolated

### Merchant
- Logs in and sees only their own customers
- Tabs: Sign Up (enroll customers), Points (add/redeem), Tiers (view tier breakdown), Dashboard (stats + table)

## Tier system
| Tier   | Points required | Key perks |
|--------|----------------|-----------|
| Bronze | 0 – 499        | Welcome bonus, birthday reward |
| Silver | 500 – 999      | 5% purchase bonus, early sale access, free standard shipping |
| Gold   | 1,000+         | 10% purchase bonus, priority support, VIP events, free express shipping |

## Supported merchant platforms
Shopify, WooCommerce, Square, BigCommerce, Other/In-store

## Key functions in `index.html`
| Function | Purpose |
|---|---|
| `doLogin()` | Authenticates user against `localStorage` |
| `bootApp()` | Sets up nav and renders correct view based on role |
| `addMerchant()` | Admin creates a new merchant account |
| `signUpCustomer()` | Merchant enrolls a new loyalty member |
| `adjustPoints(id, sign)` | Add (+1) or redeem (-1) points for a customer |
| `getTier(pts)` | Returns 'Bronze', 'Silver', or 'Gold' |
| `renderDashboard()` | Renders stats + sortable customer table for the current merchant |
| `renderOverview()` | Admin-only view of all merchants and combined stats |

## Owner
Tony (tonyabichahine@gmail.com) — non-developer, building this as a SaaS product for merchants on any platform.

## Future ideas to consider
- Backend/database so merchants can log in from any device (not just one browser)
- Customer-facing portal where loyalty members check their own points
- Email notifications when customers hit a new tier
- CSV export of customer/points data
- Custom tier names and point thresholds per merchant
