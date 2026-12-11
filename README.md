# Thulir ✳ — Gift with Purpose

### A sustainability-oriented gifting and procurement platform with an intelligent, interactive 3D Hamper Studio

**Hackathon MVP | React · Vite · Three.js · WebGL**

Thulir brings gift discovery, budget planning, product selection, interactive packaging visualisation and quotation generation into one connected experience. Designed for a gifting reseller rather than a manufacturer, it helps individuals and organisations make more informed purchasing decisions using existing supplier products.

## 1. Problem statement

Gifting is often a fragmented purchasing experience. Customers must independently search for suitable products, compare prices, calculate bulk quantities, imagine packaging and request quotations. Corporate buyers face additional challenges when balancing recipient preferences, procurement budgets and stock availability. Resellers must manage margins, offers and orders while communicating product attributes accurately.

Sustainability introduces another challenge: a product labelled as eco-friendly is not necessarily independently verified, and purchasing a gift that is unsuitable for its recipient can undermine its intended usefulness. Thulir addresses the decision-making stage, where a reseller can influence product selection without controlling manufacturing.

| Challenge | Thulir's response |
| --- | --- |
| Difficulty choosing suitable gifts | Guided individual gift assistant |
| Fragmented hamper planning | Unified Hamper Studio |
| Budget overruns | Per-recipient allowances and live budget feedback |
| Unavailable products in bulk orders | Quantity-aware product selection |
| Uncertainty about final presentation | Interactive 3D hamper preview |
| Manual quotation preparation | Live itemised quotation, PDF download and printing |
| Limited visibility into product attributes | Material-labelled catalogue and preference-aware recommendations |
| Reseller pricing and margin decisions | Offers and profit planner |
| Limited operational visibility | Admin dashboards and descriptive sales insights |

## 2. Proposed solution

Thulir is a multi-role gifting platform for customers, resellers and administrators. Its flagship feature is the **Smart 3D Hamper Studio**, which combines a guided gift assistant, budget planner, recommendation engine, live 3D configurator and quotation workflow.

Unlike a conventional product catalogue, the studio allows the user to plan an entire gift combination, inspect its presentation and review the financial implications before placing a demo order.

## 3. Novelty and differentiation

### 3.1 A connected decision-to-visualisation workflow

The proposed innovation is not 3D rendering or product recommendation in isolation. It is their integration into a single procurement workflow, where the selected products drive both the visual hamper and the quotation.

```mermaid
flowchart LR
 A[Occasion and preferences] --> B[Budget and quantity]
 B --> C[Constraint-based recommendations]
 C --> D[Interactive 3D hamper]
 D --> E[Live quotation]
 E --> F[Demo order]
 D --> C
```

### 3.2 Constraint-aware hamper recommendation

Instead of recommending products independently, Thulir evaluates combinations of products against budget and sample stock constraints. It ranks feasible combinations using recipient interests, occasion and material preferences. Customers can then modify the suggested combination manually.

### 3.3 Visual procurement before purchase

The selected gifts are represented by procedural 3D geometry, allowing the buyer to inspect the hamper from different angles and customise its packaging. This reduces reliance on imagination and static product photographs. The intended benefit is improved purchase confidence; reduction in returns or waste has not yet been measured.

### 3.4 Reseller-first sustainability

Thulir does not require manufacturing ownership, custom fabrication or changes to production lines. It focuses on decisions within a reseller's control: assortment, product information, recommendation, budget allocation and packaging presentation.

### 3.5 Integrated procurement

The same hamper selection feeds a live quotation with quantity, packaging, delivery allowance, optional branding and bulk discount. The user can download a PDF or print the quotation separately.

**Novelty scope:** This is a proposed system-level differentiation, not a claim that the underlying algorithms, 3D configurators or gifting marketplaces are unprecedented. Competitor research and customer validation remain necessary.

## 4. Flagship feature — Smart 3D Hamper Studio

