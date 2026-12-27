![Pallessiani: a fashion store, its back office and the systems behind it](docs/assets/hero.jpg)

Technical case study of **[pallessiani.pt](https://pallessiani.pt)**, an online store for footwear, clothing and accessories. I designed and built the storefront, the admin panel, the integrations and the AI agents that help maintain the catalogue.

[Visit the store](https://pallessiani.pt) · [Versão portuguesa](README.pt.md)

> This is a commercial project, so this repository contains documentation only. If you are evaluating my work and want a code walkthrough, contact me on [LinkedIn](https://linkedin.com/in/zacarias-barros-dos-santos-950980308).

## Product

![Shopping by category on the storefront](docs/assets/storefront.jpg)

![Product page with colour, size and photo selection](docs/assets/product.jpg)

![Mobile views: categories, product page and complete outfits](docs/assets/mobile.jpg)

Screenshots of the public store, December 2026.

## The problem

A small store that sells through suppliers depends on systems it does not control. Stock changes without warning, product data arrives in mixed languages and formats, and each service fails in its own way. One person also has to run it.

The platform addresses this by checking suppliers before accepting an order, cleaning catalogue data automatically, and keeping every automated change limited and reversible.

## Engineering highlights

### Stock is confirmed before the order

At checkout, the server asks the supplier to confirm the exact colour, size and quantity. If the supplier does not answer, the order is not accepted.

```mermaid
flowchart TD
  A[Customer starts checkout] --> B[Server asks the supplier about<br/>colour, size and quantity]
  B --> C{Confirmed?}
  C -- yes --> D[Create the Stripe payment page]
  C -- "no, or no answer" --> E[Order not accepted]
```

**Trade-off:** a supplier outage can block a sale, which is better than charging for something that cannot be delivered.

### AI agents with limits

Agents use the Claude API to improve catalogue data. They are treated as untrusted workers:

- each run has a maximum duration and number of changes;
- every change is recorded and can be undone;
- agents never change prices or delete products;
- the owner sets how often each agent runs.

Simple daily cleaning uses fixed rules, without a model.

### Payments and Portuguese tax

Stripe Checkout supports MB WAY and Multibanco, the usual local methods. VAT is calculated by region, because mainland Portugal, Madeira and the Azores have different rates.

### Product photos from many sources

Supplier photos vary in size, background and quality. The admin panel can remove backgrounds with a BiRefNet model running on ONNX Runtime, sort rejected photos and prepare AI-generated outfit images.

## Architecture

![Architecture: storefront and admin panel use one application server connected to Supabase, Stripe, suppliers and Meta; scheduled jobs run AI agents behind guardrails](docs/assets/architecture.svg)

## Technology by responsibility

| Layer | Technology | Role |
| --- | --- | --- |
| Interface | React 19, Tailwind CSS 4, Radix UI | Storefront and admin panel |
| Application | TypeScript, TanStack Start, Router and Query | Server rendering, routes and data loading |
| Validation | Zod | Checks data at the edges of the system |
| Data | Supabase, PostgreSQL | Database, authentication and file storage |
| Payments | Stripe Checkout, webhooks, Stripe Tax | Payment and VAT |
| Suppliers | AliExpress, CJ Dropshipping, Printful | Products and availability |
| Applied AI | Claude API, BiRefNet, ONNX Runtime | Catalogue agents and background removal |
| Marketing | Meta Marketing API, Google Analytics 4 | Campaign results; analytics only with consent |
| Hosting | Vercel | Application and scheduled jobs |

## Quality and security

- Automated tests with Vitest and Testing Library, plus ESLint.
- GitHub Actions, including CodeQL security analysis.
- Content Security Policy, HSTS and other security headers.
- Secrets stay on the server. Login uses a Cloudflare Turnstile challenge.
- Cookie consent is required before analytics.

## Status

| Part | State |
| --- | --- |
| Storefront, product pages and outfits | Live |
| Checkout, tax and order emails | Implemented |
| Admin panel and scheduled stock sync | In use |
| Catalogue agents | Implemented, with limits and undo |
| Meta campaign statistics | Connected |
| BigBuy supplier | Adapter written, not in use |

This repository does not publish sales, order or traffic figures.

## What this project demonstrates

- **Integration design:** several external services, each with its own failure handling.
- **Applied AI:** useful autonomy with clear limits and human control.
- **Full-stack engineering:** interface, server, data, payments and deployment.
- **Product thinking:** decisions based on how a small store actually operates.

I used Claude Code as a pair programmer during development.

---

Built by [Zacarias Barros dos Santos](https://github.com/Zacasboy) · [LinkedIn](https://linkedin.com/in/zacarias-barros-dos-santos-950980308) · contacto.pallessiani@gmail.com
