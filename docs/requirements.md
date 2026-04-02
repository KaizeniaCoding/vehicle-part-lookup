# Vehicle Part Lookup

**Hosted Lookup Pages & Embeddable Widgets for Vehicle Part Stockists**
Requirements & Functional Specification - v0.2 Draft

---

## 1. Purpose & Scope

This document describes the functional requirements for a vehicle part lookup platform built by Kaizenia Limited. The platform allows a vehicle owner to enter their UK registration number and receive recommended part specifications — along with compatible product options — without needing to know their vehicle's make, model or part dimensions.

The platform is **product-agnostic**: battery lookup is the first module, with the architecture designed to support additional product categories (wiper blades, bulbs, oil, tyres, filters) using the same VRM lookup infrastructure.

The first customer is **Envirobatt**, a UK battery supplier.

The reference implementation studied is a leading UK battery manufacturer's lookup system, considered best-in-class for this category.

### 1.0 Delivery Model

The platform supports three tiers of delivery from a single codebase. This means the product is a **hosted lookup page first, embeddable widget second** — reducing the barrier to entry for stockists who may not have technical skills or even a website.

| Tier | Method | Stockist Effort | Use Case |
|---|---|---|---|
| **Tier 1: Standalone Page** | Kaizenia hosts a white-labelled lookup page per stockist (e.g. `lookup.envirobatt.co.uk` or `parts.kaizenia.com/envirobatt`) | None — stockist just links to it | Stockists with no website, limited tech skills, or who want the fastest route to live |
| **Tier 2: iFrame Embed** | Stockist pastes a single `<iframe>` tag into their site. The iFrame loads the same hosted page from Tier 1 | Minimal — one line of HTML | Stockists with a basic website (WordPress, Wix, Shopify) who want the lookup on their own domain |
| **Tier 3: JS Web Component** | Stockist adds a `<script>` tag and `<kaizenia-lookup>` custom element. Widget renders in Shadow DOM on their page | Moderate — two lines of HTML, optional config | Stockists wanting deeper integration, custom styling, or event callbacks |

> **Key insight:** Tier 1 and Tier 2 are architecturally identical — an iFrame embed is simply the standalone page rendered inside someone else's site. This means Kaizenia builds one page, and gets both a standalone product and an embeddable widget for free.

**Business implications:**

- **Faster onboarding** — a stockist can go live in hours with just a link or subdomain, no embed required
- **Lower barrier** — stockists without a website can still use the product
- **Stronger sales pitch** — "here's your battery lookup page" is more tangible than "add this widget to your site"
- **Upsell path** — start on Tier 1, upgrade to Tier 2/3 as the stockist sees value

### 1.1 Future Scope - What Else Could the Lookup Return?

The registration lookup infrastructure built for batteries could surface additional vehicle-specific products and information with minimal extra development. The list below is a prompt for discussion - not committed scope - but each item shares the same underlying data source (the VRM API) and could be layered in once the core widget is live.

| Product / Data | Notes |
|---|---|
| **Wiper blades** | Driver, passenger and rear blade sizes are vehicle-specific and commonly confused. High cross-sell potential alongside a battery purchase. |
| **Bulbs and lighting** | Headlight, indicator and brake bulb fitments vary by model and year. Strong demand from drivers who want to replace a bulb without visiting a garage. |
| **Engine oil specification** | OEM-recommended viscosity grade and volume per vehicle. Relevant if the stockist sells lubricants; avoids the risk of a customer buying the wrong grade. |
| **Tyres** | Front and rear tyre sizes by registration. A natural extension if the stockist also sells or fits tyres; registration-to-tyre-size is already a well-established consumer journey. |
| **Air, oil and cabin filters** | Service interval parts that are vehicle-specific. Fits naturally alongside battery sales for a one-stop "vehicle health" proposition. |
| **MOT status and expiry date** | Freely available via the DVLA open API. A high-value trust signal that costs nothing to display; creates a reason for the customer to return or book a service. |
| **Dash cam and accessories** | Fuse box location and hardwire kit compatibility varies by vehicle. Lower priority but relevant if the stockist sells accessories. |

> **Note:** The parts data for all of the above (except MOT status) typically comes from TecDoc or Autodata - the same source recommended for battery specs. If that licence is in place, expanding to other product categories is largely a front-end and catalogue effort rather than a new data integration. This should be confirmed with the chosen data provider before committing.

---

## 2. User Journey

### 2.1 Primary Flow (Registration Lookup)

1. User arrives on the stockist's hosted lookup page or sees an embedded battery finder widget on their site
2. User types their UK registration number into the plate-styled input
3. System queries a vehicle data API and identifies make, model, engine and year
4. If the vehicle has multiple trims with different battery specs, user selects their trim
5. System returns a Good / Better / Best battery tier recommendation
6. User selects a battery to view full specifications
7. User proceeds to purchase or contacts the stockist

