# Especificación Técnica del Backend (Rust) — ERP Estilo SAP Business One

> **Propósito de este documento:** Detallar la arquitectura técnica del backend del ERP (stack, invariantes del dominio y esquema de tablas), garantizando máximo rendimiento, seguridad de tipos, transacciones ACID estrictas y precisión financiera. Las reglas maestras y el plan por fases están en [`CLAUDE.md`](../CLAUDE.md), que prevalece ante cualquier contradicción.

---

## 1. Stack Tecnológico Optimizado (Rust)

* **Lenguaje:** Rust (Edición 2021 / 2024, versión estable más reciente).
* **Runtime Asíncrono:** `tokio` (features: `rt-multi-thread`, `macros`, `signal`, `net`).
* **Framework Web:** `axum` + `tower` + `tower-http` (CORS, Compression `gzip`/`br`, Trace, Timeout, RequestBodyLimit).
* **Base de Datos:** PostgreSQL 16+ con extensión `pgcrypto` / `uuid-ossp`.
* **Driver SQL & Migraciones:** `sqlx` (features: `runtime-tokio`, `postgres`, `rust_decimal`, `chrono`, `uuid`, `migrate`) + `sqlx-cli`.
  * *Regla:* Sin ORMs pesados. SQL explícito verificado en tiempo de compilación (`sqlx::query!`) para cero sobrecosto en runtime.
* **Precisión Financiera:** `rust_decimal` (`Decimal` de 128 bits) + `rust_decimal_macros`.
  * *Prohibición absoluta:* Jamás usar `f32` o `f64` para precios, cantidades, costos, impuestos o saldos contables.
* **Serialización y Validación:** `serde`, `serde_json`, `validator` (con derive).
* **Seguridad y Criptografía:** `argon2` (hashing de contraseñas), `jsonwebtoken` (JWT con EdDSA/Ed25519), `rand` (CSPRNG), `sha2` (hash de refresh tokens), `totp-rs` (2FA) y `tower_governor` (rate limiting).
* **Manejo de Errores:** `thiserror` en capa de dominio/datos y `anyhow` en arranque de aplicación.
* **Telemetría / Logs:** `tracing` + `tracing-subscriber` (salida JSON estructurada para producción).

---

## 2. Arquitectura: Cargo Workspace Modular

Organizar el repositorio como un **Cargo Workspace** desacopla las reglas contables y de inventario de la capa HTTP y acelera la compilación incremental:

```text
erp-core/
├── Cargo.toml                  # [workspace] resolver = "2"
├── Cargo.lock
├── .env.example
├── docker-compose.yml          # PostgreSQL 16 local para desarrollo
├── migrations/                 # Migraciones SQL secuenciales (0001_init.sql, etc.)
└── crates/
    ├── domain/                 # Núcleo puro: entidades, reglas de negocio, estados, enums, Decimal (0 deps de red/DB)
    ├── db/                     # Pool PostgreSQL, repositorios SQLx, locks pesimistas, Kardex, motor contable
    └── api/                    # Binario HTTP: rutas Axum, extractores, middlewares de seguridad, DTOs, OpenAPI
```

### Optimizaciones de Compilación (`Cargo.toml` raíz)
Incluir perfil de producción optimizado para máximo rendimiento y tamaño reducido de binario:

```toml
[profile.release]
opt-level = 3
lto = "thin"          # Link-Time Optimization para inlining entre crates del workspace
codegen-units = 1     # Máxima optimización del compilador
strip = true          # Elimina símbolos de depuración para reducir tamaño del binario
panic = "abort"       # Evita overhead de unwinding en producción
```

---

## 3. Reglas Arquitectónicas del Dominio (ADN SAP B1)

Todo código generado por Claude debe respetar estas 5 invariantes:

