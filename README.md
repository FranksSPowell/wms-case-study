# Visual WMS with QR/RFID and AI — product case study

A multi-tenant warehouse management SaaS that I designed and built on my own between May and July 2026: an admin console for supervisors and a touch terminal for warehouse operators, with QR/RFID identification and AI features that stay useful without putting the operation at risk.

This repository is the **product case study**: the problem, the decisions, the AI design and the documents I worked from. The source code stays private; I'm happy to walk through it in an interview.

*Most product documents are in Spanish, the language the product was designed in.*

![Operator terminal](images/operator-home.png)

## The problem

Small and mid-size warehouses that store pallets, boxes, drums and divisible products, often for several stock owners at once, run on spreadsheets or on ERPs that were never built for the floor. Stock drifts from reality, lots and expiry dates get lost, and operators are asked to type data they shouldn't have to type.

**Product principle:** *the operator doesn't type complex information. The operator scans, verifies and confirms.*

## Users

| User | Needs |
|---|---|
| Operator | Receive, put away, move, pick, dispatch and count from a phone or tablet, with big buttons and few choices per screen |
| Supervisor | Review differences, approve exceptions, block stock, fix pending data |
| Administrator | Set up products, warehouses, racks, stock owners, integrations and users |
| Management | Stock, rotation, occupancy, alerts and traceability |

## Key product decisions

- **Stock is computed from movements, never edited** ([ADR 0001](docs/adr/0001-stock-by-movements.md)). Every change is an audited movement with a reason, so traceability by lot, expiry and owner comes for free.
- **Product and stock owner are separate** ([ADR 0002](docs/adr/0002-product-vs-stock-owner.md)), so one warehouse can hold the same product for several clients.
- **A container is a mobile location** ([ADR 0003](docs/adr/0003-container-as-mobile-location.md)): moving a pallet moves everything on it in one scan.
- **QR now, RFID as a layer on top** ([ADR 0004](docs/adr/0004-qr-rfid-identification-layer.md)), so a customer can start with printed labels and add antennas later.
- **A visual warehouse map** ([ADR 0005](docs/adr/0005-visual-warehouse-map-2d.md), [ADR 0006](docs/adr/0006-pallet-operational-visualization.md)) instead of location codes nobody remembers.

## AI, designed to be trusted

| Feature | How it works | Guardrail |
|---|---|---|
| Delivery-note OCR | Someone photographs the supplier's delivery note and the system pre-fills the expected lines | The extracted lines only become the expected receipt; goods are still counted and confirmed on the floor |
| Natural-language queries (MCP) | Sales and admin staff ask Claude things like "does this client have stock expiring soon?" through read-only API keys | Answers only from data the API returned in that conversation, cites the endpoint, says "I don't know" otherwise. Keys can be limited to one stock owner |
| Slotting suggestions | High-rotation products stored far along the picking route get a relocation suggestion | Plain statistics, not labelled as AI. Capped per week and approved by a supervisor |

**AI economics:** each tenant has a monthly AI credit budget priced per token, with a warning at 80% and a pause at 100%. If AI stops, warehouse operations keep working. Tenants can bring their own model key or use the platform's, with a configurable margin and a cheap model for simple tasks and a stronger one for complex ones.

More in the [MCP guide](docs/ai/mcp-guide.md).

## How I built it

- **Spec-driven, with AI coding agents.** 33 features on the roadmap, 32 of them written up as specs with GitHub Spec Kit before implementation, built with Claude Code.
- **Scope:** about 100 commits, 21 backend modules and around 100 test files. TypeScript end to end: NestJS, Next.js, PostgreSQL, Docker.
- **Honest scoring.** I scored the product against a WMS evaluation matrix from 1 to 5, where a 5 means an outside evaluator can verify it in a demo without explanations. The self-assessed average went from about 2.8 to 4.2 over one development wave, with the remaining gaps split into code, external inputs and commercial documents ([gap matrix](docs/product/10-matriz-evaluacion-wms-gap.md)).

## Screens

Design mockups made with Google Stitch at the start of the project. Data shown is fictional.

| Admin console | Multi-warehouse view |
|---|---|
| ![Admin dashboard](images/admin-dashboard.png) | ![Multi-warehouse dashboard](images/multi-warehouse-dashboard.png) |

| Operator stock lookup | 3D rack editor |
|---|---|
| ![Stock lookup](images/operator-stock-lookup.png) | ![3D rack editor](images/warehouse-3d-editor.png) |

## Documents

- Product: [vision](docs/product/00-product-vision.md) · [domain model](docs/product/02-domain-model.md) · [business rules](docs/product/03-business-rules.md) · [operational flows](docs/product/04-operational-flows.md) · [MVP roadmap](docs/product/09-mvp-roadmap.md) · [gap matrix](docs/product/10-matriz-evaluacion-wms-gap.md)
- Architecture: [technical vision](docs/architecture/00-technical-vision.md) · [stack](docs/architecture/01-stack.md)
- Decisions: [ADRs](docs/adr/)
- AI: [MCP guide](docs/ai/mcp-guide.md)

---

**Francisco Soler Powell** · AI Product Lead · [LinkedIn](https://www.linkedin.com/in/francisco-soler-powell-93117a39)
