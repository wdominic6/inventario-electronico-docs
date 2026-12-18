# Informe Técnico de Construcción y Verificación — Sprint 2 (Semanas 11–14)

**Institución:** Universidad Nacional del Altiplano (UNA Puno) · Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas · Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · **Semestre:** 2026-II · **Grupo:** 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  
**Integrantes activos:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Entregable vinculado:** Capítulo III (Sección 3.3 — Desarrollo de los Sprints) e Issue `docs#6` (*Informe Técnico de Construcción y Verificación*)  

> **Nota organizativa:** Debido al retiro de Quispe Huaman Franklin Victor durante el mes de noviembre, las responsabilidades originalmente previstas para dicho integrante (requisitos, módulo de consultas/ventas y reportes/alertas) fueron asumidas íntegramente por Tito Monteagudo William Dominic, manteniéndose la cobertura completa del alcance con los tres integrantes activos.

---

## a) Objetivo del Sprint 2 (Semanas 11–14)

Construir, integrar, estabilizar y verificar el núcleo transaccional ACID/Kardex de inventario, las transferencias entre sucursales con flujo de estados (`Pendiente`, `En tránsito`, `Recibida`), las consultas multi-sucursal en tiempo real, las alertas automáticas de stock mínimo, los reportes estratégicos (Dashboard gerencial, Kardex cronológico y rotación ABC), la estabilización integral de la interfaz SPA en Vue.js (`C1`–`C12`), el módulo de **Comunicación Interna entre roles** como incremento funcional, el **etiquetado con código de barras Code 128 (`H10`)** y el despliegue web reproducible en entorno de pruebas mediante Docker Compose y Nginx.

---

## b) Funcionalidades e Historias de Usuario Desarrolladas

Al finalizar el Sprint 2 quedaron completadas e integradas en la rama principal (`main`) las siguientes historias de usuario del Product Backlog:

| ID | Funcionalidad / Historia de Usuario | Requisito(s) | Prioridad | Estado |
| :--- | :--- | :---: | :---: | :---: |
| **HU-05** | Registro transaccional de entradas de inventario desde proveedores | `RF04`, `RNF03` | Must | **Completado** |
| **HU-06** | Registro de salidas y bajas de inventario con control de sobregiro ACID | `RF04`, `RNF03` | Must | **Completado** |
| **HU-07** | Transferencias atómicas inmediatas de stock entre sucursales | `RF05`, `RNF03` | Must | **Completado** |
| **HU-08** | Consulta del historial auditable de movimientos y detalle | `RF04`, `RF05` | Should | **Completado** |
| **HU-09** | Búsqueda multicriterio de stock y matriz de disponibilidad cruzada por sucursal | `RF03`, `RNF01` | Must | **Completado** |
| **HU-10** | Alertas automáticas de stock mínimo por sucursal y severidad | `RF07` | Should | **Completado** |
| **HU-11** | Dashboard gerencial, rotación ABC y Kardex cronológico por componente | `RF04`, `RF07` | Should | **Completado** |
| **HU-12** | Despliegue integrado en entorno web de pruebas (Docker Compose + Nginx) | `RNF04`, `RNF05` | Must | **Completado** |
| **HU-13** | Flujo completo de transferencias por estados (`Pendiente`, `En tránsito`, `Recibida`, `Cancelada`) | `RF05`, `RNF03` | Must | **Completado** |
| **HU-14** | Módulo de Comunicación Interna entre roles con prioridad, hilo de respuestas y estado | Incremento | Should | **Completado** |
| **HU-15** | Generación e impresión de etiquetas con código de barras Code 128 (`H10`) | `RF02` | Should | **Completado** |

---

## c) Análisis de las Funcionalidades del Sprint

Durante el análisis operativo y técnico previo a la construcción y estabilización se precisaron las siguientes reglas de negocio y restricciones:

