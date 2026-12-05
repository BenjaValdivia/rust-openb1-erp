# Especificación Técnica del Frontend — ERP Estilo SAP Business One

> **Propósito de este documento:** Servir como guía arquitectónica y de diseño UI/UX para construir con Claude una interfaz empresarial rápida, densa en información, operable por teclado y visualmente limpia. Se implementa en la **Fase 6** del plan de [`CLAUDE.md`](../CLAUDE.md), sobre una API ya probada.

---

## 1. Stack Tecnológico Recomendado

* **Framework:** React 19 + TypeScript (modo `strict: true` obligatorio).
* **Bundler:** Vite (arranque instantáneo y builds ligeros de estáticos para servir detrás de Nginx/Caddy).
* **Estilos:** Tailwind CSS + componentes primitivos accesibles (**Radix UI** o **shadcn/ui** personalizados).
* **Gestión de Estado Servidor / Caché:** **TanStack Query (React Query)** para invalidación automática de caché (ej. al confirmar una Entrega, invalida automáticamente el stock del artículo y el estado de la Orden de Venta).
* **Grillas Empresariales (Crítico para ERP):** **TanStack Table v8** (o **AG Grid Community**) para las líneas de documentos (Ordenes, Facturas, Asientos) con edición en línea, navegación por teclado (`Tab`, `Enter`, flechas) y totales dinámicos.
* **Formularios y Validación:** **React Hook Form** + **Zod** (esquemas espejo de los DTOs de Rust).
* **Gráficos e Informes:** **Recharts** o **Apache ECharts** (para dashboards financieros y antigüedad de saldos).
* **Iconografía:** `lucide-react` (trazo limpio y uniforme).

---

## 2. Identidad Visual y Principios UX Empresarial

* **Paleta de Colores (Sobria y de baja fatiga visual):**
  * Fondo principal: Blanco puro (`#FFFFFF`) y gris muy claro (`#F8FAFC`) para áreas de trabajo.
  * Acento primario: Celeste claro / Azul corporativo suave (`#0EA5E9` / `#38BDF8`) para acciones principales, focos de celda activa y estados seleccionados.
  * Bordes y separadores: Gris sutil (`#E2E8F0`) de `1px` para delimitar grillas sin ruido visual.
  * Estados documentales (Badges):
    * `Abierto` (Open): Celeste claro (`#E0F2FE` texto `#0369A1`).
    * `Cerrado` (Closed): Gris neutro (`#F1F5F9` texto `#475569`).
    * `Pendiente Aprobación`: Ámbar suave (`#FEF3C7` texto `#B45309`).
    * `Cancelado / Reversado`: Rojo suave (`#FEE2E2` texto `#B91C1C`).
* **Tipografía y Números:**
  * Interfaz: `Inter` o `IBM Plex Sans`.
  * **Obligatorio en montos, códigos y cantidades:** `font-variant-numeric: tabular-nums` (fuente monoespaciada o tabular) para que las columnas de Debe, Haber, Precios y Stock queden perfectamente alineadas verticalmente.

---

## 3. Patrones de Interfaz Clave (Experiencia SAP B1)

Claude debe construir vistas reutilizando estos 4 componentes maestros:

### 1. Vista Maestro-Detalle de Documentos (`DocumentFormLayout`)
Todas las pantallas transaccionales (Cotización, Orden de Venta, Entrega, Factura, Orden de Compra, Recepción) comparten la misma anatomía:
* **Barra Superior de Acción:** Número de documento (`doc_num`), Estado (`Abierto`/`Cerrado`/`Pendiente Aprobación`/`Cancelado`), botón **"Copiar de..."** (para arrastrar documentos base), botón **"Copiar a..."** (para generar el documento siguiente) y botón **"Ver Mapa de Relaciones"**.
* **Cabecera (3 columnas):** Datos del Socio de Negocio (código, nombre, límite de crédito disponible), Fechas (contabilización, vencimiento, documento) y Moneda / Lista de precios.
* **Grilla Central de Líneas (Editable):**
  * Columnas: `#`, `Código Artículo` (con buscador rápido / modal `F2`), `Descripción`, `Almacén`, `Cantidad`, `Precio Unitario`, `% Descuento`, `Indicador Impuesto`, `Total Línea`.
  * Cálculo instantáneo en cliente con `decimal.js` (nunca `Number` flotante nativo de JS para totales visuales) antes de enviar al backend.
