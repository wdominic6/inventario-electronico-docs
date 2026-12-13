# Product Backlog Final, Matriz de Trazabilidad y Verificación del Software

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  
**Institución:** Universidad Nacional del Altiplano (UNA Puno) – Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software – Semestre 2026-II – Grupo 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes activos:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  

*(Nota organizativa: Quispe Huaman Franklin Victor se retiró del proyecto en noviembre; sus responsabilidades de especificación de requisitos, consultas/ventas y reportes/alertas fueron asumidas por Tito Monteagudo William Dominic, conservando íntegramente el alcance bajo la estructura oficial de tres Sprints).*

---

## 1. Product Backlog Consolidado (`HU-01` – `HU-19`)

El Product Backlog consolidado recoge las historias de usuario priorizadas bajo el esquema **MoSCoW** (*Must* / *Should*), alineadas con los requisitos funcionales (`RF01`–`RF08`), requisitos no funcionales (`RNF01`–`RNF05`), incrementos del Sprint 2, mejoras derivadas de la validación operativa en campo del Sprint 3 y el stack real implementado (**Laravel 13**, **Laravel Sanctum 4.0**, **MySQL 8.4 LTS InnoDB**, **Vue.js 3.5**, **Pinia 4**, **Vue Router 5**, **Vite 8** y **Docker Compose + Nginx**).

### 1.1 Resumen del Product Backlog (3 Sprints)

| ID | Historia de Usuario | Requisito | Rol Solicitante | Prioridad | Sprint | Estado |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **HU-01** | Autenticación con token Sanctum y control de acceso por rol | `RF01`, `RNF02` | Todos los usuarios | Must | Sprint 1 | **Completado** |
| **HU-02** | Gestión de usuarios, asignación de sucursal y bitácora de auditoría | `RF08`, `RNF02` | Administrador | Must | Sprint 1 | **Completado** |
| **HU-03** | Administración de sucursales y ubicaciones físicas en estantería | `RF06` | Administrador / Almacén | Should | Sprint 1 | **Completado** |
| **HU-04** | Gestión de catálogo técnico de componentes electrónicos | `RF02` | Administrador / Almacén | Must | Sprint 1 | **Completado** |
| **HU-05** | Registro transaccional de entradas de inventario desde proveedores | `RF04`, `RNF03` | Almacén / Administrador | Must | Sprint 2 | **Completado** |
| **HU-06** | Registro de salidas de inventario con control de sobregiro ACID | `RF04`, `RNF03` | Almacén / Administrador | Must | Sprint 2 | **Completado** |
| **HU-07** | Transferencias atómicas inmediatas de stock entre sucursales | `RF05`, `RNF03` | Almacén / Administrador | Must | Sprint 2 | **Completado** |
| **HU-08** | Consulta del historial auditable de movimientos y detalle | `RF04`, `RF05` | Almacén / Administrador | Should | Sprint 2 | **Completado** |
| **HU-09** | Búsqueda multicriterio de stock y disponibilidad entre sucursales | `RF03`, `RNF01` | Ventas / Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-10** | Alertas automáticas de stock mínimo por sucursal y criticidad | `RF07` | Admin / Almacén / Ventas | Should | Sprint 2 | **Completado** |
| **HU-11** | Dashboard gerencial, rotación ABC base y Kardex cronológico | `RF04`, `RF07` | Administrador / Almacén | Should | Sprint 2 | **Completado** |
| **HU-12** | Despliegue integrado en entorno web de pruebas (Docker + Nginx) | `RNF04`, `RNF05` | Equipo / Docente | Must | Sprint 2 | **Completado** |
| **HU-13** | Flujo de estados en transferencias (`Pendiente`, `En tránsito`, `Recibida`, `Cancelada`) | `RF05`, `RNF03` | Almacén / Administrador | Must | Sprint 2 | **Completado** |
| **HU-14** | Comunicación Interna entre roles con prioridad, hilo y estado | Incremento | Todos los usuarios | Should | Sprint 2 | **Completado** |
| **HU-15** | Generación e impresión de etiquetas con código de barras Code 128 (`H10`) | `RF02` | Todos / Almacén | Should | Sprint 2 | **Completado** |
| **HU-16** | Modelo ABC valorizado con Curva de Pareto (Lima Camizan, 2024) y KPIs de salud (Chávez Palomino, 2024) | `RF07` | Administrador | Must | Sprint 3 | *En planificación de cierre* |
| **HU-17** | Exportación real de reportes (Inventario, Alertas, Kardex, Rotación ABC) en CSV/Excel y PDF | `RF07`, `RF03` | Todos según rol | Must | Sprint 3 | *En planificación de cierre* |
| **HU-18** | Modo escáner de código de barras e impresión de etiquetas Code 128 en lote (Part-DB, s. f.) | `RF02`, `RF03`, `RF04` | Ventas / Almacén | Should | Sprint 3 | *En planificación de cierre* |
| **HU-19** | Directorio referencial de proveedores y atajo contextual hacia Comunicación Interna | `RF04`, Incremento | Almacén / Ventas / Admin | Should | Sprint 3 | *En planificación de cierre* |

