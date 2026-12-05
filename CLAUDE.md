# CLAUDE.md — Reglas Maestras de Desarrollo (ERP Open Source Estilo SAP B1)

> **Instrucción del sistema:** Este archivo define las restricciones arquitectónicas, financieras, de seguridad y el flujo de trabajo incremental obligatorio para construir este ERP en **Rust** (Backend) y **React + TypeScript** (Frontend). Respeta estas reglas en cada respuesta y bloque de código generado.
>
> **Jerarquía documental:** Este archivo es la fuente de verdad. Si un documento de `docs/` contradice algo de aquí, prevalece `CLAUDE.md`.

---

## 0. Documentos de Referencia

Lee el documento correspondiente antes de trabajar en cada área:

| Documento | Usar para |
|---|---|
| [`docs/README.md`](docs/README.md) | Índice y mapa de conceptos transversales |
| [`docs/arquitectura-funcional.md`](docs/arquitectura-funcional.md) | **Qué** construir: módulos, flujos de negocio y alcance del MVP |
| [`docs/backend.md`](docs/backend.md) | **Cómo** en Rust: stack, invariantes del dominio y esquema de tablas |
| [`docs/frontend.md`](docs/frontend.md) | **Cómo** en React: stack, identidad visual, componentes maestros y carpetas |
| [`docs/seguridad.md`](docs/seguridad.md) | Controles de seguridad: autenticación, RBAC/SoD, auditoría, inmutabilidad y respaldos |

---

## 1. Principios Innegociables de Ingeniería (Cero Alucinaciones)

1. **Precisión Financiera Estricta (`rust_decimal`):**
   * Usa `rust_decimal::Decimal` en Rust y `decimal.js` en TypeScript para **todos** los precios, cantidades, costos, impuestos, descuentos y saldos contables.
   * En PostgreSQL: `NUMERIC(18, 4)` para todos los montos monetarios, precios, costos, porcentajes y cantidades; `NUMERIC(18, 6)` exclusivamente para tipos de cambio.
   * **Prohibido:** Jamás uses `f32`, `f64` ni `Number` nativo de JavaScript para cálculos monetarios o de inventario.
2. **Inmutabilidad Documental y Contable:**
   * Los documentos confirmados que afectan inventario o contabilidad (`deliveries`, `goods_receipts`, `ar_invoices`, `ap_invoices`, `credit_notes`, `ap_credit_notes`, `inventory_entries`, `inventory_exits`, `inventory_transfers`, `incoming_payments`, `outgoing_payments`, `journal_entries`) **NO** pueden editarse ni eliminarse.
   * No generes endpoints `PUT`, `PATCH` o `DELETE` que alteren líneas o montos confirmados. Toda corrección se hace mediante un documento de reversa (`CreditNote` o asiento de reverso) enlazado por `base_entry`.
   * Ningún documento puede crearse con fecha de contabilización dentro de un período contable `Locked` (`accounting_periods`).
3. **Trazabilidad Documental (Mapa de Relaciones):**
   * Toda tabla de detalle/líneas de documentos transaccionales debe incluir `base_type`, `base_entry` y `base_line` (nullable cuando el documento nace desde cero, obligatorio cuando proviene de un documento base), además de `open_qty`.
   * Al copiar desde un documento origen, descuenta `open_qty` en la línea origen. Cuando todas las líneas de una cabecera tengan `open_qty == 0`, actualiza el estado de la cabecera origen a `Closed`.
   * Los pagos **no** usan `base_*`: se vinculan a facturas mediante tablas de aplicación (`incoming_payment_invoices`, `outgoing_payment_invoices`). Los asientos se vinculan a su documento origen mediante `journal_entries.source_type` + `source_id`. El Mapa de Relaciones combina las tres fuentes.
