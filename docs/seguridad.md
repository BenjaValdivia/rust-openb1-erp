# Estándares de Seguridad Empresarial — ERP Estilo SAP Business One

> **Propósito de este documento:** Definir los controles de seguridad de grado empresarial (equivalentes a los estándares de SAP B1) que deben implementarse en el backend Rust, la base de datos y la red. La fase en que se implementa cada control está indicada entre corchetes y corresponde al plan de [`CLAUDE.md` §5](../CLAUDE.md).

---

## 1. Autenticación y Gestión de Sesiones `[Fase 2]`

* **Hashing de Contraseñas:** Usar **Argon2id** (`argon2` crate) con parámetros OWASP recomendados (memoria $\ge 19\text{ MiB}$, iteraciones $\ge 2$, paralelismo $1$). Nunca usar MD5, SHA-256 ni bcrypt con bajo costo.
* **Tokens de Acceso:**
  * **Access Token (JWT):** Vida corta (**15 minutos**), firmado con **EdDSA (Ed25519)**. Contiene `user_id`, `role_ids` y `session_id`.
  * **Refresh Token:** Opaco, criptográficamente aleatorio (32 bytes), almacenado como hash SHA-256 en la tabla `refresh_tokens` (con `family_id`, `used_at` y `revoked_at`) con **rotación obligatoria** en cada uso y detección de reuso (si un refresh token ya usado vuelve a presentarse, se revoca toda la familia de tokens de ese usuario por posible robo).
  * **Almacenamiento en Cliente:** Enviar el Refresh Token exclusivamente mediante cookie `HttpOnly`, `Secure`, `SameSite=Strict` para mitigar ataques XSS.
* **Autenticación Multifactor (2FA / TOTP):** Obligatoria para roles financieros y administradores, opcional para el resto, mediante RFC 6238 (`totp-rs`; secretos en `user_totp_secrets`).
* **Protección contra Fuerza Bruta:** Rate limiting por IP y por usuario (ej. bloqueo temporal progresivo tras 5 intentos fallidos de login).

---

## 2. Control de Acceso Granular (RBAC + Políticas de Negocio)

Un ERP no solo valida *"¿puede acceder a la ruta?"*, sino *"¿qué puede hacer con este documento?"*:

1. **Matriz de Permisos por Módulo y Acción** `[Fase 2]`**:**
   * Permisos granulares: `sales_order:read`, `sales_order:create`, `ar_invoice:create`, `journal_entry:create_manual`, `item_cost:view`.
   * Implementado en Axum mediante extractores/middlewares tipados (`RequirePermission("ar_invoice:create")`).
2. **Segregación de Funciones (SoD - Segregation of Duties)** `[Fases 3–4]`**:**
   * Regla crítica de auditoría: El usuario que crea un Proveedor o una Orden de Compra no debe poder aprobar su propio pago, ni el usuario que solicita un descuento superior al umbral puede aprobar su propia solicitud.
3. **Flujos de Autorización (Approval Workflows)** `[Reglas puras: Fase 1 · Motor: Fase 3]`**:**
   * Si una operación viola una política (ej. *descuento > 15%*, *cliente excede límite de crédito*, *salida de inventario > monto X*), el backend guarda el documento en estado `PendingApproval` y bloquea cualquier transición posterior hasta que un usuario con rol autorizador firme la aprobación.

---

## 3. Integridad Financiera e Inmutabilidad (Anti-Fraude Interno)

* **Inmutabilidad de Registros Contables y Kardex** `[Fase 0]`**:**
  * A nivel de aplicación (Rust) y de base de datos (PostgreSQL Triggers), **bloquear `UPDATE` y `DELETE`** sobre las tablas `journal_entries`, `journal_entry_lines` e `inventory_transactions`.
  * Crear un trigger en PostgreSQL que lance `RAISE EXCEPTION 'Audit violation: financial records are immutable'` si alguien intenta modificar directamente un asiento o movimiento de Kardex incluso conectándose por SQL.
* **Pista de Auditoría Completa (`audit_logs`)** `[Tabla y permisos: Fase 0 · Middleware: Fase 2]`**:**
  * Registrar automáticamente: `timestamp_utc`, `user_id`, `ip_address`, `user_agent`, `entity_type`, `entity_id`, `action` (`CREATE`, `APPROVE`, `CANCEL`, `LOGIN_FAILED`, `PERMISSION_CHANGE`) y `payload_diff` (`JSONB`).
  * Usar un usuario de PostgreSQL para la API que tenga permisos `INSERT` y `SELECT` sobre `audit_logs`, pero **sin permisos `UPDATE` ni `DELETE`**.
* **Cierre de Períodos Contables** `[Maestro: Fase 2 · Cierre: Fase 5]`**:**
  * Tabla `accounting_periods` con estados (`Open`, `Closing`, `Locked`). Ningún documento con fecha de contabilización perteneciente a un período `Locked` puede ser creado ni modificado.

---

## 4. Seguridad en la Capa Web y API (OWASP Top 10) `[API: Fase 2 · Reverse proxy: Fase 7]`

* **Prevención de Inyección SQL:** Uso estricto de consultas parametrizadas con `sqlx` (`$1, $2...`). Prohibido concatenar strings en consultas SQL.
* **Validación Estricta de Entrada:**
  * Límite máximo de tamaño de payload HTTP (`RequestBodyLimitLayer` en Axum, ej. `2 MB` para JSON estándar).
  * Validación de rangos numéricos en dominio (cantidades `> 0`, descuentos entre `0` y `100`, fechas válidas).
* **Cabeceras de Seguridad HTTP (en Reverse Proxy / Axum):**
  * `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
  * `X-Content-Type-Options: nosniff`
  * `X-Frame-Options: DENY`
  * `Content-Security-Policy` restrictiva en el frontend.
  * `CORS` configurado únicamente con el dominio exacto del frontend (nunca `*` en producción).
* **Gestión de Secretos:**
  * Prohibido subir archivos `.env`, claves privadas JWT o credenciales de base de datos al repositorio Git.
  * Permisos `chmod 600` sobre el archivo de variables de entorno en el servidor Linux, propiedad exclusiva del usuario del servicio systemd.

---

## 5. Respaldos Cifrados y Recuperación ante Desastres `[Fase 7]`

* **Regla 3-2-1:** Respaldos automáticos diarios de PostgreSQL (`pg_dump -Fc`) cifrados con `age` o `gpg` antes de salir del servidor hacia un almacenamiento externo (S3 / Backblaze B2 / servidor secundario).
* **Pruebas de Restauración:** Verificar periódicamente la restauración en un entorno aislado para garantizar integridad de datos contables.