### 1.2 Especificación Detallada y Criterios de Aceptación (Sprints 1–2 Completados)

- **HU-01 (Autenticación y RBAC):** *Como* usuario del sistema (Administrador, Almacén o Ventas), *quiero* iniciar sesión con correo y contraseña, *para* acceder únicamente a los módulos autorizados para mi rol.
  - **Criterios de aceptación:** `POST /api/auth/login` emite un Bearer Token vía Laravel Sanctum (`Bcrypt` costo 10) y retorna perfil y sucursal; credenciales inválidas devuelven `401`, cuentas inactivas devuelven `403`, las peticiones sin token retornan `401` JSON y las rutas restringidas redirigen en la SPA a `/sin-acceso`.
- **HU-02 (Usuarios y Auditoría):** *Como* Administrador, *quiero* crear, editar y activar/desactivar cuentas de usuario asignándoles rol y sucursal, así como revisar los logs de auditoría, *para* mantener el control operativo del personal.
  - **Criterios de aceptación:** Solo el rol `admin` accede a `/api/users` y `/api/audit-logs`; toda creación o actualización genera registro en `logs_auditoria`; el sistema impide que el administrador activo se desactive o retire su propio rol.
- **HU-03 (Sucursales y Ubicaciones):** *Como* Administrador o personal de Almacén, *quiero* registrar sucursales y ubicaciones físicas (estante, nivel, casillero), *para* organizar el almacenamiento exacto de los componentes.
  - **Criterios de aceptación:** El CRUD de sucursales es exclusivo de `admin`; Almacén y Administrador gestionan ubicaciones mediante selector de sucursal; el backend bloquea con `409 Conflict` la eliminación de sedes o ubicaciones con existencias asociadas.
- **HU-04 (Catálogo Técnico):** *Como* personal de Almacén o Administrador, *quiero* registrar y actualizar componentes electrónicos con código SKU, código de barras, categoría, marca, costos decimales, stock mínimo y especificaciones JSON (`voltage`, `package_type`, `tolerance`), *para* evitar confusiones en el despacho.
  - **Criterios de aceptación:** Carga paginada completa del catálogo (43 componentes sembrados), validación numérica decimal (`step="0.01"`), selector real de categorías y rechazo `403` ante intentos de escritura del rol `ventas`.
- **HU-05 (Entradas de Inventario):** *Como* personal de Almacén, *quiero* registrar ingresos de mercancía indicando proveedor, sucursal, ubicación física, cantidad y costo unitario opcional, *para* incrementar el stock disponible en tiempo real.
  - **Criterios de aceptación:** `POST /api/movements/entry` incrementa `stocks.cantidad` y registra el movimiento en `movimientos_kardex` con usuario, fecha y hora dentro de una transacción ACID; rechaza ubicaciones pertenecientes a otra sucursal o líneas duplicadas.