4. **Atomicidad y Concurrencia en PostgreSQL:**
   * Toda operación que modifique stock, cierre documentos base o genere asientos contables debe ejecutarse dentro de una **única transacción** (`sqlx::Transaction<'_, Postgres>`).
   * Antes de rebajar o recalcular stock, bloquea las filas correspondientes en `item_warehouse_stock` usando `SELECT ... FOR UPDATE`.
5. **Contabilidad Automática Desacoplada:**
   * El usuario operativo **nunca** envía cuentas contables en el JSON de documentos operativos.
   * El motor `accounting_engine` consulta `account_determination` y genera un asiento contable dentro de la misma transacción, validando estrictamente que $\sum \text{Debit} == \sum \text{Credit}$ antes del `COMMIT`.
6. **Idempotencia en Mutaciones:**
   * Todo `POST` que cree documentos transaccionales debe exigir y validar el header HTTP `Idempotency-Key` (UUID v4) para evitar duplicaciones por reintentos de red.
7. **Correlativos sin Saltos (`doc_num`):**
   * **Prohibido** usar `SERIAL`, `BIGSERIAL`, `IDENTITY` o `SEQUENCE` de PostgreSQL para `doc_num`: las secuencias no retroceden ante un `ROLLBACK` y dejan huecos en la numeración.
   * El correlativo se obtiene de la tabla `document_sequences (doc_type, last_number)` con `SELECT ... FOR UPDATE` + `UPDATE last_number = last_number + 1`, **dentro de la misma transacción** que inserta el documento, actualiza el Kardex y genera el asiento contable. Si la transacción falla, el número no se consume.

---

## 2. Decisiones de Diseño Cerradas

| Tema | Decisión |
|---|---|
| Identificadores | Claves primarias `UUID` (`gen_random_uuid()`). `base_entry` y todas las FK son `UUID`. Cada documento tiene además `doc_num BIGINT` correlativo sin saltos por tipo de documento (vía `document_sequences`, ver §1.7), solo para mostrar al usuario. |
| Valoración de inventario | MVP: solo **Costo Promedio Ponderado**. El campo `items.valuation_method` existe, pero FIFO queda fuera del MVP. |
| Multimoneda | Moneda base **CLP**. Cada documento guarda `currency_code` y `exchange_rate` en la cabecera al momento de crearse (tablas `currencies`, `exchange_rates`). |
| Impuestos | Tabla `tax_codes` (ej. `IVA` 19%, `EXENTO` 0%). Las líneas referencian `tax_code`; las reglas fiscales no se codifican en `domain`. |
| Fuera del MVP | Solicitud de Compra, Nota de Débito de Proveedor, FIFO, depreciación de activos fijos. |
| Estados documentales | `Open`, `Closed`, `PendingApproval`, `Cancelled`. |

---

## 3. Estructura Obligatoria del Proyecto

### Backend: Cargo Workspace (`erp-core/`)
```text
erp-core/
├── Cargo.toml                  # [workspace] resolver = "2", perfil release con LTO
├── Cargo.lock
├── .env.example                # Plantilla de variables (nunca subir .env real)
├── docker-compose.yml          # PostgreSQL 16 local para desarrollo
├── migrations/                 # Migraciones SQL secuenciales (0001_..., 0002_...)
└── crates/
    ├── domain/                 # Entidades, enums, estados, reglas de negocio y cálculos puros (0 deps de red/DB)
    ├── db/                     # Conexión SQLx, repositorios, transacciones ACID, Kardex y motor contable
    └── api/                    # Servidor Axum, middlewares (Auth, RBAC, Idempotency, Audit), DTOs y rutas REST
```
* **Regla de dependencias:** `api` depende de `db` y `domain`. `db` depende de `domain`. `domain` **no** depende de `sqlx` ni `axum`.

