# Pre-Development Checklist: Missing Artifacts

> [!NOTE]
> **Purpose:** Everything that must be decided/created BEFORE hiring a developer.
> Without these, the developer will "guess" and you'll waste money on revisions.

---

## 1. BRAND & VISUAL IDENTITY

### 1.1. Logo & Brand Assets

- [ ] **Logo** (SVG, multiple sizes) — Appears everywhere: app header, QR codes, emails, invoices
- [ ] **Favicon** (ICO, 32x32) — Browser tab identity
- [ ] **App Icon** (512x512 PNG) — For PWA "Add to Home Screen"

**Resources:**

- [Logoipsum](https://logoipsum.com/) - Placeholder logos
- [Figma](https://figma.com) - Design tool
- [Realtime Colors](https://realtimecolors.com/) - Preview brand colors in UI

---

### 1.2. Color Palette

- [ ] **Primary Color** (e.g., `#FF6B00`) — Buttons, links, CTAs
- [ ] **Secondary Color** — Accents, highlights
- [ ] **Semantic Colors** — Success (green), Warning (yellow), Error (red)
- [ ] **Dark Mode Palette** — All above colors for dark backgrounds

**Resources:**

- [Coolors](https://coolors.co/) - Palette generator
- [shadcn Themes](https://ui.shadcn.com/themes) - Preview colors in real components
- [Realtime Colors](https://realtimecolors.com/) - See colors applied to a real page

---

### 1.3. Typography

- [ ] **Primary Font** (Headings) — Brand personality
- [ ] **Body Font** — Readability
- [ ] **Monospace Font** (optional) — Prices, order numbers

**Resources:**

- [Google Fonts](https://fonts.google.com/) - Free, web-optimized fonts
- [Fontpair](https://fontpair.co/) - Font pairing suggestions

---

### 1.4. Iconography Style

- [ ] **Icon Set** (Lucide, Heroicons, Phosphor) — Consistent visual language
- [ ] **Icon Weight/Style** (Outline, Solid, Duotone) — Matches brand tone

**Resources:**

- [Lucide](https://lucide.dev/) - Default for shadcn
- [Heroicons](https://heroicons.com/) - Tailwind-native
- [Phosphor](https://phosphoricons.com/) - Flexible weights

---

## 2. UX & WIREFRAMES

### 2.1. User Flow Diagrams

- [ ] **Comensal Flow** (Scan → Order → Pay) — Visual map of happy path
- [ ] **Mesero Flow** (Login → Dashboard → Confirm) — Prevents scope creep
- [ ] **Gerente Flow** (Staff CRUD, Menu CRUD) — Clarifies admin scope

**Resources:**

- [FigJam](https://www.figma.com/figjam/) - Flowchart tool
- [Whimsical](https://whimsical.com/) - Quick flow diagrams
- [Miro](https://miro.com/) - Collaborative whiteboard

---

### 2.2. Wireframes / Mockups

- [ ] **Comensal Screens** (5-10 screens) — Shows exact layout expectations
- [ ] **Mesero Dashboard** (2-3 screens) — Prevents "I imagined it differently"
- [ ] **Gerente Admin** (3-5 screens) — Clarifies CRUD interfaces

**Resources:**

- [Figma](https://figma.com) - Industry standard
- [shadcn Blocks](https://ui.shadcn.com/blocks) - Pre-built UI patterns
- [V0.dev](https://v0.dev/) - AI-generated UI components

---

### 2.3. Component Specifications

- [ ] **Button States** (Primary, Secondary, Disabled, Loading) — Consistent interaction patterns
- [ ] **Form Inputs** (Text, Select, Checkbox, Radio) — Validation feedback
- [ ] **Cards** (Menu Item, Order Summary, Staff Profile) — Reusable patterns
- [ ] **Modals** (Confirmation, Payment, Error) — Overlay behavior

**Resources:**

- [shadcn Docs](https://ui.shadcn.com/) - Component library
- [Storybook](https://storybook.js.org/) - Document components (dev will set up)

---

## 3. BUSINESS DECISIONS

### 3.1. Pricing & Fees (Exact Numbers)

- [ ] **Priority Fee** (e.g., $800 COP) — Hardcoded in checkout flow
- [ ] **B2B Fee per Order** (e.g., $2,000 COP) — Ledger calculations
- [ ] **Monthly Cap** (e.g., $350,000 COP) — Billing engine logic
- [ ] **High Bill Alert Threshold** (e.g., $200,000 COP) — Waiter alert trigger

---

### 3.2. Legal Documents

- [ ] **Privacy Policy** (Spanish) — Required before data capture (checkbox)
- [ ] **Terms of Service** (Spanish) — User agreement
- [ ] **Restaurant Contract Template** — B2B agreement

**Resources:**

- [Termly](https://termly.io/) - Policy generators (adapt for Colombia)
- Consult a Colombian lawyer for compliance

---

### 3.3. Receipt/Invoice Templates

- [ ] **Digital Receipt** (Email HTML template) — Sent after payment
- [ ] **Electronic Invoice Layout** — DIAN compliance (Colombia)

---

## 4. CONTENT & COPY

### 4.1. Microcopy (Every String in the App)

- [ ] **Button Labels** ("Enviar Pedido", "Pagar Cuenta") — Consistent voice
- [ ] **Status Messages** ("Pedido en Cocina", "Esperando Confirmación") — User feedback
- [ ] **Error Messages** ("Pago rechazado", "Producto no disponible") — Tone during failures
- [ ] **Empty States** ("No tienes pedidos aún") — Graceful fallbacks

**Resources:**

- Create a spreadsheet with all strings
- [UX Writing Hub](https://uxwritinghub.com/) - Best practices

---

### 4.2. Email Templates

- [ ] **Receipt Email** — Post-payment
- [ ] **Staff Invite Email** — Manager creates waiter
- [ ] **Password Reset Email** — Auth flow

---

## 5. TECHNICAL PREREQUISITES

### 5.1. Third-Party Accounts

- [ ] **Supabase Project** — Database, Auth, Realtime
- [ ] **Vercel Account** — Hosting
- [ ] **Wompi/Bold Account** — Payments (requires business docs)
- [ ] **Email Service** (Resend, SendGrid) — Transactional emails
- [ ] **Domain** (e.g., mecero.co) — Production URL

---

### 5.2. Environment Setup

- [ ] **Git Repository** (GitHub, GitLab) — Code ownership from Day 1
- [ ] **Environment Variables List** — API keys, secrets

---

## 6. OPERATIONAL READINESS

### 6.1. Pilot Restaurant

- [ ] **Signed Pilot Agreement** — Real test environment
- [ ] **Menu Data** (Items, Prices, Categories, Photos) — Seed data for testing
- [ ] **Table Count & Layout** — QR generation

---

### 6.2. Support & Training

- [ ] **Staff Training Guide** (1-pager) — Onboard waiters quickly
- [ ] **Manager FAQ** — Self-service answers
- [ ] **Support Contact** (Email/WhatsApp) — Escalation path

---

## PRIORITY ORDER FOR MVP

1. **Brand Basics** (Logo, Colors, Fonts) - 1-2 days
2. **Wireframes** (Key screens only) - 3-5 days
3. **Business Numbers** (Fees, thresholds) - 1 hour decision
4. **Legal Docs** - 1 week (lawyer)
5. **Third-Party Accounts** - 1-2 days (Wompi requires business docs)
6. **Pilot Restaurant Data** - 1-2 days

---

## RESOURCES SUMMARY

| Category      | Tool            | Link                        |
| ------------- | --------------- | --------------------------- |
| Colors        | Realtime Colors | https://realtimecolors.com/ |
| Colors        | Coolors         | https://coolors.co/         |
| Fonts         | Google Fonts    | https://fonts.google.com/   |
| Icons         | Lucide          | https://lucide.dev/         |
| Wireframes    | Figma           | https://figma.com/          |
| UI Components | shadcn          | https://ui.shadcn.com/      |
| AI UI Gen     | V0.dev          | https://v0.dev/             |
| Flow Diagrams | Whimsical       | https://whimsical.com/      |
| Legal         | Termly          | https://termly.io/          |