* **Pie de Documento:** Observaciones, Subtotal, Descuento General, Impuestos (IVA) y Total Documento.

### 2. Modal de Mapa de Relaciones (`RelationshipMapModal`)
* Visualización en árbol o grafo horizontal (usando `@xyflow/react` o nodos SVG limpios) que muestra toda la cadena trazable:
  `Cotización #102` $\rightarrow$ `Orden de Venta #450` $\rightarrow$ `Entrega #310` $\rightarrow$ `Factura #890` $\rightarrow$ `Pago Recibido #215` + `Asiento Contable #1204`.
* Al hacer clic en cualquier nodo, navega directamente a ese documento en modo lectura.
* Los datos vienen ya resueltos desde el endpoint del Mapa de Relaciones del backend. Ese endpoint combina las referencias `base_*`, las aplicaciones de pago a facturas y el documento origen de cada asiento, así que el frontend no reconstruye el grafo.

### 3. Modo Estricto de Solo Lectura en Documentos Confirmados
* Si un documento ya está guardado en base de datos y es inmutable (ej. Factura o Entrega), todos los inputs y celdas de la grilla se renderizan bloqueados (`readOnly`), mostrando únicamente acciones permitidas: *Imprimir PDF*, *Ver Asiento Contable*, *Copiar a Nota de Crédito* o *Mapa de Relaciones*.

### 4. Productividad por Teclado
* Atajos globales estilo ERP:
  * `Ctrl + K`: Paleta de comandos para saltar a cualquier módulo o buscar artículo/cliente.
  * `Tab` / `Enter` en la última celda de una fila: Agrega automáticamente una nueva línea en la grilla.
  * `Esc`: Cierra modales de búsqueda sin perder el foco de la celda actual.

---

## 4. Estructura de Carpetas del Frontend

```text
erp-web/
├── src/
│   ├── api/                    # Cliente HTTP (fetch/axios con interceptores JWT e Idempotency-Key)
│   ├── components/
│   │   ├── ui/                 # Botones, inputs, modales, badges
│   │   ├── erp-grid/           # Grilla maestro-detalle reutilizable con TanStack Table
│   │   └── relationship-map/   # Visualizador de trazabilidad documental
│   ├── features/
│   │   ├── auth/               # Login, manejo de sesión y guardas por permiso (RBAC)
│   │   ├── business-partners/  # Clientes y Proveedores
│   │   ├── items/              # Maestro de artículos y stock por almacén
│   │   ├── sales/              # Cotizaciones, Órdenes, Entregas, Facturas, Notas Crédito
│   │   ├── purchasing/         # Órdenes compra, Recepciones, Facturas proveedor
│   │   ├── inventory/          # Entradas, Salidas, Transferencias y Kardex
│   │   ├── banking/            # Pagos recibidos y efectuados
│   │   └── accounting/         # Plan de cuentas, Asientos y Reportes financieros
│   ├── lib/
│   │   └── money.ts            # Helpers con decimal.js y formateo tabular-nums
│   └── types/                  # Interfaces TypeScript alineadas con los structs de Rust
```

---

## 5. Instrucciones Directas para Claude (Prompt de Trabajo)

1. *"Usa TypeScript estricto (`no any`) y valida todos los formularios con Zod."*
2. *"Usa `decimal.js` para cualquier cálculo de totales, descuentos o impuestos en el frontend."*
3. *"Genera automáticamente un `UUID v4` como header `Idempotency-Key` en cada mutación de creación de documentos."*
4. *"Mantén una interfaz limpia en blanco y celeste claro, priorizando densidad de datos, alineación tabular de cifras y navegación fluida con teclado."*