### Frontend: React + TypeScript (`erp-web/`)
```text
erp-web/
└── src/
    ├── api/                    # Cliente HTTP con interceptores JWT e Idempotency-Key
    ├── components/
    │   ├── ui/                 # Primitivos limpios (blanco y celeste claro)
    │   ├── erp-grid/           # Grillas maestro-detalle con TanStack Table y navegación por teclado
    │   └── relationship-map/   # Visualizador de trazabilidad documental
    ├── features/               # Módulos por dominio (auth, business-partners, items, sales, purchasing, inventory, banking, accounting)
    ├── lib/                    # money.ts (decimal.js) y formateo tabular-nums
    └── types/                  # Interfaces TypeScript estrictas alineadas con Rust
```

---

## 4. Estándares de Código y Calidad

* **Rust:**
  * Prohibido usar `.unwrap()` o `.expect()` en código de producción (`crates/api` y `crates/db`). Propaga errores con `?` usando `thiserror` mapeado a respuestas HTTP estándar RFC 7807 (`application/problem+json`).
  * Usa SQL explícito verificado con `sqlx::query!` / `sqlx::query_as!`.
  * Todo código entregado debe compilar limpio bajo `cargo check --workspace` y pasar `cargo clippy --workspace -- -D warnings`.
* **Seguridad** (detalle completo en [`docs/seguridad.md`](docs/seguridad.md)):
  * Hashing de contraseñas exclusivamente con **Argon2id**.
  * JWT Access Tokens de vida corta (15 min, firmados con **EdDSA/Ed25519**) + Refresh Tokens opacos rotativos (tabla `refresh_tokens`, con detección de reuso) en cookies `HttpOnly; Secure; SameSite=Strict`.
  * Segregación de funciones: quien crea un documento **nunca** puede aprobarlo.
  * Enfoque local/Chile por defecto: considerar soporte para RUT/Tax ID, IVA (19%) y moneda base sin acoplar reglas fiscales rígidas dentro del núcleo puro.
* **Frontend:**
  * TypeScript en modo `strict: true` (prohibido `any`).
  * Tablas y columnas numéricas deben usar `font-variant-numeric: tabular-nums`.
  * Documentos confirmados se renderizan estrictamente en modo `readOnly`.

---

## 5. Plan de Ejecución por Fases (Trabajar UNA fase a la vez)

**Regla de interacción:** No generes todo el sistema de una sola vez. Ejecuta estrictamente la fase solicitada por el usuario, entrega archivos completos (sin placeholders como `// TODO: implementar aquí`) y verifica que compile y pase pruebas antes de avanzar.

* **Fase 0 — Cimientos y Esquema SQL:**
  * `Cargo.toml` del workspace, `.env.example`, `docker-compose.yml` con PostgreSQL 16 y migraciones secuenciales con **todas las tablas MVP** listadas en [`docs/backend.md` §4](docs/backend.md).
  * Triggers PostgreSQL de inmutabilidad sobre `journal_entries`, `journal_entry_lines` e `inventory_transactions`.
  * `audit_logs` append-only: rol de base de datos de la API con `INSERT`/`SELECT`, sin `UPDATE`/`DELETE`.
* **Fase 1 — Núcleo de Dominio (`crates/domain`):**
  * Entidades, estados (`Open`, `Closed`, `PendingApproval`, `Cancelled`), estructuras de trazabilidad (`BaseRef`), cálculo de impuestos, fórmula de Costo Promedio Ponderado y validación de asientos balanceados.
  * Reglas puras: evaluación de políticas de aprobación (descuento, límite de crédito, monto), validación de período contable abierto y validaciones de rango (cantidades `> 0`, descuentos `0–100`).
  * Pruebas unitarias (`cargo test`) para todo lo anterior.
* **Fase 2 — Seguridad, Configuración y Maestros (`db` + `api`):**
  * **Autenticación completa:** Argon2id, JWT EdDSA, refresh tokens rotativos con detección de reuso, rate limiting de login y 2FA TOTP (obligatorio para roles financieros y administradores).
  * **Autorización:** RBAC granular (`RequirePermission("ar_invoice:create")`) y middleware de `audit_logs`.
  * **Capa HTTP:** `RequestBodyLimitLayer`, CORS con origen exacto, cabeceras de seguridad y middleware `Idempotency-Key`.
  * **CRUD de maestros:** Socios de Negocio, Grupos de Artículos, Maestro de Artículos, Almacenes, Listas de Precios, Monedas y Tipos de Cambio, Códigos de Impuesto, Plan de Cuentas, **Determinación de Cuentas** y Períodos Contables. Todo esto debe existir antes de la Fase 3, que ya genera asientos automáticos.