- **HU-06 (Salidas y Bajas de Inventario):** *Como* personal de Almacén, *quiero* registrar salidas por venta, deterioro o uso interno validando las existencias disponibles, *para* impedir saldos negativos ante operaciones simultáneas.
  - **Criterios de aceptación:** `POST /api/movements/exit` aplica bloqueo pesimista `SELECT ... FOR UPDATE` (`lockForUpdate()`); ante stock insuficiente o conflicto concurrente devuelve `409 Conflict` y ejecuta *rollback* completo.
- **HU-07 (Transferencias Inmediatas entre Sucursales):** *Como* personal de Almacén, *quiero* trasladar componentes desde una sucursal y ubicación de origen hacia una sucursal y ubicación de destino de manera directa, *para* regularizar movimientos internos inmediatos sin pérdidas de consistencia.
  - **Criterios de aceptación:** `POST /api/movements/transfer` descuenta en origen e incrementa en destino dentro de una única transacción ACID, generando asientos de `Traslado Saliente` y `Traslado Entrante` en el Kardex.
- **HU-08 (Historial de Movimientos):** *Como* personal de Almacén o Administrador, *quiero* consultar el historial paginado de movimientos filtrando por tipo, sucursal y rango de fechas, *para* auditar cada operación y ver su detalle completo.
  - **Criterios de aceptación:** `GET /api/movements` y `GET /api/movements/{id}` retornan producto, sucursal, ubicación, variación, saldo anterior/resultante y responsable; `HistorialView.vue` soporta filtros, paginación y modal de detalle.
- **HU-09 (Consultas de Stock Multi-sucursal):** *Como* personal de Ventas o Almacén, *quiero* buscar componentes por SKU, código de barras, nombre, encapsulado, voltaje, categoría o disponibilidad, y consultar la matriz por sede, *para* confirmar pedidos en mostrador en menos de 2.0 segundos.
  - **Criterios de aceptación:** `GET /api/stock/search`, `GET /api/stock/availability/{product}` y `GET /api/stock/by-branch/{branch}` responden en JSON validando término mínimo de 2 caracteres, filtro `only_available=true` sin falsos positivos entre sucursales y semáforo (`ok`, `low_stock`, `out_of_stock`).
- **HU-10 (Alertas de Stock Mínimo):** *Como* Administrador, personal de Almacén o Ventas, *quiero* visualizar los productos cuyo inventario iguala o cae por debajo de su `stock_minimo`, *para* priorizar su reposición.
  - **Criterios de aceptación:** `GET /api/alerts/low-stock` excluye sucursales inactivas, calcula el déficit exacto y ordena alertas críticas (`stock = 0`) antes que las advertencias.
- **HU-11 (Reportes Estratégicos y Kardex):** *Como* Administrador (y Almacén en Kardex), *quiero* consultar KPIs gerenciales, clasificación de rotación ABC y el Kardex cronológico por producto, *para* tomar decisiones de compra basadas en datos reales.
  - **Criterios de aceptación:** `GET /api/reports/dashboard-summary` calcula la valorización del inventario en sucursales activas; `GET /api/reports/rotation` evita duplicar traslados en el consolidado global; `GET /api/reports/kardex/{product}` incluye movimientos del día final `date_to` completo.
- **HU-12 (Despliegue y Documentación):** *Como* equipo de desarrollo, *quiero* contar con un entorno Docker + Nginx reproducible y documentación trazable, *para* validar y sustentar el producto funcional.
  - **Criterios de aceptación:** `compose.prod.yaml` compila la SPA Vue (`frontend/dist`) y ejecuta Laravel con `APP_ENV=production` y `APP_DEBUG=false` detrás de Nginx; los flujos `Backend CI`, `Frontend CI` e `Infra CI` permanecen en verde.
- **HU-13 (Transferencias por Flujo de Estados `H8`):** *Como* Administrador o personal de Almacén, *quiero* registrar solicitudes de traslado (`Pendiente`), descontar origen al despachar (`En tránsito`), confirmar recepción total o parcial (`Recibida Completa` / `Recibida Parcial`) y cancelar solicitudes pendientes, *para* mantener el control físico real de mercadería en tránsito entre sedes.
  - **Criterios de aceptación:** Endpoints `/api/transfers` y `/dispatch`, `/receive`, `/cancel` con `lockForUpdate()`, cálculo automático de `cantidad_diferencia` y vista dedicada `/almacen/transferencias-estado` accesible únicamente para `admin` y `almacen`.
