# Sprint Backlog Unificado (Sprints 2, 3 y 4) – Cierre de Proyecto y Exposición

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  
**Institución:** Universidad Nacional del Altiplano (UNA Puno) – Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software – Semestre 2026-II – Grupo 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  

---

## 1. Ficha de Control del Sprint Unificado

| Campo | Detalle |
| :--- | :--- |
| **Identificador** | Sprint Unificado (consolidación de Sprints 2, 3 y 4 del Plan Corregido) |
| **Periodo de ejecución** | Sábado 05/12/2026 (noche) al Martes 08/12/2026 (exposición) |
| **Fecha de exposición / Demo** | Martes 08 de diciembre de 2026 |
| **Meta del Sprint (*Sprint Goal*)** | Estabilizar completamente la interfaz SPA del módulo de almacén, validar el sistema integrado extremo a extremo en Docker/Nginx y consolidar el paquete documental exigido por la estructura del Informe Técnico Final (Capítulos I–IV, DER v2, UML, prototipos, trazabilidad, manual de usuario y presentación). |
| **Integrantes activos (3)** | Tito Monteagudo William Dominic · Quispe Cruz Anthony Junior · Vilca Carpio Carlos Daniel |
| **Tablero** | Issues de GitHub enlazados en la sección 10 |

### Justificación Formal de la Reorganización (para Capítulo III del Informe Técnico Final)

Debido a la proximidad de la sustentación final programada para el 8 de diciembre de 2026 y a la reestructuración interna del equipo tras la salida de **Quispe Huaman Franklin Victor** (noviembre de 2026), el Grupo 6 consolidó las actividades pendientes de los Sprints 2 (diseño arquitectónico, DER, UML y prototipos), 3 (construcción e integración completa) y 4 (verificación, corrección de defectos y preparación de entrega) en un único Sprint de cierre intensivo.

Las responsabilidades originalmente asignadas a Quispe Huaman Franklin Victor (especificación de requisitos, módulo de ventas/consultas y módulo de reportes/alertas) fueron asumidas íntegramente por **Tito Monteagudo William Dominic**, quien además asumió la corrección directa de los defectos pendientes del módulo frontend de almacén y catálogo para garantizar la estabilidad integral de la demostración en vivo.

---

## 2. Estado Real Verificado al 05/12/2026 (Antecedente – Sprint 1 y Avance Previo)

### 2.1 Stack Tecnológico Oficial Implementado

En estricta coherencia con el código fuente desplegado en los repositorios del proyecto:

- **Backend:** Laravel 13 (`laravel/framework ^13.17`, PHP 8.4) con autenticación basada en tokens mediante **Laravel Sanctum 4.0** (`Bearer Token`, middleware `auth:sanctum`).
- **Base de Datos:** **MySQL 8.4 LTS** con motor **InnoDB**, garantizando transacciones ACID y control de concurrencia mediante bloqueo pesimista a nivel de fila (`SELECT ... FOR UPDATE` vía `lockForUpdate()`). *(Nota de evolución técnica: en el Plan preliminar de Semana 3 se contempló PostgreSQL inicialmente; durante la fase de construcción se adoptó MySQL 8.4 LTS por su integración nativa en el entorno multicontenedor y soporte InnoDB transaccional).*
- **Frontend:** SPA en **Vue.js 3.5** (`vue ^3.5.42`), gestión de estado con **Pinia 4.0** (`pinia ^4.0.3`), enrutamiento con **Vue Router 5.3** (`vue-router ^5.3.1`) y empaquetado con **Vite 8.2** (`vite ^8.2.2`).
- **Infraestructura:** Entorno multicontenedor **Docker Compose + Nginx** (proxy inverso hacia PHP-FPM y servicio de archivos estáticos).
- **Herramientas de Verificación y Calidad:** **PHPUnit 12.5** (`phpunit/phpunit ^12.5.12`), **Laravel Pint 1.27**, **Postman** (colección de pruebas API) y **Oxlint / ESLint** en frontend.

### 2.2 Diagnóstico Real por Repositorio

