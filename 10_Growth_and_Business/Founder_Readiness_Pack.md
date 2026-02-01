# Founder's Readiness Pack (The "Trap")

**Status:** DO NOT hire a developer until these 3 documents are complete.

## 1. The Master Data Schema (The "Spreadsheet of Truth")

_Why: Developers assume data is clean. In food service, data is messy. You need to prove you can standardize it._

**Assignment:** create a Spreadsheet with these EXACT columns and fill it for 5 items from 3 different restaurants (e.g., A Burger place, A Sushi place, A Coffee place).

| Field Name         | Type      | Description               | Example Data                                      |
| :----------------- | :-------- | :------------------------ | :------------------------------------------------ |
| `item_sku`         | String    | Unique ID from their POS  | `BURGER-001`                                      |
| `item_name`        | String    | Customer facing name      | "Corralisima 3/4"                                 |
| `base_price`       | Currency  | Price before tax          | `25000`                                           |
| `tax_class`        | Enum      | **CRITICAL for Colombia** | `IMPOCONSUMO_8` or `IVA_19`                       |
| `modifier_group_1` | Array     | Required choice           | `["Termino Medio", "Tres Cuartos", "Bien Asada"]` |
| `modifier_group_2` | Array     | Optional Add-ons          | `["Tocineta +$3000", "Queso +$2000"]`             |
| `printer_station`  | String    | Where does this print?    | `KITCHEN_HOT` vs `BAR_DRINKS`                     |
| `availability`     | TimeRange | When can this be sold?    | `12:00-22:00`                                     |

> **The Trap:** If they can't fill this out for "Half-and-half Pizza" (Mitad Pollo, Mitad Champiñones) where the price depends on the more expensive half, they aren't ready to build software.

---

## 2. The Transaction State Machine

_Why: "The user orders food" is not a spec. You need to define the unhappy paths._

**Assignment:** Draw a flowchart (on paper is fine) answering these specific "What If" scenarios:

1.  **The "Ghost" Order:** User pays via PSE (Bank Transfer). Money leaves their bank. Internet flickers. App doesn't get the confirmation webhook for 5 minutes.
    - _Question:_ Does the kitchen start cooking? Does the user see "Pending"?
2.  **The "Partial" Reject:** User orders 1 Burger (Vendor A) and 1 Coffee (Vendor B).
    - Vendor A accepts.
    - Vendor B is out of coffee and rejects.
    - _Question:_ Do you auto-refund the coffee? Do you cancel the whole order?
3.  **The Printer Fail:** The kitchen printer runs out of paper.
    - _Question:_ How does the cook know there is an order? Do they have a tablet backup? Does the managers phone buzz?

---

## 3. The Hardware Topology Map

_Why: Software runs on hardware. If you don't know the hardware, the software will fail._

**Assignment:** Go to the food court and map this out physically.

- **Connectivity:**
    - Is there a dedicated "Commercial Wi-Fi"?
    - Speed test result at the furthest table from the router: **\_\_** Mbps.
- **Power:**
    - Does every table have a power outlet? (Users won't order if phone is dead).
    - Does every kitchen stall have a free ethernet port near the pickup counter?
- **The "Hole":**
    - Is there a "dead zone" for 4G/5G in the back of the kitchens? (Walk in and check).

---

## 4. The "Middleware" Strategy

_Why: Direct integration with legacy POS is a lie. You need a bridge._

**Assignment:** Find out which POS systems are present.

- Go to the target food court.
- Buy a gum/soda at 5 different places.
- Look at the receipt. It usually says "Printed by ICG", "Systienda", "Siigo", "Oracle Micros".
- **List them:**
    1.  ***
    2.  ***
    3.  ***
    4.  ***
    5.  ***

> _If 3 out of 5 are different, you have a massive integration problem._