### 2.2 Fallback Flows

- **By make / model / year** - for older or unrecognised registrations
- **By VIN / chassis number** - for fleet, import or specialist vehicles

---

## 3. Functional Requirements

### 3.1 Lookup Input

| Requirement | Priority | Notes |
|---|---|---|
| Accept UK registration number | Must | Format: up to 8 characters, alphanumeric, spaces stripped before query |
| Plate-styled input field | Must | Yellow background, black border, uppercase - signals UK vehicle context immediately |
| Input validation before API call | Must | Reject clearly invalid strings (e.g. fewer than 2 chars) with inline error message |
| Loading state during lookup | Must | Show spinner with plate displayed - user needs confidence the system is working |
| Fallback: make / model / year | Must | Cascading dropdowns - vehicle type > make > model > year > engine |
| Fallback: VIN / chassis number | Should | Single text field, mono font, passed directly to API |
| Photo / number plate scan | Could | Camera input using ANPR - future enhancement; some leading implementations offer this on mobile |

### 3.2 Vehicle Identification

| Requirement | Priority | Notes |
|---|---|---|
| Display identified vehicle to user | Must | Show make, model, year, engine and fuel type before showing results |
| Allow user to correct the vehicle | Must | "Change" link returns user to input - prevents wrong battery being selected |
| Handle ambiguous trim levels | Must | Prompt user to select trim/engine if multiple battery specs exist for same reg |
| Show "vehicle not found" gracefully | Must | Offer fallback to make/model search with clear message - not a blank screen |
| Cover cars and light vans | Must | Core vehicle category |
| Cover motorcycles | Should | Significant secondary category for a battery stockist |
| Cover commercial vehicles | Could | Relevant if stockist serves trade customers |

### 3.3 Battery Results

| Requirement | Priority | Notes |
|---|---|---|
| Good / Better / Best tiering | Must | Three options where stock permits - minimum spec, mid, and premium. Industry best practice for this category. |
| Recommended option highlighted | Must | Border accent and "Recommended" badge on middle tier - anchors the decision |
| Key specs visible on results card | Must | Capacity (Ah), cold cranking amps (CCA), warranty, technology type |
| Price displayed per battery | Should | Stockist-specific pricing pulled from product catalogue or set statically |
| Full spec detail on selection | Must | Dimensions, terminal layout, voltage, weight, part number |
| Start-Stop / EFB / AGM flagging | Must | Critical - wrong technology in advanced vehicles can cause electrical faults |
| OE specification note | Should | Display if battery must match OE spec exactly (e.g. Start-Stop vehicles) |
| Stock availability indicator | Could | In stock / available to order - requires integration with stockist inventory |

### 3.4 Standalone Page & Embeddable Widget

| Requirement | Priority | Notes |
|---|---|---|
| Hosted standalone lookup page per stockist | Must | White-labelled page with stockist branding, accessible via subdomain or path (Tier 1) |
| Custom subdomain support | Should | e.g. `lookup.envirobatt.co.uk` pointing to the hosted page |
| Embed via iFrame snippet | Must | Single `<iframe>` tag loads the hosted page — works on any platform (Tier 2) |
| Embed via JS Web Component | Must | `<script>` + `<kaizenia-lookup>` custom element with Shadow DOM isolation (Tier 3) |
| Responsive / mobile-first layout | Must | Must work at 320px width and up without horizontal scroll |
| Configurable colour theme | Should | Light / dark / brand colour — so stockist can match their website |
| Stockist logo and branding | Should | Logo, accent colour, and CTA text configurable per stockist |
| Configurable width | Should | Widget dimensions adjustable via embed parameters |
| No authentication required for consumer | Must | Public-facing — zero friction, no account needed to look up a part |
| Fast load time | Must | Widget JS bundle under 100KB; API response under 2 seconds |
| Works without cookies | Should | Avoid blocking cookie banners from interrupting the lookup flow |

### 3.5 Out of Scope (v1)

- Trade-only fitting information and EOBD reset procedures
- Online checkout or payment processing (widget links out to stockist product page)
- Account registration or saved vehicles
- Multi-country / non-UK registrations

---

## 4. To Be Confirmed

The following decisions are unresolved and need to be agreed before development begins. Options are presented with a recommended starting point where one is clear.

### 4.1 Vehicle Data / Registration Lookup API

This is the most critical dependency. Every lookup starts here.

