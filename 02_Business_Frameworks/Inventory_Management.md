# Inventory Management
*Inventory is a liability disguised as an asset. Manage it like cash that rots.*

---

## Core Philosophy

> **Inventory = Cash you can't spend, space you can't use, risk you can't insure fully.**

Every unit on shelf represents:
- Capital tied up (WACC ~15-18%)
- Space cost (rent + utilities + handling)
- Obsolescence risk (fashion, regulation, tech)
- Shrinkage risk (theft, damage, errors)
- **Opportunity cost** (what else could that cash do?)

**My rule:** Inventory turn > 8x/year (45 days). **No exceptions.** If a category can't turn 8x, it doesn't exist in my store.

---

## The Classification System (ABC-XYZ)

```
┌─────────────────────────────────────────────────────────────────┐
│                    INVENTORY MATRIX                              │
├─────────┬───────────────────────────────────────────────────────┤
│         │  X (Stable demand)  │  Y (Variable)  │  Z (Erratic)   │
├─────────┼─────────────────────┼────────────────┼────────────────┤
│ A (High│  AX: Core basics    │  AY: Seasonal  │  AZ: Fashion     │
│  value) │  White shirts,      │  Festive wear, │  Trend items,  │
│         │  School grey fabric │  Wedding wear  │  Limited runs  │
│         │  POLICY: Never OOS  │  POLICY: Build │  POLICY: Small │
│         │  Auto-reorder       │  early, clear  │  bets, fast    │
│         │  Buffer: 2 weeks    │  aggressively  │  exit          │
├─────────┼─────────────────────┼────────────────┼────────────────┤
│ B (Med  │  BX: Staples        │  BY: Regular   │  BZ: Test      │
│  value) │  Socks, innerwear   │  Seasonal      │  New categories│
│         │  POLICY: 3-week     │  POLICY:       │  POLICY:       │
│         │  cover, min 2 supp  │  Standard MRP  │  4-week test   │
├─────────┼─────────────────────┼────────────────┼────────────────┤
│ C (Low  │  CX: Commodities    │  CY: Accessories│ CZ: Impulse    │
│  value) │  Thread, buttons    │  Belts, ties   │  Counter items │
│         │  POLICY: Bulk buy,  │  POLICY:       │  POLICY:       │
│         │  annual contract    │  Replenish     │  Consignment   │
└─────────┴─────────────────────┴────────────────┴────────────────┘
```

**Application:** Every SKU tagged. Review quarterly. SKUs migrate.

---

## The Buying Process (Disciplined, Not Creative)

### 1. Open-to-Buy (OTB) — The Constraint
```
OTB (₹) = Planned Sales + Planned Ending Inventory - Beginning Inventory - On Order
```
- Calculated **monthly by category**
- **Hard stop.** No exceptions for "great deal" or "supplier pressure"
- 20% reserve for opportunistic buys (end-of-season, bankruptcy lots)

### 2. The Buying Checklist (Every PO)
```
□ Category OTB positive?
□ Minimum 2 quotes (3 for >₹5L)
□ Supplier: Lead time confirmed? Quality history? Financial health?
□ Specs: Fabric test report? Size spec? Labeling compliance?
□ Terms: Payment? Return? Defective %? Delivery schedule?
□ Exit plan: If sells 50% slower, how do we clear?
□ My sign-off required >₹2L
```

### 3. Receiving — The Quality Gate
- **100% count** for A-items, **10% sample** for B, **visual** for C
- **Defective >2% = reject entire lot** (supplier pays return freight)
- **Short shipment = credit note same day**
- **GRN → Inventory → Payable** in same system. No paper lag.

---

## Replenishment Logic

### AX Items (Auto-Reorder)
```
Reorder Point = (Daily Sales × Lead Time Days) + Safety Stock
Safety Stock = 1.65 × σ_demand × √Lead Time  (95% service level)

System: Daily sales feed → Auto PO → Supplier portal → Confirmation
Human touch: Exception review only (stockout, quality, supplier issue)
```

### AY/BY Items (Seasonal/Variable)
- **Pre-season commit:** 70% of forecast (locked 3 months out)
- **In-season top-up:** 20% (based on 2-week sell-through)
- **Clearance trigger:** Week 6 of season < 60% sell-through → Markdown plan

### AZ/BZ/CZ Items (Test/Fashion)
- **Max order:** 4 weeks supply
- **Weekly review:** Sell-through % → Reorder / Markdown / Return
- **Hard exit:** Week 8 → 50% off. Week 12 → 70% off. Week 16 → Donate/Scrap.

---

## Shrinkage Control (Target < 0.5% of Revenue)