| Stage | Functionality |
| --- | --- |
| Plan | Choose occasion, recipient interests, total budget, recipient count, delivery allowance and material preference |
| Recommend | Generate a feasible product combination using local scoring and subset search |
| Design | Inspect procedural 3D gifts in a virtual box; rotate, zoom and switch to top view |
| Customise | Add or remove gifts, change box finish, ribbon colour, branding text and surface roughness; animate the lid |
| Review | See remaining budget, product prices and estimated order cost |
| Quote | Review itemised pricing, download PDF, print or place a demo order |

The 3D scene uses actual WebGL-rendered geometry, materials, lighting and shadows. It is not a static image or a 2D animation. Product shapes and dimensions are illustrative rather than supplier-certified digital twins. The visual arrangement is not a validated physical packing optimisation algorithm.

## 5. Platform features by role

### Customer

- Home and sustainable product discovery catalogue with search and category filtering.
- Individual Gift Assistant for guided single-gift recommendations.
- Smart 3D Hamper Studio with integrated planning and quotations.
- Wishlist, cart and demo order history.
- Camera-based AR-style preview using an illustrative overlay; not spatially tracked AR.

### Reseller

- Dashboard and product catalogue with sample reseller discounts.
- Gift assistant and separate reseller budget planner.
- Profit planner for exploring pricing and margin scenarios.
- Offers, wishlist, cart and order history.

### Administrator

- Dashboard, orders, product and customer views.
- Offer management and order status updates.
- Descriptive business insights, including sales by product, order mix and example co-purchases.

All three roles have prefilled demonstration login screens. Role switching is simulated and does not enforce server-side authentication or authorisation.

## 6. Technical approach

### Recommendation engine

The current catalogue contains 15 sample products. The hamper engine enumerates non-empty subsets, limits recommendations to six distinct products, rejects combinations that exceed the available product budget or sample stock, and selects the feasible combination with the highest additive preference score.

For total budget `B`, recipient count `N`, delivery allowance per hamper `D` and optional branding charge `L`:

```text
Product allowance per hamper = B / N - 60 - D - L
L = 40 when branding is selected, otherwise 0
```

The implemented score per product is:

```text
2 base points
+ 8 if the product category matches recipient interests
+ 5 if the material description matches the selected preference
+ 3 for eligible stationery/work products on corporate or client occasions
+ 5 for festive products on festival occasions
```

For `n` products, straightforward subset enumeration has worst-case time complexity O(n × 2^n). It is practical for the small demonstration catalogue; a larger catalogue would benefit from constrained optimisation, dynamic programming or integer programming. This is a deterministic recommendation engine, not a trained ML model or live LLM.

### Quotation calculation

```text
Product subtotal = sum of selected product prices
Bulk discount = 10% of product subtotal for 100 or more recipients
Per-hamper quote = subtotal - discount + packaging + delivery + branding
Order estimate = per-hamper quote × recipient count
```

Packaging is a fixed ₹60 allowance in the demo. Taxes are excluded. The planner conservatively uses undiscounted product prices when selecting combinations; the final quote applies the bulk discount. All prices and inventory are illustrative.

### Architecture

```mermaid
flowchart TD
 U[Customer / Reseller / Admin] --> R[React application shell]
 R --> E[Page templates and business engine]
 E --> C[Sample product catalogue]
 E --> O[Recommendation and pricing logic]
 E --> T[Three.js WebGL renderer]
 E --> Q[PDF quotation and print]
 E --> S[Browser LocalStorage]
```

| Technology | Purpose |
| --- | --- |
| React 18 | Application shell, navigation and login form |
| Vite | Development server and production bundling |
| JavaScript | Business logic, recommendations and quotations |
| Three.js / WebGL | 3D models, camera controls, lighting and animation |
| CSS | Responsive visual design and micro-interactions |
| LocalStorage | Demo cart, wishlist, offers and order persistence |

The current React migration retains existing HTML page templates and business logic in `engine.js`. Further migration into dedicated React components is planned.