* **Fase 3 — Inventario, Compras y Aprobaciones (`Procure-to-Pay`):**
  * Movimientos de inventario (Entradas, Salidas, Transferencias) + Kardex con asiento automático.
  * `Orden de Compra` $\rightarrow$ `Entrada de Mercancía` (recalcula costo promedio + asiento automático) $\rightarrow$ `Factura de Proveedor` (validación 3-Way Match + asiento automático) $\rightarrow$ `Nota de Crédito de Proveedor`.
  * **Motor de aprobaciones** (`approval_rules`, `approval_requests`) con SoD, aplicado a Órdenes de Compra y Salidas de Inventario sobre monto X.
* **Fase 4 — Ciclo de Ventas (`Order-to-Cash`) y Tesorería:**
  * `Cotización` $\rightarrow$ `Orden de Venta` (compromete stock; pasa a aprobación si el descuento supera el 15% o se excede el límite de crédito) $\rightarrow$ `Entrega` (rebaja stock físico + asiento de costo de ventas) $\rightarrow$ `Factura de Venta` (cuenta por cobrar + asiento de ingreso/IVA) $\rightarrow$ `Nota de Crédito`.
  * `Pagos Recibidos/Efectuados` con aplicación parcial/total a facturas (SoD: quien crea el proveedor o la OC no aprueba el pago) y Conciliación Bancaria Básica.
* **Fase 5 — Contabilidad, Reportes y Mapa de Relaciones:**
  * Asientos manuales (solo con permiso `journal_entry:create_manual`) y asientos de reverso.
  * Cierre de períodos (`Open` → `Closing` → `Locked`).
  * Endpoint recursivo/grafo del Mapa de Relaciones (`base_*` + aplicaciones de pago + `source_*` de asientos), Balance General, Estado de Resultados y Antigüedad de Saldos.
* **Fase 6 — Frontend Empresarial (`erp-web`):**
  * Vistas maestro-detalle en React + TypeScript + TanStack Table conectadas a la API ya probada, siguiendo [`docs/frontend.md`](docs/frontend.md).
* **Fase 7 — Despliegue y Operación:**
  * Reverse proxy (HSTS, CSP, `X-Frame-Options`), servicio systemd con secretos `chmod 600`, respaldos cifrados 3-2-1 y pruebas periódicas de restauración ([`docs/seguridad.md` §5](docs/seguridad.md)).

---

## 6. Checklist de Entrega por Cada Sesión

Antes de dar por terminada una respuesta de código, verifica internamente:
- [ ] ¿Se usó `Decimal` en lugar de flotantes en toda operación financiera/stock?
- [ ] ¿Las escrituras múltiples están envueltas en una transacción `sqlx::Transaction` con `FOR UPDATE` donde corresponde?
- [ ] ¿El `doc_num` se obtuvo de `document_sequences` dentro de la misma transacción (sin `SERIAL`/`SEQUENCE`)?
- [ ] ¿Se respetó la separación entre `domain`, `db` y `api`?
- [ ] ¿Los endpoints nuevos exigen el permiso RBAC correspondiente y registran en `audit_logs`?
- [ ] ¿Se validó que el período contable esté abierto en documentos con impacto contable?
- [ ] ¿Se incluyeron pruebas unitarias o de integración (`#[sqlx::test]`) para la nueva lógica?
- [ ] ¿Se indicaron los comandos exactos (`sqlx migrate run`, `cargo test`, `cargo clippy`) para validar los cambios en local?