| Repositorio | Último Commit Auditado | Avance Estimado | Situación Actual Verificada |
| :--- | :--- | :---: | :--- |
| `inventario-electronico-backend` | `dc6481b` (04/12/2026) | **~95 %** | Motor transaccional ACID, RBAC, auditoría, catálogo, endpoints de consultas/reportes y correcciones `A1`–`A9` integradas por Anthony el 28/11 (`a21f1b4`), cálculo de déficit y priorización en alertas (`2cd530d`, 03/12) y protección contra auto-desactivación del administrador activo (`dc6481b`, 04/12 por William). **Limitación documentada:** las tablas `ajustes_inventario` y `detalles_ajuste` existen en migraciones sin endpoint propio; las bajas operativas se registran vía `POST /api/movements/exit` con `reason: 'damaged'` o `'internal_use'`, generando `Ajuste Negativo` en el Kardex. |
| `inventario-electronico-frontend` | `88888a7` (22/11/2026) | **~70 %** | Módulos de Ventas/Consultas, Reportes/Alertas/Kardex/Rotación y Usuarios/Auditoría integrados y cerrados (`frontend#5`, `#6`, `#7`). Sin embargo, el módulo de Almacén/Catálogo/Auth no registra commits desde el 22/11 y mantiene abiertos los defectos `C1`–`C12` e issues `frontend#1`–`#4`. |
| `inventario-electronico-infra` | `42d433e` (22/11/2026) | **~85 %** | Entorno Docker Compose de desarrollo endurecido (Nginx sin `X-Powered-By`, MySQL en `127.0.0.1:3307`, inicialización automática de BD de pruebas). **Pendiente:** `infra#2` (configuración y guía reproducible para despliegue web de pruebas sirviendo `frontend/dist` con `APP_ENV=production` y `APP_DEBUG=false`). |
| `inventario-electronico-docs` | `5bb378c` (17/11/2026) | **~25 %** | Directorios `informes/`, `uml/` y `prototipos/` vacíos (solo `.gitkeep`). Existen 7 issues abiertos (`docs#1`–`#7`) y el `PR #9` (DER v1) desactualizado respecto a las 30 tablas reales en MySQL 8.4. |

---

## 3. Organización del Equipo Activo y Capacidad (05/12 – 08/12)

| Integrante | Rol Oficial y Foco en Sprint Unificado | Capacidad Estimada | Entregables Clave |
| :--- | :--- | :---: | :--- |
| **Tito Monteagudo William Dominic** | Líder Técnico · Backend Transaccional · Corrección integral Frontend (`C1`–`C12`) · Infraestructura (`infra#2`) · Cap. III | **~24 h** | Frontend 100 % funcional (`frontend#1`–`#4` cerrados), perfil de despliegue `infra#2`, integración final, Cap. III del Informe y demo en vivo. |
| **Quispe Cruz Anthony Junior** | Backend BD/Consultas · QA (PHPUnit, Pint, Postman, Concurrencia) · DER v2 · Diagramas UML · Trazabilidad | **~20 h** | Evidencias PHPUnit/Postman/concurrencia, DER v2 (`PR #9`), 4 diagramas UML, Product Backlog, matriz de trazabilidad, Cap. II y Cap. IV. |
| **Vilca Carpio Carlos Daniel** | Documentación UI/Prototipos · Manual de Usuario · Cap. I · Diapositivas y guion de exposición | **~16 h** | Capturas de prototipos (`docs/prototipos/`), Manual de Usuario por rol, Cap. I corregido y diapositivas finales (10–12 láminas). |

> **Capacidad total del equipo:** ~60 horas efectivas distribuidas en 3 días intensivos previos a la sustentación del martes 08/12/2026.

---

## 4. Product Backlog Consolidado (Historias de Usuario `HU-01` a `HU-12`)

