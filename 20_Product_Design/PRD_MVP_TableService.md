# PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Project:** MECERO (Single Restaurant Table Service)
**Version:** 2.0 (Pivot Single-Tenant)
**Date:** Feb 2026
**Status:** Planning

## 1. STRATEGIC FOCUS & CONTEXT

### 1.1. Single-Tenant Purpose

Mecero is exclusively designed for **Single Restaurant** operation.

- **Goal:** Provide an Uber-like "Dine-In" experience for standalone restaurants.
- **Out of Scope:** Aggregation, Food Courts, Shared Tables between vendors.

### 1.2. Core Mechanics

#### 1. The "Zero Friction" Open Tab

We prioritize **Hospitality over Security**. We do NOT ask for a credit card upfront.

- **Trust Model:** The User scans QR -> Sees Menu -> Adds to Cart -> Clicks "Order".
- **The Risk:** The user _could_ leave without paying.
- **Mitigation:** The Waiter must "Approve" the first order (or the table is implicitly trusted). This mimics the real-world behavior of "The waiter writes it down and trusts you'll pay."

#### 2. Pay-at-the-End (Checkout)

Because we use an Open Tab, we don't annoy the user with payments for every soda.

- **Flow:** Eat -> Eat -> Eat -> Click "Pay" -> Select Card/ApplePay -> Leave.
- **Fallback:** If the user fails to pay digitally, the Waiter brings a physical dataphone or cash pouch.

#### 3. Middleware Humano (Dashboard de Meseros)

El sistema **NO** se integra con el POS. Existe una interfaz web ("Comandera Digital") para el staff.

- **Mecanismo:** El staff recibe pedidos en una tablet.
- **Flujo:** Usuario Pide -> Notificación Staff -> Staff ingresa a POS (Legacy) -> Cocina.

#### 4. Atomismo de Mesa (Sin Cuenta Compartida)

La "Mesa 5" es solo una etiqueta de ubicación, no un contenedor de cuenta.

- **Lógica:** Si hay 4 personas en la mesa, son 4 usuarios independientes enviando pedidos a la "Ubicación 5". No hay necesidad de dividir la cuenta porque nunca se unió.

### 1.3. Diagramas de Concepto

#### Flujo "Frictionless Trust" (Pedido Libre)

```mermaid
sequenceDiagram
    participant U as Usuario (Mesa 5)
    participant A as Mecero App
    participant W as Dashboard Meseros
    participant POS as Legacy POS
    participant P as Pasarela Pagos

    Note over U, A: Ronda N: Order
    U->>A: Escanea QR y Pide Items
    A->>W: 🔔 Nueva Comanda (PENDIENTE PAGO)
    Note over W: El Mesero Confía y crea la orden
    W->>POS: Digita Pedido Manualmente
    W->>A: Marca "En Cocina"
    A-->>U: Tu pedido se está preparando

    Note over U, A: (loop: más órdenes si quiere)

    Note over U, A: Salida (Checkout)
    U->>A: Clic "Pagar Cuenta" (Total)
    A->>P: Procesa Pago Total
    P-->>A: Pago Exitoso
    A->>W: 🟢 MESA CERRADA / PAGADA
```

#### Modelo de Datos Concept

```mermaid
erDiagram
    TABLE {
        string number "Mesa 5"
        string zone "Terraza"
    }
    SESSION {
        string id
        string user_device_id
    }
    ORDER {
        string id
        string status "OPEN/PAID"
        float total
    }

    TABLE ||--o{ ORDER : "hosts"
    SESSION ||--o{ ORDER : "places"
    ORDER }|--|{ ORDER_ITEM : "contains"
```

## 2. USER PERSONAS (Roles)

### 2.1. El Comensal "Relajado" (B2C)

- **Necesidad:** Comer sin esperar a que le tomen el pedido, dividir la cuenta sin matemáticas complejas y saber quién lo atiende.
- **Comportamiento:** Escanea -> Ve quién lo atiende -> Pide -> Paga lo suyo -> Califica.

### 2.2. El Mesero "Facilitador" (B2B - Staff)

- **Rol:** Anfitrión y Validador.
- **Meta:** Ir a la mesa solo cuando es necesario (servir, cobrar efectivo o llevar factura física) y mantener el POS del restaurante al día.

### 2.3. El Gerente (B2B - Admin)

- **Necesidad:** Control de staff, gestión de menú y acceso a feedback de clientes en tiempo real.
- **AI Feature:** Asistente de IA para análisis de datos recaudados (ventas, horas pico, platos estrella).

### 2.4. El Super-Admin (Vanguardia Tech)

- **Necesidad:** Visión global del negocio, gestión de tenants (restaurantes) y explotación de Big Data (perfiles de usuario unificados).

### 2.5. Diagrama de Roles y Capacidades

