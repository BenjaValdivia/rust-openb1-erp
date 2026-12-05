# Documentación — ERP Open Source Estilo SAP Business One

## Jerarquía

```
CLAUDE.md                      ← RECTOR: reglas innegociables, decisiones cerradas, fases 0–7
│                                (prevalece ante cualquier contradicción)
└── docs/
    ├── arquitectura-funcional.md  ← QUÉ construir: módulos, flujos de negocio, alcance del MVP
    ├── backend.md                 ← CÓMO en Rust: stack, invariantes del dominio, esquema de tablas
    ├── frontend.md                ← CÓMO en React: stack, identidad visual, componentes, carpetas
    └── seguridad.md               ← CONTROLES: autenticación, RBAC/SoD, auditoría, respaldos
```

## Dónde se define cada concepto transversal

| Concepto | Fuente principal | También en |
|---|---|---|
| Decimal / prohibición de flotantes | `CLAUDE.md` §1.1 | backend §1, frontend §3 |
| Trazabilidad (`base_*`, `open_qty`, pagos, asientos) | `CLAUDE.md` §1.3 | backend §3.A, funcional §7.A, frontend §3.2 |
| Inmutabilidad y documentos de reversa | `CLAUDE.md` §1.2 | backend §3.B, seguridad §3, frontend §3.3 |
| Bloqueo `FOR UPDATE` y costo promedio | backend §3.C | `CLAUDE.md` §1.4 |
| Contabilidad automática | backend §3.D | `CLAUDE.md` §1.5, funcional §6 |
| Idempotency-Key | backend §3.E | `CLAUDE.md` §1.6, frontend §5 |
| Aprobaciones y segregación de funciones | seguridad §2 | funcional §7.C, `CLAUDE.md` Fases 1, 3 y 4 |
| Autenticación (JWT, refresh, 2FA) | seguridad §1 | `CLAUDE.md` §4 y Fase 2 |
| Períodos contables | seguridad §3 | `CLAUDE.md` §1.2, backend §3.D |
| Esquema de tablas y tipos `NUMERIC` | backend §4 | `CLAUDE.md` §1.1 |
| Correlativos sin saltos (`document_sequences`) | backend §3.F | `CLAUDE.md` §1.7 |
| Decisiones de diseño (UUID, valoración, moneda, impuestos) | `CLAUDE.md` §2 | — |

## Fases y documentos que aplican

| Fase | Alcance | Leer |
|---|---|---|
| 0 | Workspace, Docker, esquema SQL, triggers de inmutabilidad | backend §2 y §4, seguridad §3 |
| 1 | Núcleo de dominio puro | backend §3, funcional |
| 2 | Seguridad, configuración y maestros | seguridad §1, §2 y §4, funcional §1 y §6 |
| 3 | Inventario, compras y aprobaciones | funcional §3 y §4, backend §3.C y §3.D |
| 4 | Ventas y tesorería | funcional §2 y §5 |
| 5 | Contabilidad, reportes y mapa de relaciones | funcional §6 y §7, backend §3.A |
| 6 | Frontend | frontend |
| 7 | Despliegue y respaldos | seguridad §4 y §5 |

## Registro de inconsistencias resueltas (2026-12-05)

| # | Inconsistencia | Resolución |
|---|---|---|
| 1 | Dos roadmaps distintos y contabilidad al final | El funcional apunta a `CLAUDE.md`. El Plan de Cuentas y la Determinación de Cuentas pasan a la Fase 2. |
| 2 | Controles de seguridad sin fase asignada | Asignados en `CLAUDE.md` §5 y etiquetados `[Fase N]` en `seguridad.md`. Se añade la Fase 7 (despliegue). |
| 3 | Falta `accounting_periods` en el esquema | Agregada en backend §4. |
| 4 | Falta tabla de refresh tokens | `refresh_tokens` y `user_totp_secrets` agregadas. |
| 5 | Sin documentos de movimientos de inventario | `inventory_entries`, `inventory_exits` e `inventory_transfers` agregadas (con líneas). |
| 6 | Huecos en el alcance de compras y tesorería | `ap_credit_notes`, `bank_accounts` y `bank_statement_lines` agregadas. Solicitud de compra y nota de débito quedan fuera del MVP. |
| 7 | Impuestos, moneda y `open_qty` sin definir | `tax_codes`, `currencies` y `exchange_rates` agregadas. `open_qty` es explícito en las líneas. |
| 8 | FIFO vs. promedio ponderado | Solo promedio ponderado en el MVP. |
| 9 | `base_entry` UUID vs. BIGINT | PK `UUID` + `doc_num BIGINT` visible al usuario. |
| 10 | Pagos fuera de `base_*` | Documentado: tablas de aplicación + `journal_entries.source_*`. |
| 11 | Dos candidatos a `CLAUDE.md` | Reglas maestras → `CLAUDE.md` en la raíz; el resto a `docs/`. |
| 12 | Árboles de carpetas divergentes | Unificados: `docker-compose.yml`, `.env.example` y `features/auth/` presentes en todos. |
