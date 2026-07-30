# Data Model — CC Suite

This document describes the business domain model for the CC Suite platform. Each module has its own database schema managed by its corresponding backend service. The database is hosted on Amazon RDS (PostgreSQL) inside the AWS VPC.

> **Note:** Field-level details should be updated as each service schema is reviewed. This document captures the known domain entities and their relationships at a business level.

---

## Domain Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Master Data (SAP via cc_maestra)                               │
│  Products · Warehouses · Suppliers · Customers · Cost Centers   │
└──────────────────────────┬──────────────────────────────────────┘
                           │ read-only via maestraProxy
     ┌─────────────────────┼──────────────────────┐
     ▼                     ▼                      ▼
┌──────────┐        ┌──────────────┐       ┌───────────────┐
│Inventario│        │  Operaciones │       │ Órdenes Compra│
│ (stock)  │        │  (journadas) │       │  (OC)         │
└────┬─────┘        └──────────────┘       └───────┬───────┘
     │                                             │
     ▼                                             ▼
┌──────────────┐                         ┌─────────────────┐
│  Mermas      │                         │  Recepción      │
│  (losses)    │                         │  Mercancía      │
└──────────────┘                         └─────────────────┘
     │
     ▼
┌──────────────────┐
│  Transferencia   │
│  Mercadería (TM) │
└──────────────────┘
```

---

## 1. Master Data (cc_maestra — SAP proxy, read-only)

Represents data sourced from SAP through WSO2 MI. These records are **never written** by CC Suite services.

### Product (Artículo)
- `sku` — SAP material number (primary key)
- `name` — product description
- `unit` — unit of measure (UN, KG, L, etc.)
- `category` — product category / family
- `costCenter` — associated cost center

### Warehouse (Bodega)
- `id` — warehouse identifier
- `name` — warehouse name
- `location` — physical location / branch
- `type` — type: CENTRAL, TIENDA, TRÁNSITO

### Supplier (Proveedor)
- `id` — SAP vendor number
- `name` — supplier name
- `rut` — Chilean tax ID
- `paymentTerms` — payment terms code

---

## 2. Inventory Module (cc-inventario-service)

Manages real-time stock levels per product per warehouse.

### StockRecord
- `id` — UUID primary key
- `sku` — FK to Product
- `warehouseId` — FK to Warehouse
- `quantity` — current stock quantity (decimal)
- `unit` — unit of measure
- `updatedAt` — last update timestamp

### StockMovement
- `id` — UUID primary key
- `sku` — FK to Product
- `warehouseId` — FK to Warehouse
- `movementType` — ENTRY | EXIT | ADJUSTMENT | TRANSFER_IN | TRANSFER_OUT
- `quantity` — quantity moved (always positive)
- `referenceType` — ORDEN_COMPRA | MERMA | TRANSFERENCIA | VENTA | AJUSTE
- `referenceId` — ID of the originating document
- `userId` — user who generated the movement
- `createdAt` — movement timestamp

### Relationships
- `StockRecord` 1–1 per `(sku, warehouseId)` combination
- `StockMovement` N–1 `StockRecord` (via `sku` + `warehouseId`)

---

## 3. Operations Module (cc-opeaciones-services)

Manages operational shifts and daily activity records.

### Shift (Jornada)
- `id` — UUID primary key
- `warehouseId` — FK to Warehouse
- `date` — shift date
- `status` — OPEN | CLOSED | APPROVED
- `openedBy` — user who opened the shift
- `closedBy` — user who closed the shift (nullable)
- `openedAt` — timestamp
- `closedAt` — timestamp (nullable)

### OperationRecord
- `id` — UUID primary key
- `shiftId` — FK to Shift
- `sku` — FK to Product
- `quantity` — quantity processed
- `operationType` — type of operation performed
- `userId` — operator
- `notes` — optional free text
- `createdAt` — timestamp

---

## 4. Purchase Orders Module (cc-oc-services)

Manages the purchase order lifecycle from creation to closure.

### PurchaseOrder (OC)
- `id` — UUID primary key
- `ocNumber` — sequential OC number
- `supplierId` — FK to Supplier
- `warehouseId` — destination warehouse
- `status` — DRAFT | SENT | CONFIRMED | PARTIALLY_RECEIVED | RECEIVED | CANCELLED
- `expectedDeliveryDate` — expected receipt date (nullable)
- `createdBy` — user who created the OC
- `createdAt` — creation timestamp
- `updatedAt` — last update timestamp

### PurchaseOrderLine
- `id` — UUID primary key
- `purchaseOrderId` — FK to PurchaseOrder
- `sku` — FK to Product
- `orderedQuantity` — quantity ordered
- `receivedQuantity` — quantity received to date
- `unitPrice` — unit cost (nullable, from SAP)
- `unit` — unit of measure

### Relationships
- `PurchaseOrder` 1–N `PurchaseOrderLine`
- On receipt, a `PurchaseOrder` triggers `GoodsReceipt` records in the Recepción module

---

## 5. Goods Receipt Module (cc-recepcion-mercancia-service)

Handles physical receipt of goods against purchase orders.

### GoodsReceipt
- `id` — UUID primary key
- `purchaseOrderId` — FK to PurchaseOrder
- `warehouseId` — receiving warehouse
- `receivedAt` — actual receipt datetime
- `receivedBy` — operator who performed the receipt
- `status` — PENDING | COMPLETED | DISCREPANCY

### GoodsReceiptLine
- `id` — UUID primary key
- `goodsReceiptId` — FK to GoodsReceipt
- `sku` — FK to Product
- `expectedQuantity` — quantity expected per OC
- `receivedQuantity` — quantity physically counted
- `discrepancy` — difference (received - expected)
- `notes` — optional discrepancy notes

### Relationships
- `GoodsReceipt` N–1 `PurchaseOrder`
- `GoodsReceipt` 1–N `GoodsReceiptLine`
- On completion, triggers `StockMovement` (ENTRY) in the Inventory module

---

## 6. Merchandise Transfer Module (cc-tm-services)

Manages inter-warehouse stock transfers.

### Transfer
- `id` — UUID primary key
- `sourceWarehouseId` — origin warehouse
- `destinationWarehouseId` — destination warehouse
- `status` — DRAFT | IN_TRANSIT | RECEIVED | CANCELLED
- `dispatchedAt` — when goods left origin (nullable)
- `receivedAt` — when goods arrived at destination (nullable)
- `createdBy` — initiating user
- `createdAt` — creation timestamp

### TransferLine
- `id` — UUID primary key
- `transferId` — FK to Transfer
- `sku` — FK to Product
- `sentQuantity` — quantity dispatched
- `receivedQuantity` — quantity confirmed at destination (nullable)

### Relationships
- `Transfer` 1–N `TransferLine`
- Dispatch triggers `StockMovement` (TRANSFER_OUT) at source
- Receipt triggers `StockMovement` (TRANSFER_IN) at destination

---

## 7. Losses / Waste Module (cc-mermas-services)

Records and tracks product losses (breakage, expiry, damage).

### LossRecord (Merma)
- `id` — UUID primary key
- `warehouseId` — warehouse where loss occurred
- `sku` — FK to Product
- `quantity` — quantity lost
- `lossType` — ROTURA | VENCIMIENTO | DETERIORO | ROBO | OTRO
- `lossDate` — date the loss occurred
- `status` — PENDING | APPROVED | REJECTED
- `reportedBy` — user who reported
- `approvedBy` — approver (nullable)
- `notes` — description of the loss event
- `createdAt` — creation timestamp

### Relationships
- On approval, triggers `StockMovement` (EXIT) in the Inventory module

---

## 8. Sales Import Module (cc-service-import-sales)

Imports and stores sales data from external POS/ERP systems.

### SaleRecord
- `id` — UUID primary key
- `posId` — POS terminal identifier
- `warehouseId` — selling location
- `sku` — FK to Product
- `quantity` — units sold
- `saleDate` — sale date
- `saleAmount` — total sale amount
- `importedAt` — when the record was imported

---

## 9. POS Sync Module (cc-pos-sync)

Manages synchronization state between local POS terminals and the central system.

### PosSyncRecord
- `id` — UUID primary key
- `posId` — POS terminal identifier
- `warehouseId` — location of POS
- `lastSyncAt` — last successful sync timestamp
- `syncStatus` — PENDING | SYNCING | COMPLETED | FAILED
- `recordsSynced` — count of records in last sync

---

## 10. Notifications Module (cc-wss)

Manages WebSocket connections for real-time notifications.

### Connection
- `connectionId` — API Gateway WebSocket connection ID (primary key)
- `userId` — authenticated user
- `warehouseId` — user's current warehouse context
- `connectedAt` — connection timestamp
- `ttl` — DynamoDB TTL for automatic expiry

> **Note:** The notifications module uses **DynamoDB** (not PostgreSQL) for connection state, given the ephemeral and high-throughput nature of WebSocket connections.

---

## 11. Point of Sale Module (services-api-ventas + services-api-maestra — openspec change pos-punto-de-venta)

New in-app POS (cashier UIs, offline sale queuing, real-time boleta-electronica, thermal
printing). Distinct from the legacy **§9 POS Sync Module** above (`cc-pos-sync` /
`integracion-api-pos`), which is a separate, pre-existing batch product/price sync to an
external Advicom POS integration and is untouched by this module. Sale records themselves
reuse the existing `sale_ventas`/`sale_detalle` tables (services-api-ventas) — no new sale
entity was introduced.

### FolioReservation (`sale_folio_reserva`, schema `ccsuite_ventas`)
- `sucuId` — sucursal (part of composite primary key)
- `cajaId` — caja/till (part of composite primary key)
- `tipvId` — sale type (part of composite primary key)
- `nextFolio` — next folio not yet reserved by any terminal for this key; atomically read-and-advanced (`SELECT ... FOR UPDATE`) on each reservation request, so concurrent offline terminals are always handed non-overlapping ranges

### PosConfig fields on TenantConfig (`tenant_config`, schema `ccsuite_tenants`)
Added to the existing per-tenant config row (same row as the pre-existing `sap_*`/`auth_*`/theming columns):
- `posWsEnabled` — whether a boleta-electronica WebSocket provider is configured
- `posWsUrl` — provider's `ws://`/`wss://` endpoint
- `posWsTokenEnc` — KMS-encrypted auth token (never returned in plaintext by `GET /config/pos`)
- `posPrinterModel` — thermal printer model, free text
- `posPrinterInterface` — `usb` | `ethernet` | `bluetooth`
- `posTicketShowQr` / `posTicketShowLogo` / `posTicketAutoCut` / `posTicketAdminDuplicate` — ticket formatting toggles

---

## Entity Relationship Summary

```
Supplier ──< PurchaseOrder >──< PurchaseOrderLine >── Product
                 │
                 ▼
           GoodsReceipt >──< GoodsReceiptLine
                 │
                 ▼
           StockMovement ──── StockRecord
                 ▲
         ┌───────┴────────┐
    Transfer          LossRecord
    (TM module)     (Mermas module)

Warehouse ─── StockRecord
Warehouse ─── Shift >──< OperationRecord
```

---

## Key Design Principles

1. **Each service owns its schema** — no cross-service direct DB access; communicate via API calls.
2. **SAP data is read-only** — master data from `cc_maestra` is never written by operational services.
3. **Audit trail** — all mutation events (stock movements, status changes) include `createdAt`, `userId`, and `referenceId`.
4. **Soft references** — cross-module references (e.g., `referenceId` in `StockMovement`) are loose foreign keys, not enforced at DB level, to preserve service independence.
5. **UUIDs** — use UUID v4 as primary keys for all new services; avoid auto-increment integers across distributed services.