1. **Concurrencia e integridad ACID en movimientos de inventario (`RF04`, `RF05`, `RNF03`):**
   - Toda operación que modifica existencias se ejecuta dentro de `DB::transaction(...)` en MySQL 8.4 (motor InnoDB) aplicando bloqueo pesimista a nivel de fila mediante `SELECT ... FOR UPDATE` (`lockForUpdate()`).
   - En transacciones con múltiples ítems, las líneas se ordenan de forma determinística por `(product_id, location_id)` antes de adquirir bloqueos de fila para prevenir interbloqueos (*deadlocks*).
   - Si una salida o despacho excede el stock disponible en la ubicación solicitada, el backend aborta la transacción con HTTP `409 Conflict` y ejecuta *rollback* completo, garantizando ausencia de saldos negativos.
   - Las bajas por deterioro o uso interno (`reason: 'damaged' | 'internal_use'`) se registran como `Ajuste Negativo` en `movimientos_kardex`.

2. **Máquina de estados y trazabilidad en transferencias entre sucursales (`H8`, `RF05`):**
   - Para evitar alterar los saldos prematuramente mientras la mercadería está en tránsito, se modeló un flujo de cuatro hitos sobre las tablas `transferencias` y `detalles_transferencia`:
     - **Solicitud (`Pendiente` / `Sin Despachar`):** registra la intención de traslado sin modificar el inventario. Permite cancelación (`Cancelada`).
     - **Despacho (`Aprobada` / `En Transito`):** verifica y descuenta el stock en origen con `lockForUpdate()`, registrando el asiento `Traslado Saliente` en `movimientos_kardex`.
     - **Recepción total o parcial (`Recibida Completa` / `Recibida Parcial`):** acredita en destino las cantidades efectivamente recibidas, calcula `cantidad_diferencia` cuando existen mermas en tránsito y genera el asiento `Traslado Entrante` en `movimientos_kardex`.

3. **Comunicación Interna entre roles (`HU-14`):**
   - Se estructuró mensajería operativa en hilos (`id_mensaje_padre` autoreferenciado) asociada opcionalmente a sucursal y componente electrónico, con categorías (`solicitud_stock`, `consulta_venta`, `coordinacion_traslado`, `aviso_general`), prioridades (`normal`, `alta`, `urgente`) y estados (`abierto`, `en_proceso`, `resuelto`).
   - La visibilidad se restringe en servidor mediante `MensajeInterno::scopeVisibleFor` e `isVisibleTo`, mapeando los nombres almacenados en `roles.nombre_rol` (`Administrador`, `Almacén`, `Ventas`) hacia los slugs del contrato (`admin`, `almacen`, `ventas`, `todos`) y devolviendo HTTP `403` ante accesos no autorizados.

4. **Etiquetado técnico con código de barras Code 128 (`H10`, `RF02`):**
   - Cada componente del catálogo puede generar e imprimir una etiqueta técnica bajo el estándar **ISO/IEC 15417 (Code 128B)** incluyendo código SKU, nombre, fabricante, modelo, voltaje de operación, tolerancia y encapsulado sin depender de librerías externas de terceros.

---

## d) Decisiones y Ajustes de Diseño del Sprint

1. **Base de datos y modelado (`DER` de 30 tablas + `migrations` = 31 físicas y UML finales):**
   - Se incorporó la migración `2026_12_08_000001_create_mensajes_internos_table.php` y el seeder `ComunicacionesSeeder.php`, completando en **MySQL 8.4 LTS (InnoDB)** **30 tablas definidas por migraciones (modeladas en el DER) + 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4**.
   - Se actualizaron el Diagrama Entidad-Relación (`docs/uml/DER/05_DER.*`) y los diagramas UML finales en `docs/uml/` (`Casos_de_Uso/`, `Clases/`, `Secuencia/`, `Componentes/` y el proyecto nativo `Diagramas_finales.vpp`).
   - Para el módulo de transferencias por estados se reutilizaron las tablas `transferencias` y `detalles_transferencia` ya existentes en el esquema (configurando `$timestamps = false` en los modelos Eloquent `Transferencia` y `DetalleTransferencia`), evitando migraciones innecesarias y preservando la compatibilidad total con `POST /api/movements/transfer`.