| Source | % of Shrink | Prevention |
|---|---|---|
| **Internal theft** | 45% | Split duties, surprise counts, camera + AI, anonymous tip line |
| **Supplier fraud** | 25% | Receiving audits, sealed containers, weight verification |
| **Admin errors** | 20% | Barcode scanning, system-enforced GRN, monthly reconciliation |
| **Damage/obsolescence** | 10% | Proper handling, FIFO enforcement, quarterly clearance |

**Key metric:** `Shrinkage % = (Book Stock - Physical Stock) / Revenue`
- Monthly full count (rotating sections weekly)
- **Variance > 0.2% = immediate investigation**

---

## The Clearance Machine (Turning Mistakes into Cash)

> **First markdown is the cheapest markdown.**

### Markdown Calendar
```
Week 1-4:   Full price (target 60% sell-through)
Week 5-8:   20% off (target 85% cumulative)
Week 9-12:  40% off (target 95% cumulative)
Week 13-16: 60% off (clear remainder)
Week 17+:   Bundle/donate/scrap (tax write-off)
```

### Clearance Channels (in priority order)
1. **Own stores** (preserves brand, captures footfall)
2. **Outlet store** (separate brand perception)
3. **B2B bulk** (exporters, smaller retailers — no brand conflict)
4. **Online marketplaces** (anonymous seller account)
5. **Employee sale** (morale, 70% off)
6. **Donation** (CSR, tax benefit, brand story)

**Rule:** Never let clearance inventory exceed 8 weeks. **Carry cost > recovery value.**

---

## Inventory Metrics Dashboard (Weekly Review)

```
┌─────────────────────────────────────────────────────────────────┐
│                    INVENTORY HEALTH                              │
├──────────────────────────┬────────────┬────────────┬────────────┤
│ METRIC                   │ TARGET     │ WARNING    │ CRITICAL   │
├──────────────────────────┼────────────┼────────────┼────────────┤
│ Overall Turn (annual)    │ > 8x       │ < 6x       │ < 4x       │
│ AX Turn                  │ > 12x      │ < 10x      │ < 8x       │
│ AY/BY Turn               │ > 4x       │ < 3x       │ < 2x       │
│ AZ/BZ Turn               │ > 6x       │ < 4x       │ < 2x       │
│ Stockout % (AX)          │ < 1%       │ > 3%       │ > 5%       │
│ Overstock % (inv > 12wk) │ < 5%       │ > 10%      │ > 15%      │
│ Aging > 6 months (₹)     │ < 2%       │ > 5%       │ > 10%      │
│ Shrinkage %              │ < 0.5%     │ > 0.8%     │ > 1.2%     │
│ GMROI (₹/₹ invested)     │ > 3.0      │ < 2.0      │ < 1.5      │
└──────────────────────────┴────────────┴────────────┴────────────┘
```

**GMROI = (Gross Margin ₹ × Annual Turn) / Average Inventory ₹** — *The single best inventory metric.*

---

## Supplier Collaboration (Vendor Managed Inventory)

**For top 10 suppliers (70% of spend):**
- **Shared forecast:** 12-month rolling, updated monthly
- **Consignment stock:** Supplier owns until scanned at POS (cash flow win)
- **Auto-replenishment:** Supplier sees real-time stock, ships per agreed params
- **Joint business review:** Quarterly — share data, align plans, resolve issues

**Result:** 40% reduction in stockouts, 25% inventory reduction, stronger relationships.

---

## Mistakes Archive

| Year | Mistake | Cost | Root Cause | Fix |
|---|---|---|---|---|
| 1997 | Diwali overbuy (fashion) | ₹35L markdown | No exit plan, ego buying | Hard exit dates, consignment |
| 2001 | Single-source fabric | 6-week stockout | No backup qualified | Dual-source mandate |
| 2008 | ERP migration lost 3 months data | ₹15L + chaos | Big bang cutover | Parallel run 3 months |
| 2014 | Private label over-SKU | ₹50L dead stock | "Build brand" hubris | SKU cap per category |
| 2020 | COVID stock (formal wear) | ₹80L donation | No demand visibility | Scenario planning |

---

## Links

- [[Retail_Fundamentals]] — Context
- [[Cash_Flow_Mastery]] — Inventory = cash
- [[Supplier_Relationships]] — Input side
- [[Scaling_Principles]] — Multi-store inventory
- [[03_Mental_Models/Margin_of_Safety]] — Buying with cushion
- [[07_Decision_Logs/Mistakes_Archive]] — Full post-mortems

---

Tags: #framework #inventory #operations #cash-flow #risk