- **HU-14 (Comunicación Interna entre Roles):** *Como* integrante del equipo (Ventas, Almacén o Administrador), *quiero* enviar solicitudes y mensajes internos asociados opcionalmente a un producto y sucursal con prioridad, respuestas en hilo y cambio de estado (`abierto`, `en_proceso`, `resuelto`), *para* evitar descoordinaciones de mostrador o almacén.
  - **Criterios de aceptación:** Endpoints `/api/communications*` con visibilidad filtrada por rol en `mensajes_internos`, respuestas `403` ante accesos de roles no destinatarios, vista `/comunicaciones` y badge en vivo de hilos pendientes en `AppSidebar.vue`.
- **HU-15 (Etiquetado con Código de Barras Code 128 `H10`):** *Como* operador de almacén o ventas, *quiero* generar e imprimir etiquetas Code 128 desde el catálogo técnico con SKU y especificaciones eléctricas clave, *para* identificar gavetas y empaques en estantería.
  - **Criterios de aceptación:** Generador ISO/IEC 15417 (`src/utils/code128.js`) con 107 patrones y dígito verificador módulo 103, modal `EtiquetaProductoModal.vue` con botón por fila en `/catalogo` e impresión directa sin errores de compilación SFC.

> **Alcance excluido y limitación documentada:** El producto excluye tienda virtual (e-commerce), pasarelas de pago, facturación electrónica SUNAT, módulos contables/planillas, aplicaciones móviles nativas, ciclo formal de órdenes de compra a proveedores y reservas bloqueantes de inventario previas al pago. Asimismo, aunque existen las tablas `ajustes_inventario` y `detalles_ajuste` en el esquema de **31 tablas** en MySQL 8.4, las bajas operativas por deterioro o uso interno se canalizan mediante `POST /api/movements/exit` (`reason: 'damaged'` / `'internal_use'`), generando `Ajuste Negativo` en el Kardex.

---

## 2. Matriz de Trazabilidad Consolidada (Cierre Sprint 2)

Correspondencia exigida por el Capítulo IV del Informe Técnico Final:  
**Objetivo Específico → Requisito → Historia de Usuario → Sprint → Funcionalidad → Prueba → Resultado**

| Objetivo Específico | Requisito | HU | Sprint | Funcionalidad / Módulo Implementado | Prueba(s) Asociada(s) | Resultado |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| **OE1.** Levantar y especificar necesidades operativas mediante HU y modelado de requisitos. | `RF01`–`RF08`, `RNF01`–`RNF05` | `HU-01`–`HU-15` | Sprint 1–2 | Especificación de requisitos, Product Backlog consolidado, casos de uso y reglas de negocio. | Revisión cruzada de trazabilidad + `P01`–`P15` | **Cumplido** |
| **OE2.** Formular arquitectura web (API REST) y modelo relacional modular y escalable. | `RNF05`, `RNF02`, `RF06` | `HU-03`, `HU-12` | Sprint 1–2 | Arquitectura desacoplada Laravel 13 API REST + Vue 3.5 SPA + Docker/Nginx y modelo relacional de **31 tablas** en MySQL 8.4 InnoDB (`DER v2` + `mensajes_internos`). | `P03`, `P11`, `P12` | **Cumplido** |
| **OE3.** Codificar e integrar catálogo técnico, registro transaccional de stock y consultas en tiempo real. | `RF01`, `RF08` | `HU-01`, `HU-02` | Sprint 1–2 | Autenticación Sanctum, RBAC (`admin`, `almacen`, `ventas`), CRUD usuarios y bitácora `logs_auditoria`. | `P01`, `P02` | **Cumplido** |
| **OE3.** *(cont.)* | `RF02`, `RF06` | `HU-03`, `HU-04`, `HU-15` | Sprint 1–2 | Catálogo técnico con especificaciones JSON, costos decimales, sucursales, ubicaciones físicas y etiquetas Code 128 (`EtiquetaProductoModal`). | `P03`, `P04`, `P15` | **Cumplido** |
| **OE3.** *(cont.)* | `RF04`, `RF05`, Incremento | `HU-05`–`HU-08`, `HU-13`, `HU-14` | Sprint 2 | Entradas, salidas, traslados atómicos, transferencias por estados (`H8`), Kardex, historial y Comunicación Interna entre roles. | `P05`, `P06`, `P10`, `P13`, `P14` | **Cumplido** |
| **OE3.** *(cont.)* | `RF03`, `RF07` | `HU-09`, `HU-10`, `HU-11` | Sprint 2 | Buscador técnico multi-sucursal, matriz de disponibilidad, alertas por déficit, Dashboard gerencial y rotación ABC base. | `P08`, `P09`, `P10` | **Cumplido** |
| **OE4.** Ejecutar pruebas técnicas (endpoints y concurrencia) con casos reales para garantizar calidad. | `RNF01`–`RNF04` | `HU-01`–`HU-15` | Sprint 2 | Suite PHPUnit 12 (**44 pruebas, 1 336 aserciones**), Laravel Pint (**161 archivos**), Postman/Newman, Oxlint/ESLint/Vite build (**118 módulos**), concurrencia `FOR UPDATE` y despliegue Nginx. | `P01`, `P07`, `P08`, `P11`–`P15` | **Cumplido** |