2. **Capa Backend (Laravel 13 + Sanctum 4.0):**
   - Se añadieron los controladores `CommunicationController.php` y `TransferController.php`, sus respectivos recursos (`CommunicationResource.php`, `TransferResource.php`) y solicitudes validadas (`FormRequest` en español bajo `app/Http/Requests/Communication/` y `app/Http/Requests/Transfer/`).
   - Se extendió `StockTransactionService.php` con los métodos `createTransferRequest`, `dispatchTransfer`, `receiveTransfer` y `cancelTransfer`, todos integrados con `AuditService` para registrar bitácora en `logs_auditoria`.
   - En `ReportController.php` y `AlertController.php` se ajustaron los reportes para excluir sucursales inactivas, evitar doble conteo de traslados en rotación global, incluir el día final completo (`23:59:59`) en Kardex y priorizar alertas por severidad y déficit.

3. **Capa Frontend (Vue.js 3.5 + Pinia 4 + Vue Router 5 + Vite 8):**
   - Se implementaron `ComunicacionesView.vue` (`/comunicaciones`), `comunicacion.store.js` (limpiado automáticamente al cerrar sesión en `auth.store.js`), `TransferenciasEstadoView.vue` (`/almacen/transferencias-estado`), el generador SVG puro `src/utils/code128.js` (107 patrones verificados) y el modal imprimible `EtiquetaProductoModal.vue`.
   - En `AppSidebar.vue` se organizaron secciones colapsables por rol y se añadió el acceso directo **Comunicación** con indicador numérico en tiempo real de mensajes pendientes.
   - Se ejecutó la estabilización integral de los doce defectos funcionales de interfaz (`C1`–`C12`): vista real `SinAccesoView.vue`, paginación real del catálogo (43 productos sembrados), precios decimales (`step="0.01"`), selectores por nombre para categorías/sucursales/ubicaciones, reseteo de formulario entre modos, interceptor global `401` y filtros completos en `HistorialView.vue`.

4. **Infraestructura y despliegue (`Docker Compose + Nginx`):**
   - Se consolidó `infra/compose.prod.yaml`, `infra/nginx/prod.conf` y `.env.prod.example` para ejecutar Laravel con `APP_ENV=production` y `APP_DEBUG=false`, servir la compilación estática `frontend/dist` mediante Nginx y exponer cabeceras de seguridad (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, ocultando `X-Powered-By`).

---

## e) Implementación Realizada y Participación del Equipo

| Integrante | Rol en el Sprint 2 | Aportes Verificados en Repositorios |
| :--- | :--- | :--- |
| **Tito Monteagudo William Dominic** | Líder Técnico · Backend Transaccional · Frontend Ventas/Reportes/Comunicación y Estabilización · Infraestructura | Implementación de `CommunicationController`, `TransferController`, extensión ACID de `StockTransactionService`, `CommunicationFeatureTest` y `TransferWorkflowFeatureTest` (`backend PR #43`); estabilización integral frontend `C1`–`C12` (`frontend PR #22`); vistas `ComunicacionesView`, `TransferenciasEstadoView`, `code128.js` y `EtiquetaProductoModal` (`frontend PR #23`); perfil de despliegue `infra#2` (`infra PR #7`). |
| **Quispe Cruz Anthony Junior** | Backend BD/Consultas · QA (PHPUnit, Pint, Postman) · Modelado DER/UML | Correcciones `A1`–`A9` en consultas/reportes/alertas; migración `2026_12_08_000001_create_mensajes_internos_table.php` y `ComunicacionesSeeder.php` (`backend PR #40`); evidencias QA PHPUnit/Pint/concurrencia/Postman (`backend PR #41`); actualización de **DER** (`30 tablas` de esquema + `1` `migrations` = `31` tablas físicas) y diagramas UML (`docs PR #20`). |
| **Vilca Carpio Carlos Daniel** | Frontend Base (UI/UX, Catálogo y Almacén) · Documentación de Usuario y Prototipos | Base inicial de vistas y servicios de catálogo, movimientos y barra lateral (`frontend PR #12`); elaboración del instrumento de validación operativa y apoyo en capturas/documentación de usuario. |

