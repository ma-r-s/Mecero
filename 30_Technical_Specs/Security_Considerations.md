# Security Considerations

## 1. QR Code Abuse Prevention

### The Threat

A malicious user could photograph a table's QR code and place fake orders remotely, causing:

- Operational disruption (kitchen prepares unwanted food)
- Financial loss (refunds, wasted inventory)
- Reputation damage

### Mitigations (MVP)

#### 1.1. Waiter Approval Gate

All incoming orders appear on the Waiter Dashboard. The waiter can:

- **Accept:** Order goes to kitchen.
- **Reject:** Order is cancelled, user sees "Order rejected by staff."

This is the primary defense. The human middleware catches suspicious orders.

#### 1.2. Anomaly Detection Alerts

The system monitors order patterns and alerts the waiter when thresholds are breached:

| Trigger      | Threshold                    | Alert Message                            |
| ------------ | ---------------------------- | ---------------------------------------- |
| Order Volume | > 5 orders in 10 minutes     | "⚠️ Unusual activity at Table X"         |
| Order Value  | > $500,000 COP in 15 minutes | "⚠️ High-value orders at Table X"        |
| Rapid Fire   | > 3 orders in 60 seconds     | "⚠️ Possible automated abuse at Table X" |

The waiter can then physically verify the table before accepting orders.

### Out of Scope for MVP

- Dynamic/rotating QR codes
- Geolocation verification
- Wi-Fi network binding
- Session-to-table hard locking

These may be considered for V2 if abuse becomes prevalent.

---

## 2. Data Privacy

### Consent

- Users must accept data policy before checkout (checkbox).
- Email and phone are captured only for invoice/receipt purposes.

### Data Retention

- Session data expires after 24 hours of inactivity.
- Order history is retained for legal/accounting purposes.

---

## 3. Payment Security

### No Card Storage

Mecero does NOT store credit card numbers. All payment processing is delegated to:

- **Wompi** (or Bold/PayU) for card transactions.
- Native Apple Pay / Google Pay flows.

### Refunds

- Digital refunds are initiated via payment gateway API.
- Cash refunds are manual and logged as `REFUND: Manual (Cash)`.