| ID | Historia de Usuario (resumida) | Req. Asociado | Actor | Prioridad | Estado al 05/12 | Tareas de Cierre |
| :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| **HU-01** | Iniciar sesión con credenciales seguras y mantener sesión por token Sanctum. | `RF01`, `RNF02` | Todos | Must | Parcial (falla pantalla `/sin-acceso` y manejo `401`) | `T-FE-01`, `T-FE-07` |
| **HU-02** | Administrar usuarios, roles (`admin`, `almacen`, `ventas`), sucursal asignada y logs de auditoría. | `RF08`, `RNF02` | Administrador | Must | Completo en backend y frontend | `T-BE-01` (evidencia) |
| **HU-03** | Gestionar sucursales/almacenes y ubicaciones físicas (estante, nivel, casillero). | `RF06` | Administrador / Almacén | Should | Parcial (pide `branch_id` manual y muestra ID en tabla) | `T-FE-04` |
| **HU-04** | Registrar y editar componentes electrónicos con especificaciones técnicas, precios decimales y categoría. | `RF02` | Administrador / Almacén | Must | Parcial (bloquea decimales, pide `category_id` manual, solo carga 15/43) | `T-FE-03`, `T-FE-04` |
| **HU-05** | Registrar entradas de inventario desde proveedores actualizando stock y costo. | `RF04`, `RNF03` | Almacén / Admin | Must | Parcial (catálogo limitado a 15 ítems y estado residual entre formularios) | `T-FE-03`, `T-FE-06` |
| **HU-06** | Registrar salidas de inventario (venta, dañado o uso interno) validando stock con bloqueo `FOR UPDATE`. | `RF04`, `RNF03` | Almacén / Admin | Must | Parcial (mismo formulario afectado por `C3`/`C5`) | `T-FE-03`, `T-FE-06`, `T-BE-02` |
| **HU-07** | Registrar traslados entre sucursales de forma atómica descontando origen e incrementando destino. | `RF05`, `RNF03` | Almacén / Admin | Must | Bloqueado en UI (selects de ubicación con `{{l.code}}` y estado residual) | `T-FE-02`, `T-FE-06`, `T-BE-02` |
| **HU-08** | Consultar historial de movimientos registrados con filtros y detalle. | `RF04`, `RF05` | Almacén / Admin | Should | Parcial (solo 15 filas sin filtros ni nombres legibles) | `T-FE-08` |
| **HU-09** | Buscar disponibilidad de componentes en tiempo real por filtros técnicos y matriz multi-sucursal. | `RF03`, `RNF01` | Ventas / Almacén / Admin | Must | Completo en backend y frontend | `T-BE-01`, `T-DOC-03` |
| **HU-10** | Visualizar alertas de stock mínimo (`min_stock`) con nivel de criticidad y déficit. | `RF07` | Admin / Almacén / Ventas | Should | Completo en backend y frontend | `T-BE-01`, `T-DOC-03` |
| **HU-11** | Consultar Dashboard gerencial, Kardex cronológico por producto y rotación ABC. | `RF04`, `RF07` | Administrador / Almacén | Should | Completo en backend y frontend | `T-BE-01`, `T-DOC-03` |
| **HU-12** | Desplegar el sistema integrado en entorno web de pruebas con documentación técnica y manual de uso. | `RNF04`, `RNF05` | Todos | Must | Pendiente (`infra#2` y `docs#1`–`#7`) | `T-INF-01`, `T-DOC-01`–`07` |

> **Exclusiones del alcance (confirmadas en Plan Corregido):** El sistema no incluye tienda virtual / comercio electrónico para clientes finales, facturación electrónica SUNAT, módulos de contabilidad o planillas, aplicaciones móviles nativas, órdenes de compra a proveedores ni reservas previas de mercadería.

---

## 5. Sprint Backlog Detallado (Tareas Priorizadas `P0`, `P1`, `P2`)

### Bloque A — Estabilización del Frontend (`inventario-electronico-frontend`, `frontend#1`–`#4`)
**Responsable único de implementación:** Tito Monteagudo William Dominic

