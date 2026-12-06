<div align="center">

# 📦 Invento — Warehouse Tracker

**Know what is in stock, where it is stored, and what moved.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-111827?style=flat&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat&logo=react&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)
![Supabase Backend](https://img.shields.io/badge/Supabase-Backend-208B5C?style=flat&logo=supabase&logoColor=white)

</div>

---

Invento is a warehouse inventory app built with Next.js and Supabase. Manage products, categories, storage locations, and stock movements from a responsive dashboard with an Indonesian interface.

![Invento dashboard with inventory totals and low-stock alerts](docs/screenshots/02-dashboard.png)

*Existing repository screenshot using demo inventory.*

## Features

- Product management with SKU, barcode, unit, price, and minimum stock.
- Inbound and outbound movements with a transaction history.
- Barcode selection through a camera, scanner input, or manual entry.
- Product categories and storage locations.
- Inventory value, total units, and low-stock alerts.
- Email/password accounts with Supabase Auth and per-user database policies.

<details>
<summary>More screenshots</summary>

![Product list](docs/screenshots/03-products.png)
![Stock movements](docs/screenshots/05-movements.png)

</details>

## Get started

Use Node.js compatible with the pinned Next.js 16 release, npm, and a Supabase project.

```bash
git clone https://github.com/joshuasetiawann/Invento-Warehouse-Tracker-Application.git
cd Invento-Warehouse-Tracker-Application
npm ci
```

1. Run [0001_init.sql](supabase/migrations/0001_init.sql), then [0002_products_barcode.sql](supabase/migrations/0002_products_barcode.sql), in your Supabase SQL editor.
2. Copy [.env.example](.env.example) to `.env.local` and fill `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Run `npm run dev` and open **http://localhost:3000**.
4. Register an account, add categories and locations, then create products and record movements.

Without Supabase configuration, the app displays a setup notice. Camera scanning requires browser permission and a suitable secure origin, such as localhost or HTTPS.

## Development

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint checks |

The stack is Next.js App Router, React, TypeScript, Tailwind CSS, Supabase, and ZXing. Routes are in `src/app/`, feature components in `src/components/`, mutations in `src/lib/actions/`, and database setup in `supabase/migrations/`.

The optional seed script creates sample inventory and a demo account; use it only in a development database. See the [Indonesian setup guide](README.id.md) for seed details and additional screenshots. Its original MIT notice is retained there; no standalone license file is included in this snapshot.
