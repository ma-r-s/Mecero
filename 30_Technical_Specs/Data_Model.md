# Mecero MVP - Data Model

## Entity Relationship Diagram

```mermaid
erDiagram
    RESTAURANT ||--o{ TABLE : "has"
    RESTAURANT ||--o{ STAFF : "employs"
    RESTAURANT ||--o{ MENU_ITEM : "offers"
    RESTAURANT ||--o{ LEDGER_ENTRY : "owes"

    STAFF ||--o{ TABLE : "assigned_to"

    TABLE ||--o{ ORDER : "hosts"

    SESSION ||--o{ ORDER : "places"
    SESSION }o--o| USER : "belongs_to"

    ORDER ||--|{ ORDER_ITEM : "contains"
    ORDER ||--o| PAYMENT : "paid_by"
    ORDER ||--o| INVOICE_REQUEST : "generates"

    MENU_ITEM ||--o{ ORDER_ITEM : "referenced_by"

    RESTAURANT {
        uuid id PK
        string name
        string nit
        string logo_url
        boolean is_active
        int fee_b2b_unitario "COP per order"
        int cap_mensual_max "COP monthly cap"
        int priority_fee "COP charged to user"
        enum service_status "OPEN, PAUSED, CLOSED"
        string wait_time_label "Normal, Alto, Demorado"
        timestamp created_at
    }

    TABLE {
        uuid id PK
        uuid restaurant_id FK
        string number "Mesa 5"
        string zone "Terraza, Interior"
        uuid assigned_staff_id FK
        string qr_code_url
    }

    STAFF {
        uuid id PK
        uuid restaurant_id FK
        string first_name
        string last_name
        string photo_url
        enum role "WAITER, MANAGER"
        boolean is_active
        string color_tag "Hex for KDS"
        string pin "4-digit for re-auth"
    }

    SESSION {
        uuid id PK
        string device_fingerprint "Browser ID"
        uuid user_id FK "nullable"
        timestamp created_at
        timestamp last_active_at
    }

    USER {
        uuid id PK
        string phone "3xxxxxxxxx"
        string email
        string name
        string password_hash "nullable for guests"
        boolean data_consent
        timestamp created_at
    }

    MENU_ITEM {
        uuid id PK
        uuid restaurant_id FK
        string category "Entradas, Bebidas, Postres"
        string name
        string description
        int price_final "COP including tax"
        enum tax_type "NONE, IMPOCONSUMO_8, IVA_19"
        string image_url
        boolean is_available
        string printer_station "KITCHEN_HOT, BAR"
    }

    ORDER {
        uuid id PK
        uuid table_id FK
        uuid session_id FK
        enum status "OPEN, PAYMENT_REQUESTED, PAID, CANCELLED"
        enum closure_type "NORMAL, FORCED_CASH, WRITTEN_OFF"
        int subtotal "COP"
        int tax_total "COP"
        int tip_amount "COP"
        int priority_fee "COP"
        int grand_total "COP"
        timestamp created_at
        timestamp paid_at
    }

    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid menu_item_id FK
        int quantity
        int unit_price "COP snapshot"
        string notes "Sin cebolla"
        enum status "DRAFT, SENT, IN_KITCHEN, SERVED, CANCELLED"
        timestamp sent_at
    }

    PAYMENT {
        uuid id PK
        uuid order_id FK
        enum method "CARD, PSE, APPLE_PAY, CASH"
        enum status "PENDING, SUCCESS, FAILED, REFUNDED"
        string gateway_tx_id "Wompi/Bold reference"
        int amount "COP"
        timestamp created_at
    }

    INVOICE_REQUEST {
        uuid id PK
        uuid order_id FK
        enum type "DIGITAL, PHYSICAL, ELECTRONIC"
        string email
        string razon_social "nullable"
        string nit "nullable"
        enum status "PENDING, SENT, ARCHIVED"
        timestamp created_at
    }

    LEDGER_ENTRY {
        uuid id PK
        uuid restaurant_id FK
        uuid order_id FK
        enum fee_type "B2B, PRIORITY_PASSTHROUGH"
        int amount "COP"
        enum collection_status "COLLECTED_DIGITAL, PENDING_CASH"
        timestamp created_at
    }
```

