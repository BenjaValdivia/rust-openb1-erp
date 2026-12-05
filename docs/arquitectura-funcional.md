# Arquitectura Funcional MVP: ERP Inspirado en SAP Business One

Este documento define las funcionalidades esenciales para construir un sistema ERP robusto, enfocado en los ciclos operativos centrales (**Order-to-Cash**, **Procure-to-Pay** y **Record-to-Report**), manteniendo la trazabilidad documental y la automatización contable que caracterizan a SAP Business One.

## 1. Datos Maestros (Core Data)

Base estructural requerida para que cualquier flujo transaccional opere de forma íntegra y sin redundancia de datos.

* **Socios de Negocio (Business Partners):**

  * Entidad única unificada con un atributo de tipo (`Cliente`, `Proveedor`, `Lead`), evitando duplicar registros cuando un cliente también actúa como proveedor.

  * Incluye datos fiscales (RUT/Tax ID), direcciones de facturación/despacho, condiciones de pago, listas de precios asignadas y límite de crédito.

* **Maestro de Artículos (Item Master Data):**

  * Gestión de productos físicos, servicios y activos fijos.

  * Propiedades de control: *¿Es artículo de inventario?*, *¿Es artículo de venta?*, *¿Es artículo de compra?*.

  * Parámetros logísticos y financieros: Unidad de medida, método de valoración (`Promedio Ponderado` en el MVP; `FIFO` fuera del MVP) y niveles de stock (mínimo, máximo y punto de reorden).

* **Listas de Precios:**

  * Capacidad de asignar distintos precios base a un mismo artículo según el segmento de cliente, moneda o volumen de compra.

* **Configuración Base:**

  * Monedas y tipos de cambio (moneda base CLP; cada documento guarda la moneda y el tipo de cambio al momento de crearse).

  * Códigos de impuesto (ej. IVA 19%, Exento).

  * Períodos contables (`Abierto` / `En cierre` / `Bloqueado`).

## 2. Ventas y Clientes (Order-to-Cash)

El flujo debe permitir arrastrar la información de un documento al siguiente ("Copiar a" / "Copiar de") sin redigitar datos, gestionando automáticamente el estado de cada documento (`Abierto` / `Cerrado`).

1. **Cotización de Venta:** Oferta comercial sin impacto contable ni de inventario.

2. **Orden de Venta (Pedido):** Compromete el stock (aumenta el stock *Comprometido*, reduciendo el *Disponible* sin alterar aún el stock físico).

3. **Entrega (Guía de Despacho):** Rebaja el stock físico del almacén y genera el asiento contable de costo de ventas (cuando aplica inventario permanente).

4. **Factura de Venta (Deudores):** Genera la cuenta por cobrar al cliente, calcula impuestos (ej. IVA) y consolida el ingreso contable.

5. **Nota de Crédito:** Utilizada para devoluciones físicas (reingresa stock al almacén) o anulaciones/descuentos financieros.

## 3. Compras y Proveedores (Procure-to-Pay)

Espejo operativo del módulo de ventas, enfocado en el abastecimiento y control de costos.

1. **Orden de Compra:** Aumenta el stock *Pedido* (en tránsito) sin afectar el inventario físico. *(La Solicitud de Compra previa queda fuera del MVP.)*

2. **Entrada de Mercancía (Recepción):** Ingresa el stock físico al almacén, recalcula el costo promedio ponderado del artículo y registra la provisión contable.

3. **Factura de Proveedores:** Genera la cuenta por pagar y cuadra contra la recepción de mercancía mediante validación **3-Way Match** (*Orden de Compra vs. Recepción vs. Factura*).

4. **Nota de Crédito de Proveedor:** Para devoluciones de mercancía o ajustes de precios facturados. *(La Nota de Débito de Proveedor queda fuera del MVP.)*

## 4. Gestión de Inventarios y Almacenes

Control exacto de existencias físicas, ubicaciones y valorización en tiempo real.

* **Multialmacén (Multi-warehouse):** Control de stock segregado por bodega (ej. *Bodega Central*, *Bodega Mermas*, *Bodega Tránsito*) dentro de un mismo artículo.

* **Movimientos de Inventario:**

  * Entradas de mercancía sin orden previa (ajustes positivos, inventario inicial).

  * Salidas de mercancía por consumo interno, muestras o mermas.

  * Transferencias de stock entre almacenes.

* **Kardex / Auditoría de Stock:** Registro histórico e inmutable de cada transacción que alteró la cantidad o el costo unitario de un producto.

## 5. Gestión Bancaria y Pagos

