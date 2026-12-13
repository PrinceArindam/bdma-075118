# Assignment 2 — Two Business Problems, Analysed With Queries (Café Orders)

## 1. Choose and Check the Data

- **Source & Licence:** Synthetic (made-up) café order dataset (`raw_cafe_orders.json`) created for academic coursework; no external or restricted license applies.
- **Period:** November 1, 2026 to November 11, 2026 (`order_date` values from `2026-11-01` to `2026-11-11`).
- **Record Meaning:** Each document in `cafe_orders.orders` represents one individual café order transaction across beverages, food, and bakery items (`ORD-201` through `ORD-222`).
- **Relationships:** Single-collection transactional dataset (`cafe_orders.orders`) where each order document is self-contained with its item name, category, fulfillment channel, preparation duration, ticket amount, status, and order date.

### Field Definitions (Data Dictionary)

| Field Name | Definition | Data Type | Units | Allowed Values | Missing Allowed? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `order_id` | Unique identifier for each café order | String | N/A | Format `ORD-XXX` (`ORD-201`–`ORD-222`) | No |
| `item_name` | Name of the ordered menu item | String | N/A | Non-empty item name | No |
| `category` | Menu group of the ordered item | String | N/A | `Beverage`, `Food`, `Bakery` | No |
| `channel` | How the order was fulfilled | String | N/A | `Delivery`, `Dine-In`, `Takeaway` | No |
| `prep_mins` | Time taken to prepare the order | Number (Integer) | Minutes (`mins`) | Positive integer (`> 0`) | No |
| `amount_inr` | Order price charged to customer | Number (Integer) | INR (`₹`) | Positive number (`> 0`) | No |
| `status` | Fulfillment outcome of the order | String | N/A | `completed`, `cancelled` | No |
| `order_date` | Date order was placed | String (`YYYY-MM-DD`) | Days | Valid date (`2026-11-01`–`2026-11-11`) | No |

### Quality Checklist & Cleaning Evidence

Raw import started with **22 documents** in `cafe_orders.orders`. Two quality issues were found and fixed in `mongosh`:

1. **Case inconsistency in `status`:** `ORD-218` had `status: "Completed"` instead of lowercase `"completed"`.
   - *Fix:* Standardized to `"completed"` (`matchedCount: 1, modifiedCount: 1`).
2. **String type in `amount_inr`:** `ORD-222` had `amount_inr: "160"` (string) instead of numeric `160`.
   - *Fix:* Updated `amount_inr` to integer `160` (`matchedCount: 1, modifiedCount: 1`).
3. **Duplicates, orphan keys, and impossible values:** Checked for duplicate `order_id`s, missing required fields, and non-positive `prep_mins` or `amount_inr`—none found (`0` removed; **22 clean documents** remain).

```javascript
use("cafe_orders");
db.orders.updateMany({ status: "Completed" }, { $set: { status: "completed" } });
db.orders.updateOne({ order_id: "ORD-222" }, { $set: { amount_inr: 160 } });
```

---

## 2. Frame Two Business Problems

### Problem 1: Fulfillment Channel Preparation Bottleneck
- **Stakeholder:** Café Operations Manager
- **Decision:** Whether to adjust kitchen/bar workflow or prep-time estimates for specific fulfillment channels
- **Population:** Completed café orders (`status: "completed"`, 19 orders out of 22 total)
- **Relevant Period:** November 1–11, 2026
- **Metric:** Mean preparation time (`avg_prep_mins`, in minutes) grouped by `channel`
- **Key Fields Used:** `status`, `channel`, `prep_mins`

### Problem 2: High-Cancellation Channel Risk
- **Stakeholder:** Café General Manager / Operations Lead
- **Decision:** Whether to intervene on a fulfillment channel whose cancellation rate crosses a `>= 20.0%` alert threshold (chosen because a 1-in-5 or higher cancellation rate indicates material operational friction rather than rare one-off cancellations)
- **Population:** All café orders in the dataset (22 orders across `Delivery`, `Dine-In`, and `Takeaway`)
- **Relevant Period:** November 1–11, 2026
- **Metric:** Cancellation rate (`cancellation_rate_pct` = `cancelled_orders / total_orders * 100`, in `%`) per `channel`, evaluated against a `>= 20.0%` threshold
- **Key Fields Used:** `channel`, `status`

---

## 3. Analyse With Queries & Reconcile Results

### Query 1 (Problem 1 — Average Prep Time by Channel for Completed Orders)
```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $group: {
      _id: "$channel",
      order_count: { $sum: 1 },
      avg_prep_mins: { $avg: "$prep_mins" }
    }
  },
  { $sort: { avg_prep_mins: -1 } }
]);
```
- **Stage Order & Explanation:**
  1. `$match`: Keeps only `completed` orders so cancelled orders do not distort completed prep times.
  2. `$group`: Groups by `$channel`, counts orders (`order_count`), and computes average preparation duration in minutes (`avg_prep_mins`).
  3. `$sort`: Sorts channels from highest to lowest average prep time (`-1`).