### A. Trazabilidad Documental (Mapa de Relaciones)
Cada documento transaccional posee cabecera (`O...`, ej. `sales_orders`) y líneas (`...1`, ej. `sales_order_lines`).
Toda línea hija debe almacenar:
* `base_type`: Enum/código del tipo de documento origen (`Quotation`, `SalesOrder`, `Delivery`, `PurchaseOrder`, `GoodsReceipt`, etc.).
* `base_entry`: `UUID` de la cabecera del documento origen (todas las PK son `UUID`; el número visible al usuario es `doc_num BIGINT`, correlativo sin saltos por tipo de documento; ver §3.F).
* `base_line`: Número de línea (`INT`) del documento origen.
* `open_qty`: Cantidad pendiente de copiar a documentos destino (`NUMERIC(18, 4)`, inicializada igual a `quantity`).
* **Regla de cierre:** Al copiar de un documento base a uno destino, se actualiza `open_qty` en la línea origen. Cuando todas las líneas tienen `open_qty == 0`, el estado de la cabecera origen pasa automáticamente a `Closed`.
* **Vínculos que no usan `base_*`:**
  * **Pagos → Facturas:** tablas de aplicación (`incoming_payment_invoices`, `outgoing_payment_invoices`) con el monto aplicado a cada factura.
  * **Asientos → Documento origen:** `journal_entries.source_type` + `source_id`.
  * El endpoint del Mapa de Relaciones debe recorrer las tres fuentes.

### B. Inmutabilidad Contable y Documental
* Los documentos confirmados con impacto en inventario o contabilidad (**Entregas, Recepciones, Facturas, Notas de Crédito, Movimientos de Inventario, Pagos y Asientos Contables**) **NUNCA** tienen endpoints `PUT`, `PATCH` o `DELETE` que alteren sus montos o líneas.
* Las correcciones se realizan únicamente mediante documentos de reversa (ej. Nota de Crédito o Asiento de Reverso) vinculando `base_entry`.

### C. Control de Concurrencia en Inventario (Cero Stock Negativo Fantasma)
* Al procesar una Entrega, Salida de Inventario o Transferencia, se debe ejecutar dentro de una transacción (`let mut tx = pool.begin().await?;`) bloqueando las filas afectadas en la tabla de stock por almacén mediante:
  ```sql
  SELECT on_hand, committed, ordered, avg_cost
  FROM item_warehouse_stock
  WHERE item_id = $1 AND warehouse_id = $2
  FOR UPDATE;
  ```
* **Método de valoración del MVP: solo Costo Promedio Ponderado** (FIFO queda fuera del MVP). Recalcularlo únicamente en entradas valorizadas (`GoodsReceipt`, `InventoryEntry`):
  $$\text{Nuevo Costo Promedio} = \frac{(\text{Stock Actual} \times \text{Costo Actual}) + (\text{Cantidad Entrada} \times \text{Costo Entrada})}{\text{Stock Actual} + \text{Cantidad Entrada}}$$

### D. Motor de Contabilidad Automática (Determinación de Cuentas)
* Ningún usuario operativo envía cuentas contables en el JSON de una factura o entrega.
* El servicio `accounting_engine` consulta la matriz `account_determination` (`warehouse_id`, `item_group_id`, `transaction_type`) dentro de la misma transacción `tx` y genera un `JournalEntry` balanceado:
  $$\sum \text{Debit} == \sum \text{Credit}$$
* Si `sum(debit) != sum(credit)`, el dominio retorna `DomainError::UnbalancedJournalEntry` y aborta toda la transacción (`ROLLBACK`).
* Antes de generar el asiento, se valida que la fecha de contabilización pertenezca a un período `Open` en `accounting_periods`. Si no, retorna `DomainError::PeriodLocked`.

### E. Idempotencia en Endpoints Críticos
* Todos los `POST` que crean documentos financieros o de inventario deben exigir el header `Idempotency-Key: <uuid>`. Si la clave ya fue procesada exitosamente, retornar la respuesta almacenada sin duplicar inventario ni asientos.

### F. Correlativos sin Saltos (`doc_num`)
* **Prohibido** usar `SERIAL`, `BIGSERIAL`, `IDENTITY` o `SEQUENCE` de PostgreSQL para `doc_num`: una secuencia consumida no retrocede ante un `ROLLBACK` y deja huecos, lo que es inaceptable para la auditoría (ej. folios tributarios).
* El correlativo se obtiene de la tabla `document_sequences (doc_type, last_number)`, **dentro de la misma transacción** que inserta el documento, actualiza el Kardex y genera el asiento contable:
  ```sql
  BEGIN;
  SELECT last_number FROM document_sequences WHERE doc_type = $1 FOR UPDATE;
  UPDATE document_sequences SET last_number = last_number + 1 WHERE doc_type = $1 RETURNING last_number;
  -- INSERT cabecera + líneas, movimientos de Kardex y asiento contable
  COMMIT;  -- ante cualquier error, ROLLBACK libera el número sin consumirlo
  ```