| ID | Pri. | Est. | Defecto / Issue | Descripción Técnica y Archivos Afectados | Criterio de Terminado (*Done*) |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **T-FE-01** | `P0` | 1.0 h | `C1` | Reemplazar `component: { template: ... }` en `frontend/src/router/almacen.routes.js` por un SFC real `frontend/src/views/auth/SinAccesoView.vue` con enlace de retorno a `/` y cierre de sesión. | Un usuario `ventas` o `almacen` que accede a ruta restringida ve la vista de acceso denegado (nunca pantalla blanca). |
| **T-FE-02** | `P0` | 1.0 h | `C2` | En `frontend/src/views/movimientos/MovimientoFormView.vue`, aplicar fallback legible en `<select>` de ubicación origen y destino: mostrar `l.code` junto con `shelf`/`level`/`bin`. | Los selects de Traslados muestran código y ubicación física en estantería sin opciones en blanco. |
| **T-FE-03** | `P0` | 2.0 h | `C3` | Gestionar paginación del servidor (`page`, `per_page`, `meta`) en `catalogo.service.js`, `EntityManager.vue` y `MovimientoFormView.vue`; filtrar `is_active=1` al poblar selectores de movimientos. | El catálogo permite ver/navegar los 43 productos y los formularios de movimiento cargan todos los productos y sucursales activas. |
| **T-FE-04** | `P0` | 2.5 h | `C4`, `C9` | En `EntityManager.vue` y `frontend/src/components/catalogo/config.js`: agregar `step="0.01"` para `unit_cost` y `unit_price`, usar `<select>` reales de `/categories` y `/branches` para `category_id` y `branch_id`, mostrar `row.branch?.name` en tabla `/ubicaciones` y capturar errores de `JSON.parse` con mensaje claro en español. | Es posible crear/editar productos con precios decimales (`0.50`, `12.90`) eligiendo categoría/sucursal por nombre y validando `specs` sin errores crudos. |
| **T-FE-05** | `P0` | 1.0 h | `C10` | En `frontend/index.html`, establecer `lang="es"` y título oficial del sistema; en `InicioView.vue`, eliminar la nota interna (*"módulo de William"*); agregar reset global (`box-sizing: border-box`, `body { margin: 0 }`) para evitar scroll en `/login`. | Sin textos internos visibles al usuario final, pestaña en español y `/login` sin scroll innecesario en `1280x800`. |
| **T-FE-06** | `P1` | 1.5 h | `C5`, `C6` | Añadir `watch` (y/o `:key="route.fullPath"` en `MainLayout.vue`) en `MovimientoFormView.vue` para limpiar estado y ubicaciones al cambiar entre Entrada/Salida/Traslado o cambiar de sucursal; corregir `active-class` en `AppSidebar.vue` para rutas padre (`/`, `/almacen`, `/usuarios`). | Cambiar entre formularios de movimiento reinicia datos/alertas y el menú lateral resalta únicamente la ruta activa. |
| **T-FE-07** | `P1` | 1.5 h | `C7` | En `almacen.routes.js`, evitar llamadas repetidas a `GET /api/auth/me` cuando `auth.authenticated` ya es `true`; agregar interceptor global `401` en `frontend/src/services/api.js`, ruta fallback `404` y redirección si el usuario autenticado entra a `/login`. | Navegación fluida sin pantalla blanca prolongada, expiración/desactivación `401` redirige a `/login` y rutas inexistentes muestran 404. |
| **T-FE-08** | `P2` | 2.0 h | `C8` | Mejorar `frontend/src/views/movimientos/HistorialView.vue` con filtros (`type`, `branch_id`, `date_from`, `date_to`), paginación y visualización de nombre de producto, sucursal y usuario. | El historial muestra información legible por página y filtra movimientos correctamente. |
| **T-FE-09** | `P2` | 0.5 h | `C11`, `C12` | Eliminar archivos sin uso (`CatalogoView.vue`, `stores/counter.js`, `stores/catalogo.store.js`, `stores/movimientos.store.js`, entrada `catalogos.users` en `config.js`); ejecutar `npm run lint` y `npm run build` y fusionar PR cerrando `frontend#1`–`#4`. | CI de frontend en verde, sin código muerto y issues `frontend#1`–`#4` cerrados. |

