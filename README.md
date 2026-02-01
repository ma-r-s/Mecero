# Mecero Project Repository

> **The Second Brain & Source of Truth**

This repository is the central knowledge base for **Mecero** - a single-restaurant table ordering system.

---

## 📂 Repository Structure

| Folder                   | Purpose         | Key Files                                        |
| ------------------------ | --------------- | ------------------------------------------------ |
| `00_Meta/`               | Repo operations | AI Instructions, Pre-Dev Checklist, Hiring Guide |
| `20_Product_Design/`     | The "What"      | PRD (7 sections, complete)                       |
| `30_Technical_Specs/`    | The "How"       | Data Model, Security, Tech Decisions             |
| `40_Project_Management/` | The "When"      | Tasks                                            |

---

## 🎯 Current Status

**Phase:** Pre-Development (Preparing for Developer Hire)

**Completed:**

- [x] PRD (all 7 sections)
- [x] Data Model (ERD + entities)
- [x] Security Considerations
- [x] Technical Decisions
- [x] Pre-Development Checklist
- [x] Developer Hiring Guide

**Next Steps:**

- [ ] Brand identity (logo, colors, fonts)
- [ ] Wireframes
- [ ] Legal documents
- [ ] Third-party accounts
- [ ] Developer search

---

## 🧠 The AI Architect

This repo is curated by an **Agentic AI** ("Second Brain").

- **Rule:** If it's not documented here, it doesn't exist.
- **Visuals:** We use Mermaid diagrams for complex logic.
- **Instructions:** See `00_Meta/AI_Instructions.md`

---

## 📊 System Overview

```mermaid
graph LR
    User((User 📱)) -->|Scans QR| App[Mecero PWA]
    App -->|WebSocket| Waiter[Waiter Dashboard]
    Waiter -->|Manual Entry| POS[Legacy POS]
    App -->|Checkout| Gateway[Wompi/Bold]
```