```mermaid
classDiagram
    direction TB
    class Comensal {
        +Escanear QR
        +Realizar Pedido Independent
        +Pagar (Tokenizado)
        +Calificar Servicio
    }
    class Mesero {
        +Recibir Comanda Pagada
        +Digitar en Legacy POS
        +Servir Mesa
    }
    class Gerente {
        +Gestionar Menú
        +Ver Feedback en Vivo
        +Consultar Agente IA
    }
    class SuperAdmin {
        +Onboarding Restaurantes
        +Global Analytics
        +Gestión de Tenants
    }

    Comensal ..> Mesero : "Notifica Pedido"
    Mesero --> Gerente : "Es gestionado por"
    Gerente --> SuperAdmin : "Reporta a Plataforma"
```

## 3. MVP SCOPE & USER STORIES

### 3.1. Order Item State Machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT : User adds to cart
    DRAFT --> SENT : User clicks "Enviar Pedido"
    SENT --> IN_KITCHEN : Waiter confirms
    IN_KITCHEN --> SERVED : Waiter marks served

    note right of SENT : Immutable - User cannot edit

    SERVED --> PAID : User pays
    SENT --> CANCELLED : Manager cancels
    IN_KITCHEN --> CANCELLED : Manager cancels
    PAID --> REFUNDED : Manager refunds