---

### Bloque B — Verificación Backend, QA e Infraestructura (`backend` + `infra#2`)

| ID | Pri. | Est. | Responsable | Descripción Técnica | Criterio de Terminado (*Done*) |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **T-BE-01** | `P0` | 2.0 h | **Anthony** | Levantar stack en Docker, ejecutar `php artisan migrate:fresh --seed`, correr suite **PHPUnit 12**, verificar estilo con **Laravel Pint** y ejecutar la colección completa de **Postman** guardando capturas y log de resultados para la tabla `P01`–`P12`. | Todos los tests de PHPUnit, Pint y requests Postman en verde con evidencias exportadas. |
| **T-BE-02** | `P1` | 2.0 h | **Anthony** | Ejecutar y documentar una prueba de concurrencia real (dos peticiones simultáneas compitiendo por el mismo stock con `SELECT ... FOR UPDATE`), verificando que una transacción completa y la otra recibe `409 Conflict` manteniendo consistencia ACID (`RNF03`). | Evidencia verificable (script/log y captura) de bloqueo pesimista y rechazo `409` sin stock negativo. |
| **T-INF-01** | `P1` | 2.5 h | **William** | Cerrar `infra#2`: agregar perfil/configuración de despliegue web de pruebas en `infra/` (Nginx sirviendo `frontend/dist` y proxy `/api/*`, `APP_ENV=production`, `APP_DEBUG=false`) y documentar el procedimiento reproducible en `infra/README.md`. | Sistema desplegable con un comando en modo producción/pruebas accesible desde navegador sin errores de CORS ni rutas SPA. |

---

### Bloque C — Diseño, Documentación Académica y Sustentación (`docs#1`–`#7`)

| ID | Pri. | Est. | Responsable | Descripción Técnica | Criterio de Terminado (*Done*) |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **T-DOC-01** | `P0` | 2.5 h | **Anthony** | Actualizar el **DER v2** reflejando las 30 tablas reales en MySQL 8.4 (incluyendo `codigo`, `costo_unitario`, `precio_unitario`, `stock_minimos`, `usuarios.id_sucursal`, `logs_auditoria`) en `docs/uml/` y fusionar/cerrar `PR #9`. | DER v2 exportado (PNG/SVG + fuente) y `PR #9` cerrado en `docs`. |
| **T-DOC-02** | `P0` | 3.5 h | **Anthony** | Elaborar los 4 diagramas UML finales en `docs/uml/` coherentes con el código real: Casos de Uso (`RF01`–`RF08`), Clases (modelos y servicios), Secuencia (Traslado ACID con `lockForUpdate()`) y Componentes (Vue SPA + Nginx + Laravel API + MySQL 8.4). | Los 4 diagramas en `docs/uml/` listos para incrustar en Capítulos I y II (`docs#3`). |
| **T-DOC-03** | `P0` | 2.0 h | **Carlos** | Tomar capturas reales del sistema ya estabilizado (Login, Catálogo, Ubicaciones, Entradas/Salidas/Traslados, Buscador de Stock, Matriz Multi-sucursal, Dashboard, Kardex, Rotación, Alertas, Usuarios/Auditoría y vista móvil responsiva) en `docs/prototipos/`. | Carpeta `docs/prototipos/` poblada y lista para sección 2.7 y anexos (`docs#4`). |
| **T-DOC-04** | `P0` | 2.5 h | **Anthony + William** | Redactar el Product Backlog final (`HU-01`–`HU-12`), la matriz de trazabilidad (`Objetivo -> RF -> Sprint -> Funcionalidad -> Prueba -> Resultado`) y la tabla de pruebas `P01`–`P12` (`docs#2`). | Trazabilidad 100 % consistente con Capítulos I y IV. |
| **T-DOC-05** | `P0` | 6.0 h | **Todos** *(Cap. I: Carlos · Cap. II: Anthony · Cap. III: William · Cap. IV y revisión: Anthony + William)* | Consolidar el **Informe Técnico Final** en `docs/informes/` según `ESTRUCTURADELINFORMETECNICOFINALIS.docx` (voz en 3.ª persona impersonal, MySQL 8.4, Sanctum, 3 integrantes activos, citas y referencias APA 7, sin textos de plantilla). Cierra `docs#1`, `docs#5`, `docs#6`, `docs#7`. | Documento final revisado, coherente con el código y exportado a PDF/DOCX. |
| **T-DOC-06** | `P1` | 2.5 h | **Carlos** | Redactar el **Manual de Usuario** organizado por rol (`Administrador`, `Almacén`, `Ventas`) con pasos claros y capturas para incorporar en Anexos del informe. | Manual de Usuario completo incluido en `docs/informes/` o anexo del Informe Final. |
| **T-DOC-07** | `P0` | 3.0 h | **Carlos + Todos** | Elaborar la presentación de sustentación (10–12 diapositivas limpias) y ejecutar **2 ensayos cronometrados** cubriendo exposición teórica y demostración en vivo. | Diapositivas listas y los 3 integrantes preparados para explicar y defender todo el sistema. |