### 2.1 Resumen de Cumplimiento al Cierre del Sprint 2

| Categoría | Base Sprint 1–2 | Completados Sprint 2 | Pendientes / Sprint 3 | Cobertura Base Sprint 1–2 |
| :--- | :---: | :---: | :---: | :---: |
| **Requisitos Funcionales (`RF01`–`RF08`)** | 8 | 8 | Refinamiento por entrevistas en Sprint 3 | **100 %** |
| **Requisitos No Funcionales (`RNF01`–`RNF05`)** | 5 | 5 | Validación de aceptación en Sprint 3 | **100 %** |
| **Historias de Usuario (`HU-01`–`HU-15` Sprint 1–2)** | 15 | 15 | `HU-16`–`HU-19` (derivadas de campo/antecedentes) | **100 % (15/15)** |

---

## 3. Tabla de Pruebas Finales del Software (`P01` – `P15`)

Evidencia consolidada para las Secciones **3.3 (Sprint 2)** y **4.2 Pruebas finales del software** del Informe Técnico Final, respaldada por ejecuciones automatizadas en **PHPUnit 12.5** sobre **MySQL 8.4**, análisis estático (**Laravel Pint**, **Oxlint**, **ESLint**) y despliegue en **Docker Compose + Nginx**.

| ID | Requisito / Funcionalidad | Prueba Realizada | Resultado Esperado | Resultado Obtenido | Estado |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **P01** | `RF01`, `RNF02` · Autenticación Sanctum y RBAC | `AuthFeatureTest` (5 casos: login válido, `401` credenciales erróneas, `403` usuario inactivo, `/me` + `/logout`, bloqueo por rol) y petición sin token. | Emisión de token Sanctum en login, revocación en logout y rechazo HTTP `401` JSON sin token. | 5/5 pruebas PHPUnit aprobadas; rutas sin token devuelven `401` JSON y accesos no autorizados redirigen a `/sin-acceso`. | **Cumple** |
| **P02** | `RF08`, `RNF02` · Usuarios, roles y auditoría | `UserAuditFeatureTest` (listado/filtros admin, creación/edición con log en `logs_auditoria`, bloqueo a roles no-admin, protección contra auto-desactivación). | Solo `admin` administra usuarios y consulta auditoría; imposibilidad de auto-desactivación del administrador activo. | Pruebas PHPUnit aprobadas; auditoría registra actor, acción y fecha/hora en cada cambio. | **Cumple** |
| **P03** | `RF06` · Sucursales y ubicaciones físicas | `BranchLocationFeatureTest` (3 casos: filtros por sede/estado, CRUD sucursales exclusivo `admin` con bloqueo `409` si existe stock, CRUD ubicaciones). | Integridad referencial preservada; prohibición de eliminar sedes o ubicaciones con inventario activo. | 3/3 pruebas PHPUnit aprobadas; tablas y selectores en SPA muestran nombres de sucursal y coordenadas físicas. | **Cumple** |
| **P04** | `RF02` · Catálogo técnico de componentes | `CatalogFeatureTest` (búsqueda de categorías, CRUD categorías con `409` si tiene productos, CRUD productos sincronizando `stock_minimos`, bloqueo a rol `ventas`). | Registro completo de SKU, precios decimales y especificaciones JSON; acceso solo lectura para `ventas`. | Pruebas PHPUnit aprobadas; catálogo paginado carga los 43 componentes sembrados sin truncar. | **Cumple** |
| **P05** | `RF04`, `RNF03` · Entradas y salidas transaccionales | `MovementTransactionFeatureTest` (entradas por compra, rechazo de ubicación cruzada/líneas duplicadas, salidas y bloqueo de sobregiro). | Actualización atómica de `stocks`, inserción en `movimientos_kardex` y rechazo `409 Conflict` ante stock insuficiente. | Pruebas aprobadas; el sobregiro devuelve `409 Conflict` sin alterar existencias previas. | **Cumple** |
| **P06** | `RF05`, `RNF03` · Traslados atómicos inmediatos | `MovementTransactionFeatureTest::test_traslado_entre_sucursales_es_atomico_y_consulta_kardex`. | Descuento en sede origen e incremento en sede destino dentro de una única transacción ACID con doble registro Kardex. | Prueba aprobada; saldos en ambas sucursales y trazabilidad en Kardex consistentes. | **Cumple** |
| **P07** | `RNF03` · Control de concurrencia (`FOR UPDATE`) | `StockConcurrencyFeatureTest` (dos procesos PHP paralelos solicitando 6 uds. cada uno sobre stock inicial 10 en MySQL 8.4). | Una transacción procesa (saldo final 4) y la segunda es rechazada con `409 Conflict`, impidiendo stock negativo. | Prueba aprobada; el bloqueo pesimista `lockForUpdate()` serializa la fila y evita inconsistencias ACID. | **Cumple** |
| **P08** | `RF03`, `RNF01` · Consultas multicriterio y disponibilidad | `ReportsFeatureTest` (búsqueda `/api/stock/search` con `only_available=true` y `branch_id`, mínimo 2 caracteres, `/api/stock/availability/{product}`, `/api/stock/by-branch/{branch}`). | Respuesta JSON menor a 2.0 s sin falsos positivos al combinar sede y disponibilidad. | Pruebas aprobadas; las 3 rutas de consulta responden conforme al contrato oficial. | **Cumple** |
| **P09** | `RF07` · Dashboard gerencial y alertas de bajo stock | `ReportsFeatureTest` (alertas filtradas por sucursal/severidad, déficit, exclusión de sucursales inactivas y `dashboard-summary`). | Valorización positiva calculada solo sobre sedes activas y alertas ordenadas por criticidad y déficit. | Pruebas aprobadas; el panel calcula valorización consolidada y ordena críticas (`stock = 0`) primero. | **Cumple** |
| **P10** | `RF04`, `RF07` · Kardex cronológico y rotación ABC | `ReportsFeatureTest` (filtros parciales `date_from`/`date_to` inclusivos del día final y consolidado global de rotación sin duplicar traslados). | Kardex incluye movimientos hasta las 23:59:59 de `date_to` y rotación contabiliza cada traslado una sola vez en modo global. | Pruebas aprobadas; filtros parciales y agregación de traslados verificados sin errores `422`. | **Cumple** |
| **P11** | `RNF04`, `RNF05` · Calidad y compilación SPA Vue 3.5 | Ejecución de `Oxlint`, `ESLint` y `Vite build` en `Frontend CI` (`run 49066768886`) tras `PR #23`. | Cero errores/advertencias de lint y empaquetado de producción `dist/` exitoso. | `Frontend CI` aprobado en 23 s (`Oxlint` 0 errores/advertencias, `ESLint` 0 errores, `vite build` 118 módulos). | **Cumple** |
| **P12** | `RNF01`, `RNF02`, `RNF05` · Despliegue web de pruebas (`infra#2`) | Levantamiento de `compose.prod.yaml` (`APP_ENV=production`, `APP_DEBUG=false`, Nginx sirviendo `frontend/dist` + FastCGI `/api` y `/up`) y `Infra CI` (`run 47712724216`). | `GET /` y `/up` HTTP `200`, cabeceras `X-Frame-Options: DENY` / `X-Content-Type-Options: nosniff`, `X-Powered-By` oculto. | Verificado en vivo y en `Infra CI` aprobado en `main`. | **Cumple** |
| **P13** | `RF05`, `RNF03` · Flujo de estados en transferencias (`H8`) | `TransferWorkflowFeatureTest` (3 casos: ciclo `Pendiente → En tránsito → Recibida`, recepción parcial con `cantidad_diferencia`, cancelación y bloqueo `403` a `ventas`). | Stock descontado únicamente al despachar, acreditado al confirmar recepción y bloqueado ante accesos no autorizados. | 3/3 pruebas PHPUnit aprobadas; verificación HTTP `GET /api/transfers` (`200 OK`) y vista `/almacen/transferencias-estado` operativa. | **Cumple** |
| **P14** | Incremento · Comunicación Interna entre roles | `CommunicationFeatureTest` (3 casos: creación por `ventas` + respuesta y cierre por `almacen`, bloqueo `403` entre roles no destinatarios, validación `422` en español). | Visibilidad estricta en `mensajes_internos`, respuestas cronológicas y actualización de estados (`abierto`, `en_proceso`, `resuelto`). | 3/3 pruebas PHPUnit aprobadas; endpoint `/api/communications/summary` verificado en vivo (`open=1, in_process=1, resolved=1, pending=2`). | **Cumple** |
| **P15** | `RF02` · Etiquetado con código de barras Code 128 (`H10`) | Verificación algorítmica de `src/utils/code128.js` (107 patrones ISO/IEC 15417, dígito verificador módulo 103 y ancho múltiplo exacto) + compilación de `EtiquetaProductoModal.vue`. | Generación SVG determinística, válida según estándar Code 128B e imprimible desde `/catalogo`. | Verificado sin discrepancias algorítmicas y compilado limpio en `vite build` (`Frontend CI`). | **Cumple** |