---

## f) Pruebas Realizadas y Resultados Obtenidos

### 1. Pruebas automatizadas en Backend (`PHPUnit 12.5` + `Laravel Pint`)

Ejecutadas en entorno controlado sobre base de datos de pruebas en **MySQL 8.4 LTS** (tanto en contenedor local `app_backend` como en GitHub Actions `Backend CI`):

- **Suite PHPUnit 12.5:** **44 pruebas aprobadas (1 336 aserciones)**, `0` fallos, distribuidas en:
  - `ExampleTest` (1 prueba)
  - `AuthFeatureTest` (5 pruebas: login válido, `401` credenciales inválidas, `403` usuario inactivo, `/me` y `/logout`, bloqueo RBAC por rol)
  - `BranchLocationFeatureTest` (3 pruebas: filtros, CRUD sucursales/ubicaciones y bloqueo `409` con stock activo)
  - `CatalogFeatureTest` (4 pruebas: categorías, sincronización de `stock_minimos`, bloqueo a rol `ventas`)
  - `MovementTransactionFeatureTest` (entradas, salidas ACID, traslados inmediatos, validación de ubicación cruzada y duplicados)
  - `StockConcurrencyFeatureTest` (prueba paralela real con dos procesos PHP compitiendo con `SELECT ... FOR UPDATE` sobre stock `10`, verificando saldo final `4` y rechazo `409 Conflict`)
  - `ReportsFeatureTest` (buscador multicriterio, disponibilidad cruzada, alertas prioritarias, exclusión de sedes inactivas, Kardex y rotación sin duplicación)
  - `UserAuditFeatureTest` (CRUD de usuarios, bitácora `logs_auditoria` y protección contra auto-desactivación de administrador)
  - `CommunicationFeatureTest` (3 pruebas: ciclo completo de hilo y respuestas, ocultamiento `403` entre roles, validación en español `422`)
  - `TransferWorkflowFeatureTest` (3 pruebas: flujo completo `Pendiente → En tránsito → Recibida`, recepción parcial con cálculo de diferencia y cancelación/bloqueo a `ventas`)
- **Análisis estático de estilo (`Laravel Pint`):** **PASS** sobre **161 archivos PHP**.
- **Colección API (`Postman / Newman`):** Ejecución documentada en `backend/postman/evidencias/postman-newman.log` sobre los módulos base; queda programada su actualización con los nuevos endpoints `/api/communications*` y `/api/transfers*` en el cierre final de QA.

### 2. Verificación Frontend y Estática (`Oxlint` + `ESLint` + `Vite 8`)

- **`npm run lint` (`oxlint` + `eslint`):** **PASS** con `0` errores y `0` advertencias.
- **`npm run build` (`Vite 8`):** Compilación de producción exitosa empaquetando **118 módulos**.
- **Verificación unitaria de Code 128 (`code128.js`):** Validación algorítmica de los **107 patrones ISO/IEC 15417**, dígito verificador módulo 103 y ancho total múltiplo exacto de `11n + 2` módulos.

### 3. Verificación de Infraestructura y Despliegue Web (`Docker Compose + Nginx`)

- **`Infra CI` (`nginx -t` y validación de manifiestos):** **PASS** (`compose.yaml`, `compose.prod.yaml`, `nginx/default.conf`, `nginx/prod.conf`).
- **Verificación HTTP en vivo (`http://localhost:8000`):** Confirmados `POST /api/auth/login` (`200`), `GET /api/communications/summary` (`open=1, in_process=1, resolved=1, pending=2`), `GET /api/communications` (3 hilos sembrados) y `GET /api/transfers` (`200`).