---

## 6. Cronograma Intensivo Día por Día (05/12 – 08/12)

### Sábado 05 de diciembre (Noche: 18:00 – 23:30) — *Desbloqueo Crítico*
- **William:** Ejecutar `T-FE-01` (`/sin-acceso`), `T-FE-02` (ubicaciones en Traslados), `T-FE-03` (paginación >15 productos), `T-FE-04` (precios decimales + selects de categoría/sucursal) y `T-FE-05` (limpieza de textos/título).
- **Anthony:** Ejecutar `T-BE-01` (levantar Docker, correr PHPUnit/Pint/Postman y guardar evidencias) e iniciar `T-DOC-01` (DER v2).
- **Carlos:** Armar la estructura de las diapositivas (`T-DOC-07`) e iniciar el esqueleto del Manual de Usuario (`T-DOC-06`) y redacción base del Capítulo I (`T-DOC-05`).

### Domingo 06 de diciembre (09:00 – 22:00) — *Code Freeze de Aplicación a las 22:00*
- **William:**
  - *Mañana:* Cerrar `T-FE-06` (reset de formularios y sidebar) y `T-FE-07` (interceptor `401`, ruta `404`, guards).
  - *Tarde:* Implementar `T-INF-01` (despliegue web de pruebas `infra#2`), ejecutar `T-FE-08` (si el tiempo lo permite) y cerrar `T-FE-09` (lint, build y merge a `main` cerrando `frontend#1`–`#4`).
  - *Noche (21:00–22:00):* Congelamiento de código (**Code Freeze**) y verificación de flujo completo con Anthony.
- **Anthony:**
  - *Mañana:* Terminar `T-DOC-01` (DER v2) y ejecutar `T-BE-02` (prueba de concurrencia real `FOR UPDATE`).
  - *Tarde:* Elaborar los 4 diagramas UML (`T-DOC-02`).
  - *Noche:* Completar `T-DOC-04` (Product Backlog, matriz de trazabilidad y tabla `P01`–`P12`).
- **Carlos:**
  - *Mañana:* Avanzar Capítulo I del informe (`T-DOC-05`) y texto del Manual de Usuario (`T-DOC-06`).
  - *Tarde-Noche (tras estabilización de UI):* Capturar todas las pantallas en `docs/prototipos/` (`T-DOC-03`) e insertarlas en el Manual de Usuario y diapositivas.

### Lunes 07 de diciembre (09:00 – 22:00) — *Doc Freeze y Ensayos*
- **09:00 – 16:00 (`T-DOC-05`):** Redacción y ensamblaje final del Informe Técnico Final (Cap. I Carlos, Cap. II Anthony, Cap. III William, Cap. IV Anthony/William). Revisión cruzada contra `docs/.agents/rules/estandares-academicos-y-coherencia.md`.
- **16:00 – 19:00 (`T-DOC-07`):** Cierre de diapositivas con diagramas reales, métricas de pruebas y capturas.
- **19:00 – 22:00 (`T-DOC-07`):** **2 ensayos generales cronometrados** con demo en vivo sobre el entorno Docker congelado, simulando preguntas de la docente sobre arquitectura, concurrencia, salida de integrante y decisiones técnicas.