---

## 4. Evidencias de Integración Continua (CI/CD — Cierre Sprint 2)

| Repositorio | Workflow | Run Verificado (`main`) | Resultado y Métricas Observadas |
| :--- | :--- | :---: | :--- |
| `inventario-electronico-backend` | **Backend CI** | [`49066763016`](https://github.com/wdominic6/inventario-electronico-backend/actions/runs/49066763016) | **PASS** — PHP 8.4 + MySQL 8.4: **44 passed (1 336 assertions)** + `Laravel Pint` **PASS (161 files)** (`PR #43`). |
| `inventario-electronico-frontend` | **Frontend CI** | [`49066768886`](https://github.com/wdominic6/inventario-electronico-frontend/actions/runs/49066768886) | **PASS** — Node 24: `Oxlint` + `ESLint` + `Vite build` (**118 módulos**) en **23 s** (`PR #23`). |
| `inventario-electronico-infra` | **Infra CI** | [`47712724216`](https://github.com/wdominic6/inventario-electronico-infra/actions/runs/47712724216) | **PASS** — Validación de `compose.yaml`, `compose.prod.yaml`, `nginx/default.conf` y `nginx/prod.conf` con `nginx -t` (`PR #7`). |

*(Nota operativa para ejecución local de pruebas en `backend`: las pruebas PHPUnit utilizan la base `proyecto_db_testing` definida para `APP_ENV=testing`; para refrescar datos previos de pruebas debe usarse únicamente `docker exec app_backend php artisan migrate:fresh --seed --env=testing` sin afectar la base principal `proyecto_db`).*