## 7. Sustainability objectives

Thulir aims to support more thoughtful selection through material visibility, recipient relevance and budget-aware combinations. The catalogue includes illustrative recycled-paper, reusable steel, jute, bamboo, plantable and other material descriptions.

Potential benefits include avoiding unsuitable purchases, encouraging reusable alternatives and improving packaging decisions. These are intended outcomes, not measured environmental savings. Material descriptions alone do not establish environmental superiority or verified certifications.

Future sustainability enhancements include supplier evidence verification, dimension-aware packing, packaging volume optimisation, lifecycle information and QR-linked Digital Gift Impact Passports. These are roadmap features, not implemented capabilities of this MVP.

## 8. Business value and impact

- **Individuals:** easier gift discovery and more confidence in presentation and cost.
- **Corporate buyers:** streamlined planning for multiple recipients and faster quotation preparation.
- **Resellers:** opportunities to improve conversion, communicate product attributes and evaluate margins.
- **Administrators:** consolidated visibility into demonstration orders and sales trends.

Potential revenue channels include retail margins, bulk corporate orders, packaging and branding services, and reseller partnerships. These are proposed business-model options, not validated revenue streams.

## 9. Getting started

Prerequisites: Node.js 18+ (a supported current LTS release is recommended) and npm.

```bash
npm install
npm run dev
```

Open the localhost URL shown in the terminal.

```bash
npm run build
npm run preview
```

For Netlify, use `npm run build` as the build command and `dist` as the publish directory. A `netlify.toml` is included in the React project.

### Demo access

| Role | Email | Password |
| --- | --- | --- |
| Customer | customer@thulir.demo | Thulir@123 |
| Reseller | reseller@thulir.demo | Thulir@123 |
| Admin | admin@thulir.demo | Thulir@123 |

Credentials are prefilled when opening the role login screen. They are public demo values, not production secrets.

## 10. Suggested hackathon demo

1. Open Home and introduce the fragmented gifting problem.
2. Enter Hamper Studio, choose Corporate onboarding, Work essentials, a ₹60,000 budget and 100 recipients.
3. Generate a recommended hamper and explain the budget and stock constraints.
4. Rotate the 3D box, change its finish and ribbon, and animate its lid.
5. Modify the selected products and show the updated budget and quotation.
6. Download the PDF and demonstrate the separate print option.
7. Briefly show the individual gift assistant and reseller/admin portals if time permits.

The example is a suggested demo scenario; rehearse it on the actual submission build before presenting.

## 11. MVP status and roadmap

| Capability | Status |
| --- | --- |
| Guided recommendations and budget-aware subset search | Implemented in source |
| Interactive procedural 3D hamper | Implemented in source |
| Quotation generation, PDF and printing | Implemented in source |
| Role-based demo interface and local order management | Implemented in source |
| Live AI / semantic preference understanding | Planned |
| Secure authentication, backend and database | Planned |
| Real supplier inventory and verified evidence | Planned |
| Accurate GLB models and dimension-aware packing | Planned |
| QR-linked impact passports | Planned |
| Payment, logistics and production procurement integration | Planned |

The React migration has passed JavaScript syntax and ZIP integrity checks. Dependency installation, production build and end-to-end browser testing have not yet been verified. No environmental impact measurements or market validation are claimed.

### Proposed evaluation metrics

Measure budget compliance, recommendation relevance, time to create a quotation, user satisfaction, packaging utilisation once physical dimensions are available, and evidence coverage once supplier verification is implemented. Compare these against a conventional catalogue-based workflow in a future user study.

## 12. Conclusion

Thulir reimagines gifting as a connected design and procurement experience. By combining constraint-aware recommendations with interactive 3D visualisation and live quotations, it aims to help buyers make more informed decisions and give resellers a practical path toward sustainability-oriented commerce.

**Thoughtful selection. Meaningful presentation. Responsible intent.**
