# Developer/Agency Hiring Guide

> [!IMPORTANT]
> This document helps you find the right development partner for Mecero.
> A wrong hire can cost 6+ months and 2-3x the budget. Be thorough.

---

## Where to Search

### Recommended Platforms

| Platform               | Best For                      | Pros                          | Cons                         |
| ---------------------- | ----------------------------- | ----------------------------- | ---------------------------- |
| **Toptal**             | Senior devs, vetted           | Top 3% screening, guarantees  | Expensive ($80-150+/hr)      |
| **Upwork**             | Flexible budgets              | Large pool, escrow protection | Noisy, many low-quality bids |
| **Arc.dev**            | LatAm talent                  | Timezone-friendly, vetted     | Smaller pool                 |
| **Lemon.io**           | Vetted Eastern European/LatAm | Pre-screened, English fluent  | Limited to their network     |
| **Colombian Agencies** | Local, legal simplicity       | Same timezone, COP billing    | Varies wildly in quality     |

### Colombian-Specific Sources

- [MDE Ventures Network](https://mdeventures.co/)
- [Ruta N Directory](https://www.rutanmedellin.org/)
- LinkedIn: Search "desarrollo web Colombia" or "SvelteKit Colombia"
- Referrals from other founders (best source)

---

## Red Flags to Avoid

### 🚩 During Initial Contact

- [ ] **No portfolio or vague case studies** — If they can't show real work, they're beginners
- [ ] **"We can do everything"** — Specialists beat generalists for this project
- [ ] **Fixed price without questions** — They're either inflating or will cut corners
- [ ] **No discovery call offered** — They don't care about understanding your needs
- [ ] **Immediate availability for a large team** — Good devs are booked 2-4 weeks out

### 🚩 During Technical Evaluation

- [ ] **Can't explain their tech stack choices** — They just copy-paste tutorials
- [ ] **Proposes NoSQL** — Our data model explicitly requires SQL (relational)
- [ ] **No experience with real-time (WebSockets)** — Core requirement for Mecero
- [ ] **Never heard of shadcn/Tailwind** — Out of touch with modern frontend
- [ ] **No experience with payment gateways** — Critical for checkout flow

### 🚩 During Contract Negotiation

- [ ] **Resists repository access** — Code ownership must be yours from Day 1
- [ ] **No milestone-based payments** — You lose leverage if you pay upfront
- [ ] **Vague on IP ownership** — Must be explicit in writing
- [ ] **No communication plan** — Weekly syncs minimum, daily async (Slack/Discord)

---

## Interview Questions (Technical)

> [!TIP]
> Use these to test their depth. A senior dev should answer confidently.

### Architecture

1. "How would you structure the API for multi-role access (Comensal, Mesero, Gerente)?"
    - **Good answer:** Role-based middleware, JWT with claims, separate route groups
    - **Bad answer:** "We'll figure it out as we go"

2. "What's your approach to real-time updates for the waiter dashboard?"
    - **Good answer:** Supabase Realtime or WebSocket with reconnection handling
    - **Bad answer:** "Polling every 5 seconds" (acceptable but not ideal)

3. "How do you handle optimistic UI updates for the order flow?"
    - **Good answer:** Client-side state update immediately, rollback on server error
    - **Bad answer:** "What's optimistic UI?"

### Database

4. "Our users can belong to multiple restaurants over time. How would you model this?"
    - **Good answer:** Global USER table, junction table for Restaurant-User relationships
    - **Bad answer:** Duplicate user per restaurant

5. "How do you handle the 'Order State Machine' (DRAFT → SENT → PAID)?"
    - **Good answer:** Enum column, transition validation in service layer
    - **Bad answer:** String column with free-form values

### Payments

6. "How would you implement split payments to Mecero and the restaurant?"
    - **Good answer:** Payment gateway's marketplace/split feature, or ledger + monthly settlement
    - **Bad answer:** "We'll send the money manually"

---

## Proposal Evaluation Criteria

Score each candidate 1-5 on these dimensions:

| Criteria              | Weight | What to Look For                                        |
| --------------------- | ------ | ------------------------------------------------------- |
| **Technical Fit**     | 30%    | Stack match (Supabase, WebSockets, shadcn-compatible)   |
| **Portfolio Quality** | 20%    | Similar projects (ordering apps, dashboards, real-time) |
| **Communication**     | 20%    | Response speed, English clarity, proactive questions    |
| **Process Maturity**  | 15%    | Sprints, demos, staging environments, version control   |
| **Price-Value**       | 15%    | Not cheapest, but justified by quality                  |

---

## Contract Must-Haves

> [!CAUTION]
> Never start work without these clauses in writing.

- [ ] **IP Assignment:** "All code, designs, and documentation produced are the exclusive property of Vanguardia Tech Solutions S.A.S."
- [ ] **Repository Access:** "Client shall have full administrative access to all repositories from Day 1."
- [ ] **Milestone Payments:** Payment tied to deliverables, not time elapsed
- [ ] **Termination Clause:** Either party can terminate with 14-day notice, code delivered up to last paid milestone
- [ ] **Confidentiality:** NDA covering business logic, pricing, and user data
- [ ] **Warranty Period:** 30-60 days post-launch for bug fixes at no extra cost

---

## Recommended Hiring Process

### Phase 1: Screening (1 week)

1. Post job on 2-3 platforms
2. Collect proposals (expect 10-30)
3. Filter by:
    - Relevant portfolio
    - Clear pricing model
    - Stack familiarity

### Phase 2: Technical Eval (1 week)

1. Send PRD + Data Model to shortlist (3-5 candidates)
2. 30-min video call with technical questions above
3. Ask for a mini-proposal: "How would you approach the MVP?"

### Phase 3: Paid Trial (1-2 weeks)

1. Select top 1-2 candidates
2. Pay for a small scoped task (e.g., set up Supabase schema, create one screen)
3. Evaluate:
    - Code quality
    - Communication frequency
    - Deadline adherence

### Phase 4: Contract (1 week)

1. Negotiate final terms
2. Sign contract
3. Onboard to tools (GitHub, Slack, Supabase)

---

## Budget Expectations (Colombia 2026)

| Profile                  | Hourly (COP)        | Monthly Retainer (Full-Time) |
| ------------------------ | ------------------- | ---------------------------- |
| Junior Dev               | $40,000 - $70,000   | $4M - $7M                    |
| Mid-Level Dev            | $80,000 - $120,000  | $8M - $12M                   |
| Senior Dev               | $150,000 - $250,000 | $15M - $25M                  |
| Agency Team (2-3 people) | —                   | $20M - $40M                  |

> [!NOTE]
> These are rough estimates. Quality varies more than price.
> A $15M senior might deliver 3x the value of a $7M junior.