- **Units, Numerator & Denominator:** `avg_prep_mins` is in **minutes**; numerator is the sum of `prep_mins` for completed orders in that channel, and denominator is `order_count` (number of completed orders in that channel).
- **Output:**
  - `Delivery`: `order_count: 7`, `avg_prep_mins: 21.714285714285715` (~21.7 min)
  - `Dine-In`: `order_count: 6`, `avg_prep_mins: 8.666666666666666` (~8.7 min)
  - `Takeaway`: `order_count: 6`, `avg_prep_mins: 6.5` (6.5 min)
- **Reconciliation:** `7 + 6 + 6 = 19` completed orders. Across all 22 records, 3 orders (`ORD-205`, `ORD-208`, `ORD-215`) have `status: "cancelled"`, so `19 + 3 = 22` total documents—exact match with the cleaned collection.

### Query 2 (Problem 2 — Cancellation Rate by Channel Across All Orders)
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$channel",
      total_orders: { $sum: 1 },
      cancelled_orders: {
        $sum: { $cond: [{ $eq: ["$status", "cancelled"] }, 1, 0] }
      }
    }
  },
  {
    $project: {
      _id: 0,
      channel: "$_id",
      total_orders: 1,
      cancelled_orders: 1,
      cancellation_rate_pct: {
        $round: [
          { $multiply: [{ $divide: ["$cancelled_orders", "$total_orders"] }, 100] },
          1
        ]
      }
    }
  },
  { $sort: { cancellation_rate_pct: -1 } }
]);
```
- **Stage Order & Explanation:**
  1. `$group`: Groups all orders by `$channel`, counting `total_orders` and summing `1` for each order where `status` equals `"cancelled"`.
  2. `$project`: Formats output fields and calculates `cancellation_rate_pct` rounded to 1 decimal place. 3. `$sort`: Ranks channels from highest to lowest cancellation rate (`-1`).
- **Units, Numerator & Denominator:** `cancellation_rate_pct` is in **percentage (`%`)**; numerator is `cancelled_orders` in the channel, and denominator is `total_orders` in that same channel.
- **Output:**
  - `Delivery`: `total_orders: 10`, `cancelled_orders: 3`, `cancellation_rate_pct: 30`
  - `Takeaway`: `total_orders: 6`, `cancelled_orders: 0`, `cancellation_rate_pct: 0`
  - `Dine-In`: `total_orders: 6`, `cancelled_orders: 0`, `cancellation_rate_pct: 0`
- **Reconciliation:** `10 + 6 + 6 = 22` total orders, and `3 + 0 + 0 = 3` cancelled orders (matching the 3 cancelled records in the dataset).

---

## 4. Interpret Each Answer

### Interpretation — Problem 1
- **Finding & Business Meaning:** Completed `Delivery` orders average ~21.7 minutes to prepare, roughly 2.5× as long as `Dine-In` (~8.7 minutes) and ~3.3× as long as `Takeaway` (6.5 minutes).
- **Supported Recommendation:** Review `Delivery` order staging, packing, and prep sequencing to identify why delivery prep averages over 21 minutes compared with single-digit minutes for `Takeaway` and `Dine-In`.
- **Limitations & Observation vs. Assumption:** *Observation:* Completed `Delivery` orders in this sample have a higher mean `prep_mins` than `Dine-In` and `Takeaway`. *Assumption / Limitation:* This does not by itself prove what caused the longer prep time (e.g., batching, item mix, or rider handoff timing), and the sample covers only 22 orders over 11 days.

### Interpretation — Problem 2
- **Finding & Business Meaning:** `Delivery` has a `30.0%` cancellation rate (`3` of `10` orders), exceeding the `>= 20.0%` threshold, whereas `Takeaway` (`0.0%`, `0/6`) and `Dine-In` (`0.0%`, `0/6`) have no cancellations in this dataset.
- **Supported Recommendation:** Audit cancelled `Delivery` orders (`ORD-205`, `ORD-208`, `ORD-215`) to check whether cancellations align with long wait times, item availability, or delivery workflow issues.
- **Limitations & Observation vs. Assumption:** *Observation:* All 3 recorded cancellations in the dataset occur under `Delivery` (`30.0%`). *Assumption / Limitation:* A `30.0%` rate on 10 delivery orders is a small sample and does not establish a causal link between prep time and cancellations without cancellation reason codes and a larger sample.

Note: Because this dataset has only 22 orders over 11 days, percentages like 30% on 10 delivery orders are directional findings from a small sample rather than broad statistical proof.

---

## 5. AI Usage Disclosure
- Used an AI assistant to help structure the synthetic café order dataset, cleaning steps, aggregation pipelines, and report layout; all commands were executed and verified directly in MongoDB Compass (`mongosh`).