```

### 3.2. P0 (MVP) vs P1 (Later) Feature Matrix

| Module         | ID     | Feature                        | Scope  |
| -------------- | ------ | ------------------------------ | ------ |
| **Comensal**   | US-A01 | Waiter Photo on Welcome        | **P0** |
|                | US-A02 | Open Tab / Send Order          | **P0** |
|                | US-A03 | Pay Bill / Checkout            | **P0** |
|                | US-A04 | Cash Payment Flow              | **P0** |
|                | US-A05 | Rating System (Timer)          | P1     |
|                | US-A06 | User Accounts / Login          | P1     |
| **Mesero**     | US-B01 | Live Floor (Dashboard)         | **P0** |
|                | US-B02 | Table Detail / Cash Confirm    | **P0** |
|                | US-B03 | POS Sync Checklist             | **P0** |
|                | US-B04 | Alerts (High Bill, Failed Pay) | **P0** |
| **Gerente**    | US-C01 | Staff Profiles (CRUD)          | **P0** |
|                | US-C02 | Table-Waiter Assignment        | **P0** |
|                | US-C03 | Panic Button / Wait Times      | **P0** |
|                | US-C04 | Feedback Monitor + AI Tagging  | P1     |
|                | US-C05 | Order Cancellation / Refunds   | **P0** |
|                | US-C06 | AI Chatbot (Insights)          | P1     |
|                | US-C07 | B2B Fee Cap Monitor            | P1     |
|                | US-C08 | Advanced Dashboard             | P1     |
|                | US-C09 | Electronic Invoice Inbox       | **P0** |
| **SuperAdmin** | US-D01 | B2B Fee Config (Cap)           | **P0** |
|                | US-D02 | Priority Fee Config (B2C)      | **P0** |
|                | US-D03 | Ledger / Commission Tracking   | **P0** |
|                | US-D04 | QR Generator                   | **P0** |
|                | US-D05 | Big Data / Unified Profiles    | P1     |

---

### 3.3. MVP User Stories (P0 Only)

#### MODULE A: COMENSAL (B2C)

**US-A01: Bienvenida Personalizada**

- Como comensal, quiero ver la foto y nombre del mesero asignado a mi mesa al escanear el QR.
- **Criterio:** El sistema cruza el ID de la Mesa con la asignación de turno del mesero.

**US-A02: Pedido Continuo (Open Tab)**

- Como comensal, quiero ir pidiendo platos sin pagar cada vez.
- **Criterios:**
    - Botón "Enviar Pedido" (no "Pagar").
    - Ítems pasan de `DRAFT` a `SENT` e inmediatamente van al Dashboard del Mesero.
    - Ítems `SENT` son inmutables (solo lectura).
    - El carrito `DRAFT` se vacía, pero la "Cuenta Total" acumula la deuda.

**US-A03: Cierre de Cuenta (Pay Bill)**

- Como comensal, quiero revisar el total y pagar la cuenta completa.
- **Criterios:**
    - Botón "Pagar Mi Cuenta" siempre visible.
    - Propina voluntaria (calculada sobre subtotal antes de impuestos).
    - Selección de Factura: Digital, Física, Electrónica.
    - Checkbox obligatorio: "Acepto política de datos".

**US-A04: Flujos de Pago Final**

- **Pago Digital:** Pasarela aprueba -> `PAID` -> Mesa liberada automáticamente.
- **Pago Efectivo:** Usuario presiona "Pagar en Efectivo" -> Estado `PAYMENT_REQUESTED` -> Mesero recibe alerta -> Mesero confirma recaudo manualmente.
- **Cancelar Solicitud:** Botón para cancelar solicitud de pago en efectivo, notifica al mesero.

---

#### MODULE B: MESERO (B2B - Staff)

**US-B01: Monitor de Mesas Activas (Live Floor)**

- Como mesero, quiero ver el estado de mis mesas en tiempo real.
- **Vista:** Lista de Mesas (No semáforo VACANT/BUSY para MVP).
- **Info por Mesa:** Monto acumulado de la cuenta, Ítems pendientes.

**US-B02: Detalle de Cuenta**

- Como mesero, quiero ver el detalle de consumo de una mesa.
- **Criterios:**
    - Lista de ítems `SENT`.
    - Si estado es `PAYMENT_REQUESTED` (Efectivo): Botón "Confirmar Recaudo".

**US-B03: Sincronización Manual con POS**

- **Criterios:**
    - Lista de pedidos `PAID` pero no ingresados al POS.
    - Botón "Ya ingresé al POS" para limpiar la lista.

**US-B04: Alertas de Servicio**

- Alerta de Cuenta Alta (> $X).
- Alerta de Pago Fallido.
- Notificación de Cierre Exitoso.

---

#### MODULE C: GERENTE (B2B - Admin)

**US-C01: Gestión de Staff**

- CRUD de Meseros (Nombre, Apellido, Foto, Activo/Inactivo).

**US-C02: Asignación de Turnos y Mesas**

- Matriz de Asignación: Mesero -> Mesas.
- Re-asignación en caliente.

**US-C03: Panic Button y Tiempos de Espera**

- Selector de Tiempos (Normal, Alto, Demorado).
- Interruptor Maestro (Abierto/Cerrado).
- Feedback al usuario si tienda está cerrada.

**US-C05: Gestión de Devoluciones y Anulaciones**

- Botón "Anular Orden" en detalle del pedido.
- Si pago fue Tarjeta: Intento de reembolso automático.
- Si pago fue Efectivo: Marcar como "Refund: Manual (Cash)".

**US-C09: Bandeja de Facturación Electrónica**

- Inbox de solicitudes de factura electrónica.
- Semaforización por tiempo (Verde, Amarillo, Rojo).
- Botón "Marcar como Enviada".

---

#### MODULE D: SUPER-ADMIN

**US-D01: Configuración del Modelo de Cobro B2B**

- Parámetros: `Fee_B2B_Unitario`, `Cap_Mensual_Max`.
- Reinicio de ciclo automático.

**US-D02: Configuración de Priority Fee (B2C)**

- Tarifa fija por transacción.
- No sujeta al Cap del restaurante.

**US-D03: Motor de Cálculo de Comisiones (Ledger)**

- Al cambiar orden a `PAID`, acumula Fee B2B (si no superó Cap).
- Si pago fue Efectivo: Suma Priority Fee a "Deuda Pendiente" del restaurante.

**US-D04: Generador de QRs Masivos**

- Input: Restaurante, Cantidad de Mesas.
- Output: ZIP/PDF con QRs.

---

## 4. NON-FUNCTIONAL REQUIREMENTS (Technical)

### 4.1. API First Architecture

- Backend fully decoupled from Frontend via **REST API**.
- Enables future native mobile apps to connect without backend changes.

### 4.2. Infrastructure & Performance

- **Platform:** Serverless (Vercel or similar).
- **Database:** Supabase (PostgreSQL + Auth + Realtime).
- **Real-Time:** WebSockets for Mesa-Mesero-Cocina communication.
- **UX Patterns:** Skeleton screens for progressive loading, 2-hour sticky sessions.

### 4.3. Analytics-Ready Data

- Users are global entities (not local to each restaurant).
- Enables cross-restaurant behavior tracking for future analytics.

---

## 5. UI/UX GUIDELINES

### 5.1. Component Library

- Use **shadcn/ui** (or equivalent) for consistent design system.
- Framework: Developer's choice (Next.js, SvelteKit, etc.) with homologous tooling.

### 5.2. Responsive Design

- **Mobile-first** priority.
- Vertical phone layout is primary target.

### 5.3. Feedback & Notifications

- Clear status messages: "Esperando confirmación", "Pedido en Cocina", "Tienda Cerrada".
- Use toast notifications (sonners) for transient feedback.

### 5.4. Accessibility & i18n

- Follow shadcn accessibility defaults.
- Dark mode support.
- Internationalization-ready (Spanish primary for MVP).

### 5.5. Form Validation

- Use **SuperForms + Valibot** (or framework equivalent).
- Client-side validation for phone (10 digits), email (standard format).

---

## 6. TECHNICAL INTEGRATIONS

### 6.1. Payment Gateway

- **Options:** Wompi or Bold.
- **Requirement:** Must support Colombian peso dispersion (split payments) or provide liquidation report.

### 6.2. Printing

- **Out of Scope for MVP.** No direct thermal printer integration.
- Orders are entered manually into legacy POS by staff.

---

## 7. CONTRACTING MODEL

> This section is for vendor proposals, not internal development.

### 7.1. Engagement Model

- **Retainer/Staff Augmentation** (monthly fee), not fixed-price.
- Product will iterate based on real user feedback.

### 7.2. Proposal Requirements

| Item         | Description                                                   |
| ------------ | ------------------------------------------------------------- |
| Monthly Cost | Fee per resource (e.g., 1 Senior Full-Stack + 1 QA Part-time) |
| Hours/Week   | Guaranteed availability                                       |
| Tech Stack   | Serverless, SQL, API First (NoSQL rejected)                   |
| Methodology  | Sprints, weekly deliverables, communication channel           |

### 7.3. Intellectual Property

- All code produced belongs to **Vanguardia Tech Solutions S.A.S.**
- Full repository access from Day 1.
