# Frontend Architecture

## Overview

The Nexa WebApp frontend is organized around a highly structured, scalable, and domain-driven design (DDD) combined with clean architecture principles. This ensures maximum separation of concerns, testability, and high maintainability as the product grows.

## Architectural Principles

- **Domain-Driven Design (DDD)**: Code is grouped by business domains (features/bounded contexts) rather than generic tech layers (like placing all views in one giant directory).
- **Clean Architecture Layers**: Inside each domain context, responsibilities are split into `domain`, `application`, `infrastructure`, and `presentation` layers.
- **Explicit Routing**: Routing is decoupled and declared per domain, then composed in the central router configuration.
- **Centralized Shared Utilities**: Cross-cutting concerns, base stylesheets, translation locales, and global state helpers reside in distinct shared directories.

## Core Structure

```txt
src/
├── app/                  # Main Application Shell
│   ├── app.vue           # Root component
│   ├── application/      # Core app-wide store & logic
│   └── presentation/     # Layouts (e.g., dashboard, login, portals) & main views
├── assets/               # Global static assets (images, icons, styles)
├── i18n/                 # Internationalization configurations & locales
├── router/               # Core Vue Router setup
├── shared/               # Shared system-wide modules & base templates
│   ├── domain/           # Shared domain models/rules
│   ├── infrastructure/   # Base HTTP / Axios clients, interceptors
│   ├── presentation/     # Generic UI elements, primevue helpers
│   └── utils/            # General Javascript utilities and formatters
└── [domain-context]/     # Domain-specific Bounded Contexts (e.g. inventory-control, iam, etc.)
    ├── domain/           # Entities, models, and domain interfaces
    ├── application/      # Application services, state (Pinia stores), use cases
    ├── infrastructure/   # API repositories, services, mock data mappers
    └── presentation/     # Vue page-level views and localized UI components
```

## Domain Contexts (Bounded Contexts)

The following contexts are implemented under `src/` to isolate distinct domain logic:

- `iam`: Identity and Access Management (Authentication, authorization, scope checks).
- `inventory-control`: Stock levels, product placements, and inventory logs.
- `product-catalog`: Product catalog, items, categories, and attributes.
- `purchase-orders`: Procurement and supply workflows.
- `purchase-requests`: Procurement authorization flows.
- `dispatch-orders`: Warehouse preparation and dispatch workflows.
- `delivery-tracking`: Shipment status and logistics monitoring.
- `cold-chain-monitoring`: Real-time temperature, humidity, and quality logs.
- `commercial-validation`: Quotations and price sheet approvals.
- `buyer-portal` & `customer-portals`: Specialized interfaces for external business clients.
- `billing` & `subscriptions`: Commercial SaaS monetization and financial documents.
- `analytics`: Reports and metric dashboards.
- `communications`: Notifications, system logs, and message boards.

## Recommended Layer Responsibilities

| Layer | Responsibility |
|---|---|
| **Domain** | Business models, types, and strict validators. No UI or framework dependencies. |
| **Application** | State management (Pinia stores), user action handlers, orchestrations. |
| **Infrastructure** | API clients (Axios configurations), data access repositories, mock adapters. |
| **Presentation** | Vue Single File Components (SFCs), UI routers, layout forms, and styling. |

## Integration & Separation Rules

1. **No direct API calls in UI**: Views and UI components should never call `axios` directly. They must trigger application stores or call infrastructure service clients.
2. **Strict import direction**: Dependencies should flow inwards. Presentation depends on Application/Domain; Infrastructure implements interfaces declared by Domain.
3. **Decoupled routing**: Each bounded context manages its routes locally inside `presentation/routes.js` (or context routing files) and imports them into `/src/router/index.js`.