| Decision Point | Option A | Option B | Option C |
|---|---|---|---|
| **VRM lookup provider** | Cazana / Motorway API - Paid, high accuracy, returns make/model/engine | uCheck / Cartell - Paid, UK-focused, good trim-level coverage | DVLA direct (MyLicence) - Free but limited data, no battery spec mapping |
| **Battery spec database** | Supplier API / white-label widget - If stockist has exclusive supply agreement | TecDoc / Autodata - Industry-standard parts data, licensing required | Build custom - Full control, high maintenance burden |

> **Recommended starting point:** uCheck VRM + TecDoc battery specs - balance of cost, coverage and simplicity.

### 4.2 Battery Product Data & Pricing

| Decision Point | Option A | Option B | Option C |
|---|---|---|---|
| **Where does product data live?** | Stockist's existing system (WooCommerce, Shopify, ERP) - Real-time stock & pricing | Static product feed (CSV / JSON) - Simpler, stockist manages manually | Supplier product feed - If stockist uses a single battery brand |
| **Pricing display** | Show live price from stockist system | Show indicative price from feed | No price - "call for price" or CTA only |
| **Stock availability** | Live inventory check via API | Not shown in v1 - simplest to build | |

### 4.3 Hosting & Integration Model

| Decision Point | Option A | Option B | Option C |
|---|---|---|---|
| **Widget delivery method** | **Decided:** All three tiers — standalone hosted page + iFrame embed + JS Web Component (see Section 1.0) | | |
| **Backend hosting** | Developer-managed cloud (AWS / GCP) - Full control | Serverless (Vercel / Netlify) - Low ops overhead, good for MVP | Stockist's own hosting - Only if stockist has technical capability |
| **API key management** | One API key per stockist - Audit trail, rate limiting per account | Single shared key - Simpler, less secure | |

### 4.4 Branding & Customisation

| Decision Point | Option A | Option B | Option C |
|---|---|---|---|
| **Theme options** | Light / dark / custom hex - Passed as embed parameters | Fixed neutral theme only - Fastest to build, least flexible | Full white-label - Stockist uploads logo, sets all colours |
| **Battery brand shown** | Stockist's own brand / stock - Widget shows whatever they sell | Single supplier brand - Varta / Exide / Banner, if exclusive | Multi-brand comparison - Significantly more complex |

### 4.5 Analytics & Tracking

| Decision Point | Option A | Option B | Option C |
|---|---|---|---|
| **Lookup event tracking** | Built-in dashboard - Searches, results shown, CTAs clicked | Push events to stockist's GA4 - Simpler, stockist controls data | No analytics in v1 - Fastest to launch |
| **Failed lookup logging** | Log unrecognised registrations - Helps improve coverage over time | Not logged in v1 | |

---

## 5. Non-Functional Requirements

### 5.1 Performance

- VRM API response: target under 1.5 seconds, maximum 3 seconds
- Widget initial load: under 2 seconds on a standard UK broadband connection
- Widget bundle size: under 100KB gzipped

### 5.2 Accessibility

- WCAG 2.1 AA compliance minimum
- Keyboard navigable throughout
- Screen reader compatible - inputs and results must have proper ARIA labels
- Colour contrast on the yellow plate input must meet AA ratio

### 5.3 Security & Data

- No personally identifiable data stored beyond the API request lifecycle
- Registration numbers are not logged by the widget (TBC - see 4.5)
- HTTPS only - widget must not load over HTTP
- API keys must never be exposed client-side

---

## 6. Open Questions for Stakeholder Sign-Off

1. Which battery brand(s) does the stockist sell? This determines whether a supplier white-label API is viable.
2. Does the stockist have an existing e-commerce platform? This drives the product data and pricing integration decision.
3. Is the goal to show price online, or drive enquiries / footfall?
4. Will this be deployed to one stockist or multiple? A multi-tenant architecture changes the hosting model significantly.
5. Is there a budget envelope for ongoing API licence costs (VRM lookup typically £0.10-£0.50 per query)?
6. Who owns and maintains the battery spec database long-term?

---

## 7. Recommended Next Steps

1. **Stakeholder review:** Resolve the TBC items in section 4, particularly the VRM provider and product data source
2. **API evaluation:** Run proof-of-concept calls against 2-3 VRM providers with real registrations to compare accuracy and response time
3. **Technical spike:** Validate all three delivery tiers (standalone page, iFrame embed, JS Web Component) with a sample stockist website
4. **Mockup sign-off:** Present the interactive UI mockup to the stockist for feedback before development begins
5. **Define MVP scope:** Agree which requirements are in v1 and which are deferred - "Should" and "Could" items are candidates for deferral

---

*Document status: Draft for review - v0.2 — updated to reflect product-agnostic platform, three-tier delivery model, and Envirobatt as first customer*
