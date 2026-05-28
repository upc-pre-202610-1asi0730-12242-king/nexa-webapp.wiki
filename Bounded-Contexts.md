```md
# Bounded Contexts

## Context Map

```mermaid
flowchart LR
  C[Catalog Management] --> S[Sales]
  S --> W[Warehouse]
  W --> L[Logistics]
  S --> I[Invoicing]
  L --> I
```

---

# Context Ownership

| Context | Owner | Support |
|---|---|---|
| Sales | DiegoS284 | Cmarin2802, R0obxdnt-bit |
| Logistics | Cmarin2802 | DiegoS284, GerardRojasMancilla |
| Warehouse | JoaquinVerde115 | DiegoS284, R0obxdnt-bit |
| Invoicing | GerardRojasMancilla | DiegoS284, Cmarin2802 |
| Catalog Management | R0obxdnt-bit | JoaquinVerde115, DiegoS284 |

---

# Responsibilities

## Sales
- Customer coordination
- Order intake
- Commercial workflows

## Logistics
- Dispatch monitoring
- Shipment tracking
- Delivery visibility

## Warehouse
- Stock visibility
- Inventory movement
- Storage coordination

## Invoicing
- Business document workflows
- Invoice validation
- Payment state coordination

## Catalog Management
- Product organization
- Refrigerated inventory classification
- Product metadata management
```