Control del flujo de caja y liquidación de documentos abiertos.

* **Pagos Recibidos (Cobranza):** Cruce de medios de pago (transferencia, efectivo, tarjeta, cheque) contra una o múltiples facturas de clientes abiertas, cerrando la deuda total o parcialmente.

* **Pagos Efectuados:** Liquidación de facturas de proveedores abiertas.

* **Conciliación Bancaria Básica:** Herramienta para cruzar los movimientos registrados en el ERP contra la cartola o extracto bancario.

## 6. Finanzas y Contabilidad Automática (El corazón de SAP B1)

La principal ventaja arquitectónica de SAP B1 es que **los usuarios operativos no crean asientos contables manuales**; el sistema los dispara automáticamente en segundo plano mediante reglas de negocio.

* **Plan de Cuentas:** Estructura jerárquica multinivel (`Activos`, `Pasivos`, `Patrimonio`, `Ingresos`, `Costos`, `Gastos`).

* **Determinación de Cuentas de Mayor:** Matriz de reglas que mapea qué cuenta contable se afecta automáticamente al vender, comprar, cobrar o mover inventario (ej. `Almacén X + Grupo de Artículo Y = Cuenta de Inventario Z`).

* **Asientos Contables Manuales:** Módulo exclusivo para contadores destinado a ajustes de cierre, depreciaciones, provisiones o pago de nóminas/impuestos.

* **Informes Financieros Base:**

  * Balance General.

  * Estado de Resultados (P&L).

  * Antigüedad de Saldos (Cartera vencida de clientes y proveedores).

## 7. Características Transversales (El ADN de SAP B1)

Mecánicas técnicas indispensables para replicar la experiencia y seguridad de SAP Business One:

### A. Trazabilidad Documental (Mapa de Relaciones)

Almacenar las referencias de origen (`BaseEntry`, `BaseType` y `BaseLine`) en cada línea de documento hijo. Los pagos se vinculan a las facturas que liquidan mediante tablas de aplicación, y cada asiento guarda una referencia a su documento origen. Combinando estas tres fuentes se reconstruye el árbol completo de operaciones: de qué Orden de Venta nació una Entrega, qué Factura la consolidó, qué Pago la liquidó y qué Asientos Contables generó cada paso.

### B. Inmutabilidad de Documentos

Los documentos con impacto contable o de inventario (Entregas, Recepciones, Facturas, Pagos) **nunca se editan ni se eliminan** una vez creados. Cualquier error debe corregirse mediante un documento de reversión formal (Nota de Crédito, Cancelación o Asiento de Reverso) para garantizar la integridad de la auditoría.

### C. Flujos de Autorización (Approval Workflows)

Motor de reglas simples evaluadas antes de confirmar la creación de un documento (ej. *"Si el descuento de línea supera el 15% o el cliente excede su límite de crédito, la Orden se guarda en estado `Pendiente de Aprobación` y bloquea su paso a Entrega"*). El usuario que crea el documento nunca puede aprobarlo (segregación de funciones; ver [`seguridad.md`](seguridad.md)).

## 8. Roadmap de Construcción (MVP)

El plan oficial por fases está en [`CLAUDE.md` §5](../CLAUDE.md). Como los asientos se generan automáticamente desde la primera transacción, el Plan de Cuentas y la Determinación de Cuentas se construyen **antes** que los ciclos operativos, no al final.

| Fase | Alcance Principal |
| ----- | ----- |
| **Fase 0** | Esquema SQL completo, triggers de inmutabilidad y auditoría append-only. |
| **Fase 1** | Núcleo de dominio: estados, trazabilidad, impuestos, costo promedio, cuadratura contable y reglas de aprobación. |
| **Fase 2** | Seguridad (autenticación, RBAC, auditoría) y todos los maestros, incluidos el Plan de Cuentas, la Determinación de Cuentas y los Períodos Contables. |
| **Fase 3** | Movimientos de inventario + Kardex, ciclo de Compras con 3-Way Match y motor de aprobaciones. |
| **Fase 4** | Ciclo de Ventas, Pagos Recibidos/Efectuados y Conciliación Bancaria Básica. |
| **Fase 5** | Asientos manuales, cierre de períodos, Mapa de Relaciones y Reportes Financieros. |
| **Fase 6** | Frontend empresarial. |
| **Fase 7** | Despliegue, endurecimiento y respaldos. |

**Fuera del MVP:** Solicitud de Compra, Nota de Débito de Proveedor, valoración FIFO y depreciación automática de activos fijos.
