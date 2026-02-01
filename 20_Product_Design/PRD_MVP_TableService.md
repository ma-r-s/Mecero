# PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Project:** MECERO (Model 2: Table Service)
**Version:** 1.0 Final (Blindada)
**Date:** Jan 2026
**Status:** Ready for Quote/Dev

## 1. INTRODUCCIÓN Y CONTEXTO

### 1.1. Propósito del Documento

Este documento define los requerimientos funcionales y técnicos para el desarrollo del MVP de **Mecero** (Table Service). El sistema gestiona una experiencia de "Hospitalidad Digital" donde la tecnología agiliza el servicio sin eliminar el contacto humano, permitiendo pedir, pagar y calificar desde la mesa.

### 1.2. Diferenciadores Clave (vs. Modelo Plazoleta)

#### 1. Modelo "Pay-as-you-Go" (Rondas Pre-Pagadas)

La mesa puede pedir varias veces (entradas, luego fuertes), pero **cada ronda se paga inmediatamente** antes de enviarse a cocina.

- **Corrección (Open Tab):** Se elimina el riesgo de "Dine and Dash". No hay deuda acumulada. Si no pagas, la comanda no se imprime.
- **Experiencia:** El usuario abre su cámara -> Pide Entradas -> Paga -> Comen -> Abre cámara -> Pide Fuertes -> Paga -> Comen.

#### 2. Sin Fricción de Cuenta Final

Al pagarse todo por adelantado, los clientes se pueden ir cuando quieran sin pedir "La Cuenta".

#### 3. Middleware Humano (Dashboard de Meseros)

El sistema **NO** se integra con el POS. Existe una interfaz web ("Comandera Digital") para el staff.

- **Mecanismo:** El staff recibe pedidos pagados en una tablet y los digita manualmente en el POS legacy.
- **Flujo:** Pedido Pagado -> Llega a Tablet de Meseros -> Mesero digita en POS -> Mesero confirma preparación.

#### 4. Atomismo de Mesa (Sin Cuenta Compartida)

La "Mesa 5" es solo una etiqueta de ubicación, no un contenedor de cuenta.

- **Lógica:** Si hay 4 personas en la mesa, son 4 usuarios independientes enviando pedidos a la "Ubicación 5". No hay necesidad de dividir la cuenta porque nunca se unió.

### 1.3. Diagramas de Concepto

#### Flujo "Pay-as-you-go" con Middleware Humano

```mermaid
sequenceDiagram
    participant U as Usuario (Mesa 5)
    participant A as Mecero App
    participant P as Pasarela Pagos
    participant W as Dashboard Meseros
    participant POS as Legacy POS

    Note over U, A: Ronda 1: Entradas
    U->>A: Escanea QR y Pide Entradas
    A->>P: Procesa Pago (Total Entradas)
    P-->>A: Pago Exitoso
    A->>W: 🔔 Nueva Comanda (Pagada)
    Note over W: El Mesero ve la notificacion
    W->>POS: Digita Pedido Manualmente
    W->>A: Marca "En Cocina"
    A-->>U: Tu pedido se está preparando

    Note over U, A: Ronda 2: Platos Fuertes
    U->>A: Agrega Fuertes
    A->>P: Procesa Pago (Total Fuertes)
    P-->>A: Pago Exitoso
    A->>W: 🔔 Nueva Comanda (Pagada)
    W->>POS: Digita Pedido Manualmente
```

#### Modelo de Datos: Mesa como Atributo

````mermaid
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
        string status "PAID"
        float total
    }


## 2. USER PERSONAS (Roles)

### 2.1. El Comensal "Relajado" (B2C)
*   **Necesidad:** Comer sin esperar a que le tomen el pedido, dividir la cuenta sin matemáticas complejas y saber quién lo atiende.
*   **Comportamiento:** Escanea -> Ve quién lo atiende -> Pide -> Paga lo suyo -> Califica.

### 2.2. El Mesero "Facilitador" (B2B - Staff)
*   **Rol:** Anfitrión y Validador.
*   **Meta:** Ir a la mesa solo cuando es necesario (servir, cobrar efectivo o llevar factura física) y mantener el POS del restaurante al día.

### 2.3. El Gerente (B2B - Admin)
*   **Necesidad:** Control de staff, gestión de menú y acceso a feedback de clientes en tiempo real.
*   **AI Feature:** Asistente de IA para análisis de datos recaudados (ventas, horas pico, platos estrella).

### 2.4. El Super-Admin (Vanguardia Tech)
*   **Necesidad:** Visión global del negocio, gestión de tenants (restaurantes) y explotación de Big Data (perfiles de usuario unificados).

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
````
