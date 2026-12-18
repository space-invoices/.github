# Space Invoices

**API-first invoicing, European e-invoicing, and fiscalization infrastructure for SaaS platforms, fintechs, and marketplaces.**

One multi-tenant REST API for compliant invoicing, structured e-invoicing, and tax fiscalization — built so software teams can ship compliant invoicing for their customers without building and maintaining country-specific tax integrations.

- **Website:** [spaceinvoices.com](https://spaceinvoices.com/)
- **Documentation & Quickstarts:** [docs.spaceinvoices.com](https://docs.spaceinvoices.com/)
- **E-Invoicing API Hub:** [spaceinvoices.com/e-invoicing-api/](https://spaceinvoices.com/e-invoicing-api/)
- **Country Compliance Guides:** [spaceinvoices.com/countries/](https://spaceinvoices.com/countries/)
- **OpenAPI 3.1 Spec:** [eu.spaceinvoices.com/openapi.json](https://eu.spaceinvoices.com/openapi.json)
- **Remote MCP Server:** `https://eu.spaceinvoices.com/mcp`

---

## Developer SDKs & UI Tooling

| Package / Repository | Purpose | Install / Link |
| --- | --- | --- |
| **TypeScript / JavaScript SDK** | Typed client for Space Invoices API v2 | `npm install @spaceinvoices/js-sdk` |
| **React UI Components** | 70+ copy-paste shadcn-compatible invoicing components | [space-invoices/react-ui](https://github.com/space-invoices/react-ui) · `npx @spaceinvoices/react-ui@latest init` |
| **Embed SDK** | Embeddable white-label invoicing views for SaaS apps | `npm install @spaceinvoices/embed-sdk` · [space-invoices/space-invoices-ui-sdk](https://github.com/space-invoices/space-invoices-ui-sdk) |
| **OpenAPI 3.1 + Remote MCP** | Typed codegen for any language and AI coding agent tooling | [eu.spaceinvoices.com/openapi.json](https://eu.spaceinvoices.com/openapi.json) |

---

## Compliance & E-Invoicing Coverage

Built for multi-tenant platforms operating across Europe and international markets:

- **Peppol Access Point** — BIS Billing 3.0 across EU/EEA, Australia, New Zealand, and Singapore
- **Germany** — XRechnung & ZUGFeRD (Factur-X / EN 16931) — [Developer Guide](https://spaceinvoices.com/countries/germany/)
- **Italy** — Sistema di Interscambio (SDI) & FatturaPA — [Developer Guide](https://spaceinvoices.com/countries/italy/)
- **Poland** — KSeF (Krajowy System e-Faktur) — [Developer Guide](https://spaceinvoices.com/countries/poland/)
- **Belgium** — Mandatory B2B Peppol e-invoicing — [Developer Guide](https://spaceinvoices.com/countries/belgium/)
- **Slovenia** — FURS real-time fiscalization & e-SLOG 2.0 — [Developer Guide](https://spaceinvoices.com/countries/slovenia/)
- **Croatia** — FINA Fiskalizacija 2.0 & e-Račun — [Developer Guide](https://spaceinvoices.com/countries/croatia/)
- **Portugal** — AT-certified software (SAF-T PT, ATCUD, QR code) — [Developer Guide](https://spaceinvoices.com/countries/portugal/)
- **Spain & France** — VeriFactu / TicketBAI pilot and France PDP / Factur-X rollout — [Spain](https://spaceinvoices.com/countries/spain/) · [France](https://spaceinvoices.com/countries/france/)

Explore all supported markets and specs at [spaceinvoices.com/countries/](https://spaceinvoices.com/countries/).

---

## Quick Example

```ts
import SpaceInvoices from "@spaceinvoices/js-sdk/sdk";

const sdk = new SpaceInvoices({
  accessToken: process.env.SPACE_INVOICES_API_KEY!,
});

const invoice = await sdk.invoices.create(
  {
    customer: { name: "Acme GmbH", country_code: "DE" },
    items: [{ name: "Platform subscription", quantity: 1, price: 299, taxes: [{ rate: 19 }] }],
  },
  { entity_id: process.env.SPACE_INVOICES_ENTITY_ID! }
);
```

Full quickstart and sandbox setup: [docs.spaceinvoices.com](https://docs.spaceinvoices.com/)