* El bloqueo `FOR UPDATE` serializa la creación de documentos del mismo tipo. Para minimizar la contención, tomar el correlativo **al final** de la transacción, justo antes del `INSERT` de la cabecera, después de las validaciones y de los bloqueos de stock.
* Cada tabla de cabecera tiene `UNIQUE (doc_num)` como red de seguridad.

---

## 4. Esquema Base de Tablas (PostgreSQL)

Tablas del MVP. Todas se crean en la Fase 0; ver el plan en [`CLAUDE.md`](../CLAUDE.md).

* **Usuarios y Acceso:** `users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `refresh_tokens` (hash SHA-256, `family_id`, `used_at`, `revoked_at`), `user_totp_secrets`.
* **Configuración:** `currencies`, `exchange_rates`, `tax_codes`, `accounting_periods` (`Open` / `Closing` / `Locked`), `document_sequences (doc_type, last_number)` (correlativo `doc_num` sin saltos; ver §3.F).
* **Maestros:** `business_partners`, `bp_addresses`, `items` (incluye `valuation_method`), `item_groups`, `warehouses`, `item_warehouse_stock`, `price_lists`, `item_prices`.
* **Compras:** `purchase_orders`, `purchase_order_lines`, `goods_receipts`, `goods_receipt_lines`, `ap_invoices`, `ap_invoice_lines`, `ap_credit_notes`, `ap_credit_note_lines`.
* **Ventas:** `sales_quotations`, `sales_quotation_lines`, `sales_orders`, `sales_order_lines`, `deliveries`, `delivery_lines`, `ar_invoices`, `ar_invoice_lines`, `credit_notes`, `credit_note_lines`.
* **Inventario & Kardex:** `inventory_entries`, `inventory_entry_lines`, `inventory_exits`, `inventory_exit_lines`, `inventory_transfers`, `inventory_transfer_lines`, `inventory_transactions` (Kardex inmutable con `in_qty`, `out_qty`, `unit_cost`, `balance_qty`, `balance_value`, `doc_type`, `doc_entry`).
* **Contabilidad:** `chart_of_accounts`, `account_determination`, `journal_entries` (con `source_type`, `source_id`, `reversal_of`), `journal_entry_lines`.
* **Tesorería:** `bank_accounts`, `incoming_payments`, `incoming_payment_invoices`, `outgoing_payments`, `outgoing_payment_invoices`, `bank_statement_lines` (conciliación bancaria).
* **Seguridad y Auditoría:** `audit_logs` (append-only), `approval_rules`, `approval_requests`, `idempotency_keys`.

**Convenciones comunes:**
* Toda cabecera de documento incluye `id UUID`, `doc_num`, `status`, `posting_date`, `due_date`, `currency_code`, `exchange_rate`, `created_by` y `created_at`.
* Toda línea de documento incluye `base_type`, `base_entry`, `base_line`, `open_qty` y `tax_code`.
* **Tipos numéricos:** `NUMERIC(18, 4)` para todos los montos, precios, costos, porcentajes y cantidades; `NUMERIC(18, 6)` exclusivamente para `exchange_rate`.

**Fuera del MVP:** solicitudes de compra, notas de débito de proveedor y valoración FIFO.

---

## 5. Instrucciones Directas para Claude (Prompt de Trabajo)

Al pedirle código a Claude para el backend, incluye estas reglas en tu prompt:

1. *"Trabaja siempre respetando la estructura del workspace (`crates/domain`, `crates/db`, `crates/api`)."*
2. *"Usa `rust_decimal::Decimal` para todo valor monetario, cantidad, porcentaje y costo. Usa `NUMERIC(18, 4)` en PostgreSQL para montos y cantidades, y `NUMERIC(18, 6)` para tipos de cambio."*
6. *"Obtén `doc_num` desde `document_sequences` con `FOR UPDATE` dentro de la misma transacción del documento. Nunca uses `SERIAL`, `BIGSERIAL` ni `SEQUENCE`."*
3. *"Toda operación que modifique inventario, estado de documentos base o contabilidad debe ejecutarse dentro de una única transacción `sqlx::Transaction<'_, Postgres>`."*
4. *"Implementa errores tipados con `thiserror` mapeados a respuestas HTTP estándar RFC 7807 (`application/problem+json`) en Axum."*
5. *"Escribe pruebas unitarias en `crates/domain` para cálculos de impuestos, costo promedio ponderado y cuadratura contable, y pruebas de integración en `crates/db` con `#[sqlx::test]`."*