---

## Entity Descriptions

### RESTAURANT

The tenant. Each restaurant is a separate business using Mecero.

| Column             | Type    | Description                                  |
| ------------------ | ------- | -------------------------------------------- |
| `id`               | UUID    | Primary Key                                  |
| `name`             | String  | Restaurant name                              |
| `nit`              | String  | Colombian tax ID                             |
| `logo_url`         | String  | Logo for branding                            |
| `is_active`        | Boolean | If false, restaurant is suspended (no login) |
| `fee_b2b_unitario` | Int     | COP charged to restaurant per order          |
| `cap_mensual_max`  | Int     | Max COP Mecero can charge per month          |
| `priority_fee`     | Int     | COP charged to end-user per order            |
| `service_status`   | Enum    | OPEN, PAUSED (panic button), CLOSED          |
| `wait_time_label`  | String  | Display text for wait times                  |

---

### TABLE

Physical table in the restaurant.

| Column              | Type   | Description                            |
| ------------------- | ------ | -------------------------------------- |
| `id`                | UUID   | Primary Key                            |
| `restaurant_id`     | UUID   | FK to RESTAURANT                       |
| `number`            | String | Human-readable name ("Mesa 5")         |
| `zone`              | String | Optional zone grouping                 |
| `assigned_staff_id` | UUID   | FK to STAFF (current shift assignment) |
| `qr_code_url`       | String | URL encoded in the QR                  |

---

### STAFF

Waiters and Managers.

| Column          | Type    | Description                                        |
| --------------- | ------- | -------------------------------------------------- |
| `id`            | UUID    | Primary Key                                        |
| `restaurant_id` | UUID    | FK to RESTAURANT                                   |
| `first_name`    | String  | For welcome screen                                 |
| `last_name`     | String  |                                                    |
| `photo_url`     | String  | For welcome screen                                 |
| `role`          | Enum    | WAITER or MANAGER                                  |
| `is_active`     | Boolean | Toggle for shifts                                  |
| `color_tag`     | String  | Optional color for KDS identification              |
| `pin`           | String  | 4-digit PIN for re-authentication after inactivity |

---

### SESSION

Anonymous browser session. Links device to orders.

| Column               | Type      | Description                        |
| -------------------- | --------- | ---------------------------------- |
| `id`                 | UUID      | Primary Key                        |
| `device_fingerprint` | String    | Browser fingerprint for continuity |
| `user_id`            | UUID      | FK to USER (nullable for guests)   |
| `created_at`         | Timestamp |                                    |
| `last_active_at`     | Timestamp | For session timeout logic          |

---

### USER

Registered user (P1 for MVP, but schema is ready).

| Column          | Type    | Description                   |
| --------------- | ------- | ----------------------------- |
| `id`            | UUID    | Primary Key                   |
| `phone`         | String  | Unique identifier (10 digits) |
| `email`         | String  | For invoices                  |
| `name`          | String  |                               |
| `password_hash` | String  | Nullable for guest-first flow |
| `data_consent`  | Boolean | Required before data capture  |

---

### MENU_ITEM

Products offered by the restaurant.

| Column            | Type    | Description                                 |
| ----------------- | ------- | ------------------------------------------- |
| `id`              | UUID    | Primary Key                                 |
| `restaurant_id`   | UUID    | FK to RESTAURANT                            |
| `category`        | String  | Grouping (Entradas, Bebidas, Postres)       |
| `name`            | String  | Display name                                |
| `description`     | String  |                                             |
| `price_final`     | Int     | Price in COP (tax included)                 |
| `tax_type`        | Enum    | NONE, IMPOCONSUMO_8, IVA_19                 |
| `image_url`       | String  |                                             |
| `is_available`    | Boolean | Toggle for out-of-stock (Waiter or Manager) |
| `printer_station` | String  | Routing for kitchen tickets                 |

