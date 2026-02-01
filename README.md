# Mecero Project Repository

> **The Second Brain & Source of Truth**

Welcome to the central nervous system of **Mecero**. This repository is not just a place for code; it is the **Single Source of Truth** for the entire business, from the initial napkin sketch to the final deployment pipeline.

## 🧠 The "Second Brain" Philosophy

This project uses this repository as a living knowledge base.

- **If it's not written down here, it doesn't exist.**
- **No "implied" features.** Every requirement must be documented in `20_Product_Design`.
- **No "hidden" decisions.** Every architectural choice must be logged in `30_Technical_Specs`.
- **Visuals over Text:** We rely heavily on **Mermaid Diagrams** to explain complex logic.

### System Context

```mermaid
graph TD
    User((User 📱)) -->|Scans QR & Pays| Mecero[Mecero Web App]
    Mecero -->|Notifies| Waiter((Waiter 💁))
    Waiter -->|Inputs Order| LegacyPOS[Legacy POS 📠]
    LegacyPOS -->|Prints| Kitchen[Kitchen 👨‍🍳]
```

## 📂 Repository Structure

We organize knowledge by **Domain**, not just file type.

### [`00_Meta/`](./00_Meta)

- **Purpose:** The operating system for this repo.
- **Contents:** AI Instructions, Process definitions, Decision Logs.

### [`10_Growth_and_Business/`](./10_Growth_and_Business)

- **Purpose:** The "Why" and the "Money."
- **Contents:** Market research, Pitch decks, Interview guides, Unit Economics calculations.
- **Audience:** Founders, Investors.

### [`20_Product_Design/`](./20_Product_Design)

- **Purpose:** The "What" and the "How it looks."
- **Contents:** User Stories, Figma links, User Flows, Wireframes.
- **Audience:** Designers, Product Managers.

### [`30_Technical_Specs/`](./30_Technical_Specs)

- **Purpose:** The "How it works."
- **Contents:** Architecture diagrams, API Schemas, Data Models, Tech Stack decisions.
- **Audience:** Engineers, Architects.

### [`40_Project_Management/`](./40_Project_Management)

- **Purpose:** The "When."
- **Contents:** Task Lists, Sprints, Meeting Notes.

---

## 🤖 The AI Architect

This repository is curated by an **Agentic AI** (The "Second Brain").

- **Function:** To organize chaos, challenge assumptions, and ensure technical realism.
- **Rule:** The AI will refuse to generate code until the "Pre-Work" in `10_Growth_and_Business` is complete.