### Martes 08 de diciembre (Día de la Exposición) — *Checklist 60 min Antes*
1. Verificar contenedores activos en Docker (`mysql`, `backend`, `nginx`/`frontend`).
2. Ejecutar reset limpio con datos de prueba realistas: `php artisan migrate:fresh --seed`.
3. Comprobar acceso de los 3 usuarios de demostración (`admin`, `almacen`, `ventas`).
4. Abrir en pestañas limpias del navegador la aplicación desplegada y la consola DevTools verificando cero errores HTTP/JS.
5. Tener abiertos en respaldo el DER v2, los diagramas UML y la colección Postman.

---

## 7. Guion de Demostración en Vivo (8–10 minutos)

| Paso | Rol en Vivo | Flujo a Demostrar | Qué Valida ante el Jurado / Docente |
| :---: | :--- | :--- | :--- |
| **1** | **Administrador** | Login → Dashboard Gerencial → Gestión de Usuarios y Auditoría | Autenticación Sanctum (`RF01`), KPIs con valorización real (`RF07`), RBAC y registro de auditoría (`RF08`), protección contra auto-desactivación. |
| **2** | **Almacén** | Intentar abrir `/usuarios` (muestra `/sin-acceso`) → Catálogo Técnico (crear/editar producto con precio decimal y `specs`) → Entrada de proveedor | Bloqueo por roles (`RF01`), CRUD técnico completo (`RF02`) y entrada con actualización inmediata de stock (`RF04`). |
| **3** | **Almacén** | Traslado entre sucursales (con códigos de ubicación visibles) → Intentar Salida mayor al stock disponible | Transferencia atómica entre sedes (`RF05`) y control transaccional `FOR UPDATE` devolviendo `409 Conflict` sin corromper existencias (`RNF03`). |
| **4** | **Ventas** | Buscador Técnico (`only_available=true`, filtros por encapsulado/voltaje) → Matriz de Disponibilidad Multi-sucursal | Consulta cruzada en tiempo real entre sucursales y ubicación física en estantería (`RF03`, `RNF01`). |
| **5** | **Administrador** | Kardex del producto trasladado → Reporte de Rotación ABC → Alertas de Bajo Stock | Trazabilidad completa usuario/fecha/hora, análisis de rotación sin doble conteo y alertas por déficit (`RF04`, `RF07`). |

---

## 8. Gestión de Riesgos y Plan de Recorte Controlado (Plan B)

| Riesgo | Probabilidad / Impacto | Plan de Mitigación / Recorte si Falta Tiempo |
| :--- | :---: | :--- |
| **Retraso en tareas frontend secundarias** | Media / Media | **No negociable:** `T-FE-01` a `T-FE-07` (`C1`–`C7`, `C9`, `C10`). **Recortable:** `T-FE-08` (filtros avanzados de historial) y `T-FE-09` (limpieza de archivos muertos no importados) pueden quedar postergados si comprometen las horas de documentación del lunes. |
| **Despliegue en servidor externo falla o consume tiempo** | Media / Alta | Priorizar despliegue reproducible local en Docker Compose + Nginx en modo producción (`APP_ENV=production`, `APP_DEBUG=false`, `frontend/dist`) conforme a `infra#2`, documentando en `infra/README.md`. |
| **Observación sobre tabla `ajustes_inventario` sin módulo CRUD propio** | Baja / Baja | Mantener el flujo real implementado (`POST /api/movements/exit` con `reason: 'damaged'` → `Ajuste Negativo` en Kardex) y declararlo explícitamente en la sección **4.6 Limitaciones y mejoras pendientes** del Informe Final. |
| **Preguntas sobre la salida de Franklin Quispe** | Alta / Media | Presentar evidencia objetiva en los commits de reasignación (`774b476` en `docs`, `9091014` en `infra`, `PR #10`–`#12` en `frontend`) demostrando que los 3 integrantes restantes conocen y operan todo el producto. |