---

### ORDER

A single checkout session (one user's tab at a table). Multiple ORDERs can exist for the same TABLE (one per device/session). Waiter view groups orders by TABLE.

| Column         | Type      | Description                                                                 |
| -------------- | --------- | --------------------------------------------------------------------------- |
| `id`           | UUID      | Primary Key                                                                 |
| `table_id`     | UUID      | FK to TABLE                                                                 |
| `session_id`   | UUID      | FK to SESSION                                                               |
| `status`       | Enum      | OPEN, PAYMENT_REQUESTED, PAID, CANCELLED                                    |
| `closure_type` | Enum      | NORMAL (paid), FORCED_CASH (waiter assumed cash), WRITTEN_OFF (dine & dash) |
| `subtotal`     | Int       | Sum of items before tax                                                     |
| `tax_total`    | Int       | Calculated tax                                                              |
| `tip_amount`   | Int       | Voluntary tip                                                               |
| `priority_fee` | Int       | Mecero's B2C fee                                                            |
| `grand_total`  | Int       | Final amount charged                                                        |
| `paid_at`      | Timestamp | When payment succeeded                                                      |

---

### ORDER_ITEM

Line items within an order.

| Column         | Type      | Description                                |
| -------------- | --------- | ------------------------------------------ |
| `id`           | UUID      | Primary Key                                |
| `order_id`     | UUID      | FK to ORDER                                |
| `menu_item_id` | UUID      | FK to MENU_ITEM                            |
| `quantity`     | Int       |                                            |
| `unit_price`   | Int       | Snapshot of price at order time            |
| `notes`        | String    | "Sin cebolla"                              |
| `status`       | Enum      | DRAFT, SENT, IN_KITCHEN, SERVED, CANCELLED |
| `sent_at`      | Timestamp | When user clicked "Enviar Pedido"          |

---

### PAYMENT

Payment transaction record.

| Column          | Type   | Description                        |
| --------------- | ------ | ---------------------------------- |
| `id`            | UUID   | Primary Key                        |
| `order_id`      | UUID   | FK to ORDER                        |
| `method`        | Enum   | CARD, PSE, APPLE_PAY, CASH         |
| `status`        | Enum   | PENDING, SUCCESS, FAILED, REFUNDED |
| `gateway_tx_id` | String | Reference from Wompi/Bold          |
| `amount`        | Int    | COP                                |

---

### INVOICE_REQUEST

Tracks invoice requests from checkout.

| Column         | Type   | Description                   |
| -------------- | ------ | ----------------------------- |
| `id`           | UUID   | Primary Key                   |
| `order_id`     | UUID   | FK to ORDER                   |
| `type`         | Enum   | DIGITAL, PHYSICAL, ELECTRONIC |
| `email`        | String | For digital/electronic        |
| `razon_social` | String | For electronic invoice        |
| `nit`          | String | For electronic invoice        |
| `status`       | Enum   | PENDING, SENT, ARCHIVED       |

---

### LEDGER_ENTRY

Tracks fees owed by/to restaurant for B2B billing.

| Column              | Type | Description                                                                                 |
| ------------------- | ---- | ------------------------------------------------------------------------------------------- |
| `id`                | UUID | Primary Key                                                                                 |
| `restaurant_id`     | UUID | FK to RESTAURANT                                                                            |
| `order_id`          | UUID | FK to ORDER                                                                                 |
| `fee_type`          | Enum | B2B (restaurant owes Mecero), PRIORITY_PASSTHROUGH (restaurant collected cash, owes Mecero) |
| `amount`            | Int  | COP                                                                                         |
| `collection_status` | Enum | COLLECTED_DIGITAL (Mecero got it via split), PENDING_CASH (restaurant owes)                 |
