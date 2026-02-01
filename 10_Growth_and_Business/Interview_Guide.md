# The "Wolf in Sheep's Clothing" Interview Guide

**For: Non-Technical Founders interviewing Dev Shops**
**Goal: Expose "Yes Men" who will take your money and build a broken product.**

## Instructions for the Founder

Ask these exact questions. Do not settle for "Yes, we can do that." You are looking for them to tell you **"That is hard, and here is why."** If they say everything is easy, **RUN**.

---

## Phase 1: The "Offline" Trap

**Question:** "The food court has terrible Wi-Fi. What exact technology stack do you use to ensure a waiter can still take an order if the internet cuts out for 30 seconds?"

| 🚩 Red Flag Answer                                       | ✅ Green Flag Answer                                                                                                                                                                                                                                                   |
| :------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "We will use a PWA with caching, it's standard." (Vague) | "We use **Optimistic UI** with a local database (like PouchDB or SQLite). The order is saved on the device first. If the net is down, we queue the request and sync it automatically when it reconnects. However, we **cannot** process credit card payments offline." |
| "Don't worry, 4G is usually fine aside from Wi-Fi."      | "We need to design a 'Conflict Resolution' strategy. If two wait staff modify the same table orders while offline, which one wins? We usually use a 'Last Write Wins' or a detailed audit log."                                                                        |

## Phase 2: The "Printer" Nightmare

**Question:** "We need orders to print in the kitchen automatically. How do you handle printing from a web app on an iPad to a thermal printer?"

| 🚩 Red Flag Answer                   | ✅ Green Flag Answer                                                                                                                                                                                                                               |
| :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "We just send a PDF to the printer." | "Browsers sandbox print commands, so you can't just 'print' silently. We will need a **Print Server** (like a Raspberry Pi or a localized service) on the network, or we use a specific protocol like **WebUSB** or **Star Micronics CloudPRNT**." |
| "That's easy, standard Bluetooth."   | "Bluetooth on web is unstable on iOS. We recommend intelligent printers that pull tickets from the server (Cloud Print), strictly ethernet cabling, or a native wrapper app just for the kitchen display."                                         |

## Phase 3: The "Money" Question

**Question:** "We want to use a single QR code for the table, but the money needs to go to 3 different restaurants. How exactly do you handle the tax retention (Retefuente)?"

| 🚩 Red Flag Answer                      | ✅ Green Flag Answer                                                                                                                                                                                                                                                                                                                                  |
| :-------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "We just use Stripe/Bold and split it." | "This is a legal minefield. If the money hits your account first, you owe the taxes. We need to use a gateway that supports **Split Payments at the API level** (like Wompi's `transfer_reference` or Stripe Connect) so the money goes directly to the restaurant's merchant ID. You should consult your accountant before we write a line of code." |
| "We'll build a wallet system."          | "Building a wallet makes you a Fintech. Do you have the compliance budget for that? Let's stick to passthrough payments."                                                                                                                                                                                                                             |

## Phase 4: The Maintainability Test

**Question:** "I want to own the code. If I fire you in 6 months, what do you give me?"

| 🚩 Red Flag Answer                      | ✅ Green Flag Answer                                                                                                                                                                                                                                                    |
| :-------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "We give you the source code zip file." | "We set up a Github repository **in your name** from Day 1. You have full admin access. We also provide a Docker-based deployment guide so any developer can spin up the project in 15 minutes. We use standard frameworks (React/Node/Postgres), nothing proprietary." |

---

## The "Secret Weapon" Question

**Question:** "What is the biggest technical risk in this project that could delay us by 2 months?"

- **Bad Answer:** "Nothing, it's a standard app." (They are lying).
- **Good Answer:** "Integration with the restaurants' legacy POS systems. They will likely refuse to give us API access, and we might have to build a 'scraper' or non-standard integration, which will break often."