---

## 9. Definition of Done (DoD) del Sprint Unificado

El Sprint Unificado se considerará **Terminado** únicamente cuando se cumplan todas las condiciones siguientes:

1. **Frontend:** `npm run lint` y `npm run build` ejecutan sin errores; defectos críticos/altos `C1`–`C7`, `C9` y `C10` resueltos y fusionados en `main`.
2. **Backend e Infraestructura:** Suite **PHPUnit 12** y **Laravel Pint** pasan al 100 % tras `migrate:fresh --seed`; el entorno Docker Compose + Nginx levanta en modo pruebas sirviendo el frontend compilado y la API sin errores de consola.
3. **Documentación (`docs/`):** Carpetas `docs/uml/` (DER v2 + 4 diagramas UML), `docs/prototipos/` (capturas reales) y `docs/informes/` (Informe Técnico Final Capítulos I–IV + Anexos) completas, coherentes con MySQL 8.4 y Sanctum, redactadas en tercera persona impersonal y sin textos residuales de plantilla.
4. **Exposición:** Diapositivas terminadas y al menos 2 ensayos completos aprobados con el guion de demostración en vivo.

---

## 10. Seguimiento en GitHub (Tablero de Tareas)

| Tarea | Responsable | Issue |
| :--- | :--- | :--- |
| **T-FE-01** | William | [frontend#13](https://github.com/wdominic6/inventario-electronico-frontend/issues/13) |
| **T-FE-02** | William | [frontend#14](https://github.com/wdominic6/inventario-electronico-frontend/issues/14) |
| **T-FE-03** | William | [frontend#15](https://github.com/wdominic6/inventario-electronico-frontend/issues/15) |
| **T-FE-04** | William | [frontend#16](https://github.com/wdominic6/inventario-electronico-frontend/issues/16) |
| **T-FE-05** | William | [frontend#17](https://github.com/wdominic6/inventario-electronico-frontend/issues/17) |
| **T-FE-06** | William | [frontend#18](https://github.com/wdominic6/inventario-electronico-frontend/issues/18) |
| **T-FE-07** | William | [frontend#19](https://github.com/wdominic6/inventario-electronico-frontend/issues/19) |
| **T-FE-08** | William | [frontend#20](https://github.com/wdominic6/inventario-electronico-frontend/issues/20) |
| **T-FE-09** | William | [frontend#21](https://github.com/wdominic6/inventario-electronico-frontend/issues/21) |
| **T-BE-01** | Anthony | [backend#36](https://github.com/wdominic6/inventario-electronico-backend/issues/36) |
| **T-BE-02** | Anthony | [backend#37](https://github.com/wdominic6/inventario-electronico-backend/issues/37) |
| **T-INF-01** | William | [infra#2](https://github.com/wdominic6/inventario-electronico-infra/issues/2) |
| **T-DOC-01** | Anthony | [docs#11](https://github.com/wdominic6/inventario-electronico-docs/issues/11) |
| **T-DOC-02** | Anthony | [docs#12](https://github.com/wdominic6/inventario-electronico-docs/issues/12) |
| **T-DOC-03** | Carlos | [docs#13](https://github.com/wdominic6/inventario-electronico-docs/issues/13) |
| **T-DOC-04** | Anthony + William | [docs#14](https://github.com/wdominic6/inventario-electronico-docs/issues/14) |
| **T-DOC-05** | Todos | [docs#15](https://github.com/wdominic6/inventario-electronico-docs/issues/15) |
| **T-DOC-06** | Carlos | [docs#16](https://github.com/wdominic6/inventario-electronico-docs/issues/16) |
| **T-DOC-07** | Carlos + Todos | [docs#17](https://github.com/wdominic6/inventario-electronico-docs/issues/17) |