---

## g) Incremento Funcional Obtenido

Al cierre del Sprint 2 se dispone de un sistema web cliente-servidor **íntegramente integrado, estabilizado y desplegable**, que cubre:
1. Seguridad RBAC (`admin`, `almacen`, `ventas`), gestión de usuarios y auditoría inalterable.
2. Catálogo técnico electrónico con atributos especializados, ubicaciones físicas (estante/nivel/casillero) y **etiquetas Code 128 imprimibles**.
3. Motor transaccional ACID para entradas, salidas/bajas, traslados inmediatos y **transferencias multi-etapa por estados (`H8`)** con historial Kardex.
4. Consultas de stock multi-sucursal en tiempo real, alertas de déficit por severidad, Dashboard gerencial y rotación ABC base.
5. **Módulo de Comunicación Interna entre roles** integrado en la barra lateral con contador de hilos pendientes en tiempo real.
6. Entorno reproducible en Docker Compose + Nginx listo para demostración y validación operativa en campo.

---

## h) Dificultades, Correcciones y Mejoras Aplicadas

| Dificultad / Hallazgo | Causa Raíz | Solución Implementada |
| :--- | :--- | :--- |
| Reorganización de carga tras salida de integrante | Retiro de Quispe Huaman Franklin Victor en noviembre | Reasignación formal de Ventas, Consultas, Reportes y estabilización Frontend al Líder Técnico sin afectar el alcance. |
| 12 defectos de integración en la interfaz SPA (`C1`–`C12`) | Falta de sincronización con contratos paginados y campos decimales | Corrección sistemática en `frontend PR #22` (vistas faltantes, paginación del catálogo, selects por nombre y limpieza de formularios). |
| Mapeo de nombres de rol y estados con acento en MySQL | `roles.nombre_rol` usa `'Almacén'` y `CHECK` de `transferencias` exige `'En Transito'` sin tilde | Normalización bidireccional mediante `MensajeInterno::roleSlug()` y constantes de estado en `Transferencia`/`TransferResource`. |
| Error del compilador Vue SFC en `EtiquetaProductoModal.vue` | Cadena `</script>` dentro de plantilla HTML rompía el bloque `<script setup>` | Generación limpia de ventana de impresión mediante `win.document.close(); win.focus(); win.print()` sin script embebido. |
| Formateo masivo accidental en archivos frontend no relacionados | Ejecución global de `npm run format` tocó 17 archivos previos | Reversión selectiva a los 7 archivos modificados y 7 nuevos del Sprint 2 (`frontend PR #23`), verificado con `npm run lint`. |

---

## i) Evidencias y Trazabilidad de Repositorios

| Repositorio | Pull Requests / Commits Clave (`main`) | Pipeline CI (GitHub Actions) | Evidencia Documental |
| :--- | :--- | :---: | :--- |
| `wdominic6/inventario-electronico-backend` | `PR #40`, `PR #41`, `PR #42`, `PR #43` (`672c53b`) | `Backend CI` **PASS** (`49066763016`) | `44 tests` (1 336 assertions) + `Pint 161 files` |
| `wdominic6/inventario-electronico-frontend` | `PR #22` (`8063531`), `PR #23` (`06752a6`) | `Frontend CI` **PASS** (`49066768886`) | `Oxlint` + `ESLint` + `Vite build` (118 módulos) |
| `wdominic6/inventario-electronico-infra` | `PR #7` (`ee6e290`) | `Infra CI` **PASS** (`47712724216`) | `compose.prod.yaml` + `nginx/prod.conf` (`nginx -t`) |
| `wdominic6/inventario-electronico-docs` | `PR #19`, `PR #20`, `PR #21` (`0f8512e`) | — | DER (30 tablas + `migrations` = 31 físicas), diagramas UML, backlog e informes |
