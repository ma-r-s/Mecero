# Technical Decisions (MVP)

## Real-Time Communication

- **WebSocket** for waiter dashboard notifications.
- Audio ding on new order arrival.

## Kitchen Integration

- **Human Middleware:** Waiter manually types orders into legacy POS.
- No direct thermal printer integration for MVP.

## Tip Handling

- Tips collected by Mecero are passed to restaurant.
- Tip distribution to staff is restaurant's responsibility.

## Payment Failure Handling

- If digital payment fails after food is served:
    - Alert waiter: "Payment Failed at Table X - Collect $Y in cash."
    - Waiter must manually close the order as `FORCED_CASH`.

## Proof of Payment

- **On-Screen:** "Thank You" screen with order summary.
- **Email:** Automatic email receipt sent to user (if email provided).

## Internationalization

_To be defined._
