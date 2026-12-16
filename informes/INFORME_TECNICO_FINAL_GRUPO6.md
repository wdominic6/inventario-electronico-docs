# INFORME TÉCNICO FINAL DEL PROYECTO DE SOFTWARE

**UNIVERSIDAD NACIONAL DEL ALTIPLANO — PUNO**  
**FACULTAD DE INGENIERÍA MECÁNICA ELÉCTRICA, ELECTRÓNICA Y SISTEMAS**  
**ESCUELA PROFESIONAL DE INGENIERÍA DE SISTEMAS**

**TEMA:**  
**Sistema Web de Gestión Logística e Inventario de Productos Electrónicos**

**PRESENTADO POR (GRUPO 6):**  
- Quispe Cruz Anthony Junior  
- Tito Monteagudo William Dominic  
- Vilca Carpio Carlos Daniel  

**CURSO:** Ingeniería de Software — **SEMESTRE:** 2026-II  
**DOCENTE:** Ing. Marga Isabel Ingaluque Arapa  
**PUNO, PERÚ — 2026**

> *Nota organizativa:* El equipo se organizó inicialmente con cuatro integrantes; tras el retiro de Quispe Huaman Franklin Victor en noviembre de 2026, sus responsabilidades asignadas en especificación de requisitos, módulo de consultas/ventas y módulo de reportes/alertas fueron asumidas íntegramente por Tito Monteagudo William Dominic, preservándose en su totalidad el alcance, la arquitectura y los entregables comprometidos bajo la estructura de tres Sprints.

---

## CAPÍTULO I. FUNDAMENTACIÓN Y REQUISITOS DEL SOFTWARE

### 1.1. Contexto y situación problemática

El proyecto se desarrolló en el contexto operativo de pequeñas y medianas empresas (pymes) dedicadas a la comercialización, importación y distribución de componentes, módulos y equipos electrónicos (tales como resistencias, condensadores, semiconductores, microcontroladores, sensores, placas de desarrollo e instrumentos de medición). En este sector comercial, la elevada rotación de artículos y la similitud física entre dispositivos exigen un control riguroso de especificaciones técnicas (valor nominal, tolerancia, voltaje de operación y encapsulado) y de ubicación física exacta en estanterías.

Antes de la intervención tecnológica, el diagnóstico en organizaciones locales evidenció la inexistencia de un control automatizado y centralizado para gestionar el inventario multi-sucursal y la trazabilidad técnica de componentes. La gestión descansaba sobre registros manuales en cuaderno o en hojas de cálculo locales desactualizadas, provocando desfases frecuentes entre el saldo lógico y las existencias físicas reales. Esta situación afectaba directamente a tres perfiles:

- **Personal de almacén:** invertía tiempo excesivo en búsquedas físicas dentro de gavetas y estanterías, enfrentaba discrepancias de saldo y registraba errores de selección entre componentes visualmente similares.
- **Personal de ventas:** carecía de visibilidad instantánea sobre la disponibilidad real en otras sedes o depósitos, dificultando la confirmación inmediata de pedidos en mostrador y dependiendo de verificaciones informales con demoras.
- **Administradores y gerentes:** adoptaban decisiones de reposición y distribución entre sucursales basadas en datos fragmentados, sin alertas tempranas de quiebre ni clasificación económica del movimiento de mercancía.

Entre las principales consecuencias operativas figuraban la actualización diferida e inconsistente del inventario, errores de despacho, pérdidas económicas por sobrestock o desabastecimiento y descoordinación crónica entre áreas y sucursales. Ante ello, resultó pertinente desarrollar una solución web centralizada con persistencia transaccional y arquitectura desacoplada capaz de automatizar entradas, salidas, traslados, consultas multi-sucursal y analítica de inventario en tiempo real.

### 1.2. Objetivos y alcance del proyecto

#### Objetivo general
Desarrollar un sistema web centralizado para la gestión logística y control de inventario de productos electrónicos en pymes, optimizando la trazabilidad técnica, las entradas, salidas y transferencias de mercancía, y garantizando el acceso seguro y simultáneo desde múltiples sucursales en tiempo real.

#### Objetivos específicos
1. **OE1:** Levantar y especificar las necesidades operativas de la pyme electrónica mediante historias de usuario, modelado de requisitos y validación en establecimientos reales del rubro.
2. **OE2:** Formular la arquitectura web cliente-servidor (API REST + SPA) y el modelo relacional normalizado en MySQL 8.4 para asegurar modularidad, integridad referencial y escalabilidad multi-sucursal.
3. **OE3:** Codificar e integrar los módulos esenciales del sistema (seguridad RBAC, catálogo técnico con etiquetado Code 128B, motor transaccional ACID, transferencias por estados, consultas en tiempo real, reportes analíticos ABC, comunicación interna y directorio referencial de proveedores).
4. **OE4:** Ejecutar pruebas técnicas automatizadas (funcionales, de API, de permisos y de concurrencia) y validación operativa en campo para garantizar la calidad, confiabilidad y pertinencia del producto desplegado.

#### Alcance final ejecutado y ajustes respecto del Plan de Proyecto
Al concluir los tres Sprints de desarrollo, el sistema web quedó completamente integrado con los módulos comprometidos y subsanó todas las observaciones formuladas durante la revisión del Plan de Proyecto inicial:

- **Módulo de Seguridad, Autenticación y Auditoría:** acceso mediante Laravel Sanctum 4.0 (*Bearer Token*), control basado en roles (`Administrador`, `Almacén`, `Ventas`), gestión de usuarios y bitácora inalterable en `logs_auditoria`.
- **Módulo de Sucursales, Almacenes y Proveedores:** administración de sedes, ubicaciones físicas detalladas (estante, nivel, casillero) y un **directorio referencial de proveedores** sobre la tabla `proveedores` (incorporado en el Sprint 3 a partir de las entrevistas de campo).
- **Módulo de Catálogo Técnico y Código de Barras (Code 128B):** gestión de componentes con atributos electrónicos parametrizados (`voltaje_operacion`, `tolerancia`, `encapsulado`, `especificaciones_extra`), generación e impresión de etiquetas SVG **ISO/IEC 15417 (Code 128B)** de forma individual y en lote, además de soporte de captura rápida mediante **Modo Escáner USB/HID (`F2`)**.
- **Módulo de Movimientos Logísticos (Kardex) y Concurrencia ACID:** registro transaccional de entradas de proveedor, salidas por venta/baja operativa y traslados con bloqueo pesimista a nivel de fila (`SELECT ... FOR UPDATE`).
- **Módulo de Transferencias por Estados entre Sucursales (`H8`):** seguimiento explícito por etapas (`Pendiente / Sin Despachar` → `En tránsito` → `Recibida Completa / Recibida Parcial` o `Cancelada`) con registro de diferencias de recepción.
- **Módulo de Consultas Multicriterio:** buscador técnico en tiempo real y matriz de disponibilidad cruzada entre sucursales.
- **Módulo de Reportes, Alertas y Exportación:** alertas automáticas por `stock_minimo` ordenadas por criticidad y déficit, Dashboard gerencial con **Índice de Salud de Inventario (%)** y valorización por sede y categoría, **Modelo ABC valorizado global (`cantidad × costo_unitario`)** con **Curva de Pareto SVG**, Kardex cronológico y exportación real en formatos **CSV (UTF-8 BOM compatible con Excel) y PDF imprimible** (elevada de planificada a implementada durante el Sprint 3).
- **Módulo de Comunicación Interna entre Roles (Incremento):** mensajería estructurada en hilos con categoría, prioridad, asociación opcional a producto/sucursal, estado (`Abierto`, `En proceso`, `Resuelto`) y atajo contextual **`Coordinar`** desde Stock y Alertas.

**Aspectos que quedaron fuera del alcance (justificados):**
1. **Comercio electrónico (e-commerce) y pasarelas de pago:** excluidos por tratarse de una herramienta de logística interna para mostrador y almacén.
2. **Facturación electrónica SUNAT, contabilidad y planillas:** fuera del dominio logístico del sistema.
3. **Aplicaciones móviles nativas (Android/iOS) y migración automatizada desde sistemas legados:** se garantizó interfaz web responsiva (`360 px`–`1920 px`) y datos semilla estructurados.
4. **Ciclo formal de órdenes de compra a proveedores y reservas bloqueantes de stock:** la validación en campo confirmó que las tiendas no requieren bloqueo formal de inventario previo al despacho; las necesidades puntuales de mostrador se canalizan mediante Comunicación Interna y el directorio de proveedores opera como registro referencial vinculado a las entradas efectivas.

### 1.3. Usuarios e interesados

| Usuario o Interesado | Categoría / Rol | Necesidad Operativa Consolidada | Relación Final con el Software |
| :--- | :--- | :--- | :--- |
| **Personal de Almacén** | Usuario final directo (Primario) | Registrar ingresos, salidas, bajas y traslados por estados; ubicar componentes en estanterías e imprimir etiquetas físicas. | Opera catálogo técnico, etiquetas Code 128B, proveedores, movimientos ACID, transferencias `H8`, Kardex y comunicación interna. |
| **Personal de Ventas** | Usuario final directo (Primario) | Verificar existencias en tiempo real entre sucursales mediante búsquedas rápidas y coordinar pedidos con almacén. | Opera buscador técnico con modo escáner, matriz multi-sucursal, alertas de bajo stock, exportación CSV/PDF permitida y comunicación interna (`Coordinar`). |
| **Administradores / Gerentes** | Usuario e Interesado directo (Cliente) | Supervisar valorización global, salud de existencias, rotación ABC, usuarios/permisos y bitácora de auditoría. | Acceso total incluyendo sucursales, usuarios/RBAC, auditoría, Dashboard gerencial y rotación ABC con Curva de Pareto. |
| **Clientes de la PYME** | Interesado indirecto (Beneficiario) | Recibir confirmaciones inmediatas de stock y entregas exactas según ficha técnica. | No ingresa al software; se beneficia de la reducción de errores de despacho y tiempos de espera. |
| **Proveedores de Electrónica** | Interesado indirecto (Entidad externa) | Proveer componentes e información técnica estandarizada (*datasheets*, encapsulados, tolerancias). | Registrados en el directorio referencial de proveedores y vinculados al historial de entradas de inventario. |

### 1.4. Requisitos funcionales y no funcionales

#### 1.4.1. Requisitos Funcionales (`RF01` – `RF08`)

| Código | Requisito Funcional | Actor(es) | Prioridad | Criterio de Aceptación Verificado |
| :---: | :--- | :--- | :---: | :--- |
| **RF01** | **Autenticación y Control de Acceso por Roles (RBAC):** inicio de sesión seguro y restricción de módulos por rol (`admin`, `almacen`, `ventas`). | Todos | Must | `POST /api/auth/login` emite *Bearer Token* vía Laravel Sanctum 4.0; rutas sin token devuelven HTTP `401` y accesos fuera de rol devuelven `403` (`/sin-acceso`). |
| **RF02** | **Gestión de Catálogo Técnico y Etiquetado:** CRUD de componentes con parámetros electrónicos, costos decimales, categorías y generación de etiquetas Code 128B (individual y lote). | Admin / Almacén (`Ventas` lectura) | Must | Persistencia en MySQL 8.4 con especificaciones JSON, lectura paginada de 43 productos y generación SVG ISO/IEC 15417 verificada. |
| **RF03** | **Consulta y Búsqueda Multicriterio de Stock:** verificación instantánea de existencias por texto, código de barras (modo escáner), categoría, encapsulado, voltaje y sede. | Ventas / Almacén / Admin | Must | Endpoints `/api/stock/search`, `/availability/{product}` y `/by-branch/{branch}` responden sin falsos positivos ni stock cruzado entre sedes. |
| **RF04** | **Registro Transaccional de Movimientos (Kardex):** entradas, salidas por venta/baja y trazabilidad cronológica inalterable con usuario, fecha y saldo resultante. | Almacén / Admin | Must | Cada movimiento actualiza `stocks` y escribe `movimientos_kardex` dentro de `DB::transaction`, permitiendo exportación CSV y PDF. |
| **RF05** | **Transferencias entre Sucursales:** traslados atómicos directos y flujo multi-etapa (`Pendiente → En tránsito → Recibida Completa/Parcial → Cancelada`). | Almacén / Admin | Must | El despacho descuenta en origen con `lockForUpdate()`, la recepción acredita en destino calculando `cantidad_diferencia` y registra doble asiento en Kardex. |
| **RF06** | **Administración de Sucursales, Ubicaciones y Proveedores:** gestión de sedes, coordenadas físicas (estante, nivel, casillero) y directorio de proveedores. | Admin (`Sucursales`) / Almacén (`Ubicaciones` y `Proveedores`) | Should | Bloqueo `409 Conflict` al eliminar sucursales/ubicaciones con inventario activo y baja lógica en proveedores con entradas históricas. |
| **RF07** | **Panel Gerencial, Alertas de Stock Mínimo, ABC y Exportación:** monitoreo de déficits, Dashboard de salud/valorización, rotación ABC con Curva de Pareto y descarga CSV/PDF. | Admin (`Dashboard`/`ABC`) · Todos (`Alertas`) | Should | Clasificación ABC global calculada en servidor sin sesgo de paginación, alertas ordenadas por criticidad (`stock = 0` primero) y exportación CSV UTF-8 BOM segura. |
| **RF08** | **Gestión de Usuarios y Bitácora de Auditoría:** administración de cuentas, sucursal asignada y registro cronológico de acciones del sistema. | Administrador | Must | Toda operación relevante persiste actor, acción y valores anteriores/posteriores en `logs_auditoria`; bloqueo de auto-desactivación del administrador activo. |

*(Nota incremental: adicionalmente se incorporó el **Módulo de Comunicación Interna entre roles** como incremento funcional articulado con `RF03`, `RF05` y `RF07`, documentado en `HU-14` y `HU-19`).*

#### 1.4.2. Requisitos No Funcionales (`RNF01` – `RNF05`)

| Código | Categoría / Atributo | Especificación Verificada | Método de Verificación Aplicado |
| :---: | :--- | :--- | :--- |
| **RNF01** | **Rendimiento y Tiempo de Respuesta** | Procesar consultas de stock y operaciones transaccionales en un tiempo inferior a `2.0 s` en operación regular del servidor API. | Colección Postman / Newman (79 solicitudes, promedio `745 ms`, mínimo `140 ms`) y pruebas HTTP en vivo. |
| **RNF02** | **Seguridad y Protección de Datos** | Contraseñas cifradas con Bcrypt (costo 10) y endpoints protegidos mediante cabecera `Authorization: Bearer <token>` validada por `auth:sanctum` y `RoleMiddleware`. | Inspección de tablas `usuarios` y `personal_access_tokens`; casos de prueba `AuthFeatureTest` y Postman (`401` / `403`). |
| **RNF03** | **Fiabilidad e Integridad ACID** | Garantizar atomicidad y evitar saldos negativos ante operaciones concurrentes mediante `DB::transaction` y bloqueo pesimista `SELECT ... FOR UPDATE` en MySQL 8.4 InnoDB. | Prueba paralela real en `StockConcurrencyFeatureTest` (dos procesos simultáneos sobre stock `10`, saldo final `4` y rechazo `409 Conflict`). |
| **RNF04** | **Compatibilidad y Usabilidad Responsiva** | Interfaz SPA responsiva (`360 px`–`1920 px`) compatible con Chrome, Firefox y Edge, sin errores de compilación ni advertencias estáticas. | Revisión multirresolución en navegador, `Oxlint` (`0` errores), `ESLint` (`0` errores) y validación operativa en campo (`4.38/5.00`). |
| **RNF05** | **Mantenibilidad y Arquitectura Desacoplada** | Separación estricta frontend-backend vía JSON REST y partición de rutas transaccionales y de consulta, desplegable en contenedores reproducibles. | Auditoría de repositorios Git, `Laravel Pint` (168 archivos PASS) e `Infra CI` (`nginx -t` PASS en `compose.yaml` y `compose.prod.yaml`). |

### 1.5. Product Backlog final (`HU-01` – `HU-19`)

El Product Backlog final consolidado en [PRODUCT_BACKLOG_TRAZABILIDAD_Y_PRUEBAS.md](./PRODUCT_BACKLOG_TRAZABILIDAD_Y_PRUEBAS.md) completó **19 de 19 historias de usuario (100 %)** a lo largo de tres Sprints bajo priorización MoSCoW (*Must* / *Should*):

| ID | Historia de Usuario | Requisito(s) | Prioridad | Sprint | Estado Final |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **HU-01** | Autenticación con token Sanctum y control de acceso por rol | `RF01`, `RNF02` | Must | Sprint 1 | **Completado** |
| **HU-02** | Gestión de usuarios, asignación de sucursal y bitácora de auditoría | `RF08`, `RNF02` | Must | Sprint 1 | **Completado** |
| **HU-03** | Administración de sucursales y ubicaciones físicas en estantería | `RF06` | Should | Sprint 1 | **Completado** |
| **HU-04** | Gestión de catálogo técnico de componentes electrónicos | `RF02` | Must | Sprint 1 | **Completado** |
| **HU-05** | Registro transaccional de entradas de inventario desde proveedores | `RF04`, `RNF03` | Must | Sprint 2 | **Completado** |
| **HU-06** | Registro de salidas de inventario con control de sobregiro ACID | `RF04`, `RNF03` | Must | Sprint 2 | **Completado** |
| **HU-07** | Transferencias atómicas inmediatas de stock entre sucursales | `RF05`, `RNF03` | Must | Sprint 2 | **Completado** |
| **HU-08** | Consulta del historial auditable de movimientos y detalle | `RF04`, `RF05` | Should | Sprint 2 | **Completado** |
| **HU-09** | Búsqueda multicriterio de stock y disponibilidad entre sucursales | `RF03`, `RNF01` | Must | Sprint 2 | **Completado** |
| **HU-10** | Alertas automáticas de stock mínimo por sucursal y criticidad | `RF07` | Should | Sprint 2 | **Completado** |
| **HU-11** | Dashboard gerencial, rotación ABC base y Kardex cronológico | `RF04`, `RF07` | Should | Sprint 2 | **Completado** |
| **HU-12** | Despliegue integrado en entorno web de pruebas (Docker + Nginx) | `RNF04`, `RNF05` | Must | Sprint 2 | **Completado** |
| **HU-13** | Flujo de estados en transferencias (`Pendiente`, `En tránsito`, `Recibida`, `Cancelada`) | `RF05`, `RNF03` | Must | Sprint 2 | **Completado** |
| **HU-14** | Comunicación Interna entre roles con prioridad, hilo y estado | Incremento | Should | Sprint 2 | **Completado** |
| **HU-15** | Generación e impresión de etiquetas con código de barras Code 128 (`H10`) | `RF02` | Should | Sprint 2 | **Completado** |
| **HU-16** | Modelo ABC valorizado con Curva de Pareto y KPIs de salud de inventario | `RF07` | Must | Sprint 3 | **Completado** |
| **HU-17** | Exportación real de reportes (Inventario, Alertas, Kardex, ABC) en CSV/Excel y PDF | `RF07`, `RF03` | Must | Sprint 3 | **Completado** |
| **HU-18** | Modo escáner de código de barras e impresión de etiquetas Code 128 en lote | `RF02`–`RF04` | Should | Sprint 3 | **Completado** |
| **HU-19** | Directorio referencial de proveedores y atajo contextual hacia Comunicación Interna | `RF04`, Inc. | Should | Sprint 3 | **Completado** |

### 1.6. Modelado de requisitos (Casos de Uso)

El modelado de requisitos consolidó catorce casos de uso (`UC01`–`UC14`) distribuidos entre los tres actores del sistema (**Administrador**, **Personal de Almacén** y **Personal de Ventas**), detallados en [01_diagrama_casos_de_uso.md](../uml/01_diagrama_casos_de_uso.md).

![Diagrama de Casos de Uso Final](../uml/render/01_casos_de_uso.png)

#### Especificación resumida de los casos de uso clave

| Caso de Uso | Actor Principal | Flujo Principal Resumido | Precondición / Regla Crítica |
| :--- | :--- | :--- | :--- |
| **UC01 / UC02** Autenticación, RBAC y Auditoría | Todos / Admin | Emisión de *Bearer Token*, filtrado de rutas y registro automático en `logs_auditoria`. | Contraseña Bcrypt válida y cuenta `activo`; bloqueo de auto-desactivación. |
| **UC06** Entradas y Salidas ACID | Almacén / Admin | Selección de sucursal, proveedor opcional (entradas) o motivo (salidas) y captura rápida `F2` por escáner. | Bloqueo `SELECT ... FOR UPDATE`; rechazo `409 Conflict` ante stock insuficiente. |
| **UC07** Transferencias por Estados (`H8`) | Almacén / Admin | Registro `Pendiente` → despacho (`En tránsito`, descuenta origen) → recepción total/parcial o cancelación. | Control de `cantidad_diferencia` y doble asiento automático en Kardex. |
| **UC08 / UC09** Consulta Multi-Sucursal y Alertas | Ventas / Almacén / Admin | Búsqueda por `SKU`/barras/especificaciones, matriz por estantería, alertas críticas y botón `Coordinar`. | Búsqueda mínima de 2 caracteres; exclusión de sucursales inactivas. |
| **UC10 / UC14** Dashboard, ABC Pareto y Exportación | Admin (`Dashboard`/`ABC`) · Todos (`CSV`/`PDF`) | Cálculo global en servidor (`cantidad × costo_unitario`), gráfico de Pareto (`80 %`/`95 %`) y descarga CSV UTF-8 BOM. | Saneamiento anti-inyección CSV (`'`); HTTP `403` para `ventas` en Kardex y ABC. |
| **UC12** Comunicación Interna | Todos | Creación de hilo con rol destino, prioridad y producto/sede opcionales; respuestas y cierre (`resuelto`). | Visibilidad filtrada por rol en servidor (`MensajeInterno::scopeVisibleFor`). |

---

## CAPÍTULO II. DISEÑO FINAL DEL SOFTWARE

### 2.1. Organización general de la solución

Al concluir el proceso iterativo e incremental, el producto quedó organizado bajo una arquitectura **Cliente-Servidor desacoplada** desplegada sobre **Docker Compose** y **Nginx** con cuatro servicios integrados:

1. **Capa de Presentación (`app_frontend`):** aplicación de página única (*SPA*) desarrollada en **Vue.js 3.5**, **Pinia 4**, **Vue Router 5** y **Vite 8**, responsable de la navegación protegida por roles, formularios reactivos, generación local de códigos de barras **Code 128B** en SVG, renderizado de la **Curva de Pareto ABC** y exportación imprimible a **PDF**.
2. **Gateway HTTP y Proxy Inverso (`app_nginx`):** servidor **Nginx Alpine** que en desarrollo enruta `/api/*` por FastCGI hacia PHP-FPM (`:9000`), y en el perfil de producción/pruebas (`compose.prod.yaml` en puerto `:8080`) sirve directamente el empaquetado estático `frontend/dist` junto con la API REST bajo cabeceras endurecidas (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` y ocultamiento de `X-Powered-By`).
3. **Núcleo de Servicios API REST (`app_backend`):** aplicación **Laravel 13** sobre **PHP 8.4-FPM** autenticada con **Laravel Sanctum 4.0** y particionada explícitamente en dos archivos de rutas: `routes/api_transaccional.php` (autenticación, catálogo, proveedores, movimientos ACID, transferencias por estados, comunicaciones, usuarios y auditoría) y `routes/api_consultas.php` (búsqueda multi-sucursal, disponibilidad, alertas, Dashboard, rotación ABC, Kardex y exportaciones CSV).
4. **Capa de Persistencia (`app_db`):** base relacional **MySQL 8.4 LTS** con motor **InnoDB** (`proyecto_db` con **31 tablas** y base aislada `proyecto_db_testing` para pruebas automatizadas PHPUnit 12).

![Diagrama de Despliegue Docker](../uml/render/05_despliegue_docker.png)

### 2.2. Diseño de clases

El diseño orientado a objetos del backend articula modelos Eloquent mapeados al esquema relacional en español, servicios de dominio dedicados (`StockTransactionService`, `ReportAnalyticsService` y `AuditService`), controladores API especializados, *FormRequests* de validación en español y *JsonResources* como contrato estable hacia Vue.js. Su representación formal actualizada al Sprint 3 se documenta en [02_diagrama_clases.md](../uml/02_diagrama_clases.md).

![Diagrama de Clases de Dominio Final](../uml/render/02_clases_dominio.png)

Las clases principales atienden directamente los requisitos del sistema:
- **Seguridad (`Rol`, `Permiso`, `Usuario`, `AuditLog`):** soportan `RF01` y `RF08` mediante asignación de rol, vínculo opcional de sucursal (`Sucursal "0..1" --> "*" Usuario`) y registro de bitácora.
- **Infraestructura y Catálogo (`Sucursal`, `Ubicacion`, `Categoria`, `Atributo`, `Fabricante`, `UnidadMedida`, `Producto`, `Proveedor`):** modelan `RF02` y `RF06`, combinando composición fuerte (`Sucursal *-- Ubicacion`), atributos EAV por categoría y costos/precios decimales en `Producto`.
- **Existencias y Logística (`Stock`, `Transferencia`, `DetalleTransferencia`, `MovimientoKardex`):** soportan `RF03`, `RF04` y `RF05` con composición `Transferencia "1" *-- "1..*" DetalleTransferencia` y trazabilidad de saldos anterior y resultante.
- **Comunicación Interna (`MensajeInterno`):** materializa el incremento funcional mediante relación autoreferenciada para hilos (`MensajeInterno "0..1" --> "*" MensajeInterno`).
- **Servicios de Negocio (`StockTransactionService`, `ReportAnalyticsService`, `AuditService`):** encapsulan las reglas ACID con `lockForUpdate()`, la analítica ABC valorizada global y la auditoría transversal.

### 2.3. Diseño de interacción

Para representar los escenarios de mayor criticidad técnica y operativa se elaboraron tres diagramas de secuencia finales ([03_diagrama_secuencia_concurrencia.md](../uml/03_diagrama_secuencia_concurrencia.md)):

1. **Control de concurrencia pesimista (`SELECT ... FOR UPDATE`):** ilustra cómo dos peticiones paralelas sobre un mismo ítem se serializan a nivel de fila en MySQL 8.4 InnoDB; la primera confirma el descuento y escribe en `salidas_inventario`, `movimientos_kardex` y `logs_auditoria`, mientras la segunda evalúa el saldo restante actualizado, detecta insuficiencia y ejecuta *rollback* retornando `409 Conflict`.

![Secuencia de Concurrencia ACID](../uml/render/03a_secuencia_concurrencia.png)

2. **Flujo multi-etapa de transferencias (`H8`):** detalla la interacción entre solicitante, aprobador y receptor a través de `TransferController` y `StockTransactionService`, asegurando que el descuento físico ocurra únicamente al despachar y la acreditación al recibir.

![Secuencia de Transferencias por Estados](../uml/render/03b_secuencia_transferencias.png)

3. **Autenticación Laravel Sanctum 4.0 y autorización RBAC:** muestra la emisión de *Bearer Token*, verificación mediante `auth:sanctum` + `RoleMiddleware` y revocación en `/api/auth/logout`.

![Secuencia de Autenticación y RBAC](../uml/render/03c_secuencia_autenticacion.png)

### 2.4. Diseño basado en componentes

El diagrama de componentes evidencia la modularidad del sistema y las interfaces provistas/requeridas entre la SPA Vue, el proxy HTTP Nginx, los módulos del backend Laravel y el motor de persistencia MySQL 8.4 ([04_diagrama_componentes.md](../uml/04_diagrama_componentes.md)).

![Diagrama de Componentes Final](../uml/render/04_componentes.png)

### 2.5. Patrones de diseño aplicados

En el desarrollo efectivo del software se aplicaron seis patrones de arquitectura y diseño comprobables en el código fuente:

| Patrón Aplicado | Problema Específico Identificado | Clases / Archivos Participantes | Cómo Resolvió el Problema |
| :--- | :--- | :--- | :--- |
| **Service Layer (Capa de Servicios)** | Controladores sobrecargados con SQL complejo, transacciones anidadas y cálculos analíticos difíciles de reutilizar y probar. | `StockTransactionService`, `ReportAnalyticsService`, `AuditService` frente a `MovementController`, `TransferController`, `ReportController`, `ReportExportController`. | Aisló la lógica ACID (`lockForUpdate`), el cálculo ABC valorizado global y la bitácora para reutilizarlos entre endpoints REST y exportación CSV sin duplicar consultas. |
| **State Machine (Máquina de Estados en Transferencias)** | Necesidad de controlar traslados físicos en tránsito sin alterar prematuramente el stock ni permitir transiciones inválidas. | `Transferencia`, `TransferController`, métodos `createTransferRequest`, `dispatchTransfer`, `receiveTransfer` y `cancelTransfer` en `StockTransactionService`. | Restringió las transiciones válidas (`Pendiente/Sin Despachar` → `Aprobada/En Transito` → `Recibida Completa|Parcial`, o `Cancelada`) validando estado actual bajo bloqueo de fila. |
| **DTO / API Resource (`JsonResource`)** | Los nombres de columnas en español de MySQL (`codigo_transferencia`, `razon_social`) diferían del contrato JSON limpio exigido por el frontend. | `ProductResource`, `TransferResource`, `CommunicationResource`, `SupplierResource`, `RotationResource`, `DashboardSummaryResource`. | Desacopló el esquema relacional interno de la representación JSON expuesta en la API REST (`RNF05`). |
| **Pipeline / Middleware (Cadena de Responsabilidad)** | Repetir validación de sesión, estado activo y permisos de rol en cada método de controlador generaría omisiones de seguridad. | Middleware `auth:sanctum` + `RoleMiddleware` + `FormRequest` (`StoreTransferRequest`, `StoreSupplierRequest`, etc.) y guardas de Vue Router (`protegerRutaEquipo`, `protect`). | Interceptó cada petición HTTP aplicando autenticación, validación en español y autorización RBAC de manera declarativa por grupo de rutas. |
| **Active Record (Eloquent ORM + Query Scopes)** | Repetición de filtros de visibilidad de mensajes internos y relaciones complejas entre tablas de catálogo y auditoría. | `MensajeInterno` (`scopeVisibleFor`, `isVisibleTo`), `Producto`, `Usuario`, `Transferencia`, `Proveedor`. | Centralizó las consultas relacionales y reglas de visibilidad por rol directamente en los modelos. |
| **State Store Centralizado (Pinia 4 Setup Stores)** | Pérdida de sincronización de filtros, sesiones o contador de mensajes pendientes entre vistas SPA independientes. | `auth.store.js`, `consultas.store.js`, `reportes.store.js`, `usuarios.store.js`, `comunicacion.store.js`. | Mantuvo estado reactivo compartido entre barra lateral y vistas activas, limpiando credenciales y cachés automáticamente en `clearSession()`. |

### 2.6. Diseño de datos

El modelo lógico y físico final quedó documentado en el **DER v2** ([DER_v2_Logistica_Inventario.md](../uml/DER_v2_Logistica_Inventario.md), [DER_v2_Logistica_Inventario.dbml](../uml/DER_v2_Logistica_Inventario.dbml) y [DER_v2_Logistica_Inventario.pdf](../uml/DER_v2_Logistica_Inventario.pdf)), implementado sobre **MySQL 8.4 LTS (InnoDB)** con **31 tablas totales**:

- **28 tablas de dominio:** `roles`, `permisos`, `rol_permisos`, `usuarios`, `logs_auditoria`, `sucursales`, `ubicaciones`, `proveedores`, `fabricantes`, `unidades_medida`, `categorias`, `atributos`, `categoria_atributos`, `productos`, `producto_atributo_valores`, `stocks`, `stock_minimos`, `entradas_inventario`, `detalles_entrada`, `salidas_inventario`, `detalles_salida`, `ajustes_inventario`, `detalles_ajuste`, `transferencias`, `detalles_transferencia`, `tipos_movimiento`, `movimientos_kardex` y `mensajes_internos`.
- **3 tablas técnicas de soporte del framework:** `personal_access_tokens` (Laravel Sanctum 4.0), `sessions` y `migrations`.

Destacan como decisiones de integridad física las restricciones `CHECK` en `transferencias` (`estado` y `estado_logistico`), `detalles_ajuste`, valores EAV excluyentes (`chk_atributo_valor_unico`), índices compuestos únicos de existencia por ubicación `(id_producto, id_sucursal, id_ubicacion)` en `stocks` y claves foráneas con protección ante borrado.

### 2.7. Diseño de interfaces

La interfaz web responsiva de la SPA cuenta con 13 vistas y flujos representativos capturados directamente del sistema integrado en [docs/prototipos/](../prototipos/README.md):

| Pantalla | Archivo de Evidencia | Descripción Funcional y Relación con Requisitos |
| :--- | :--- | :--- |
| Inicio de sesión | [01_login.png](../prototipos/01_login.png) | Autenticación segura Sanctum (`RF01`, `RNF02`) sin desplazamiento innecesario. |
| Dashboard Gerencial | [02_dashboard_gerencial.png](../prototipos/02_dashboard_gerencial.png) | KPIs ejecutivos (valorización `S/ 35 921.30`, **Salud 96.1 %**), barras por sucursal y categoría (`RF07`). |
| Catálogo Técnico | [03_catalogo_tecnico.png](../prototipos/03_catalogo_tecnico.png) | Gestión paginada completa (43 componentes), atributos electrónicos y acciones de etiqueta (`RF02`). |
| Etiquetas Code 128B | [04_etiquetas_code128_lote.png](../prototipos/04_etiquetas_code128_lote.png) | Vista previa SVG ISO/IEC 15417 (`CIR-LM358`) e impresión individual o en lote (`RF02`, `HU-15`, `HU-18`). |
| Buscador de Stock y Escáner | [05_buscador_stock_escaner.png](../prototipos/05_buscador_stock_escaner.png) | Modo Escáner `F2`, filtros técnicos, matriz por sucursal, botón `Coordinar` y exportación CSV/PDF (`RF03`). |
| Entradas de Inventario | [06_movimientos_entradas.png](../prototipos/06_movimientos_entradas.png) | Formulario transaccional con proveedor referencial y captura instantánea de ítems por escáner (`RF04`). |
| Transferencias por Estados | [07_transferencias_estados.png](../prototipos/07_transferencias_estados.png) | Flujo `H8` (`Pendiente → En tránsito → Recibida`) con confirmación de cantidades y diferencias (`RF05`). |
| Rotación ABC y Pareto | [08_rotacion_abc_pareto.png](../prototipos/08_rotacion_abc_pareto.png) | Clasificación valorizada global (`A/B/C`), Curva de Pareto SVG (`80 % / 95 %`) y exportación (`RF07`, `HU-16`). |
| Alertas de Stock Mínimo | [09_alertas_stock_minimo.png](../prototipos/09_alertas_stock_minimo.png) | Listado priorizado por quiebres (`stock = 0`) y déficit, exportación CSV/PDF y botón `Coordinar` (`RF07`). |
| Kardex Cronológico | [10_kardex_producto.png](../prototipos/10_kardex_producto.png) | Trazabilidad por producto con saldos anterior/resultante, filtros de fecha y descarga CSV/PDF (`RF04`). |
| Directorio de Proveedores | [11_proveedores.png](../prototipos/11_proveedores.png) | Gestión referencial reutilizando la tabla `proveedores` con búsqueda y validación de RUC (`RF06`, `HU-19`). |
| Comunicación Interna | [12_comunicacion_interna.png](../prototipos/12_comunicacion_interna.png) | Hilos por rol, prioridad, estado (`Abierto`/`En proceso`/`Resuelto`) y contador en barra lateral (`HU-14`). |
| Auditoría del Sistema | [13_usuarios_auditoria.png](../prototipos/13_usuarios_auditoria.png) | Bitácora cronológica de eventos de usuarios, catálogo, stock y transferencias (`RF08`). |

![Dashboard Gerencial con Salud de Inventario y Valorización](../prototipos/02_dashboard_gerencial.png)

![Buscador Multicriterio con Modo Escáner y Matriz Multi-Sucursal](../prototipos/05_buscador_stock_escaner.png)

![Rotación ABC Valorizada y Curva de Pareto SVG](../prototipos/08_rotacion_abc_pareto.png)

![Transferencias por Estados (H8)](../prototipos/07_transferencias_estados.png)

![Comunicación Interna entre Roles](../prototipos/12_comunicacion_interna.png)

---

## CAPÍTULO III. DESARROLLO ITERATIVO E INCREMENTAL MEDIANTE SCRUM

### 3.1. Organización del equipo Scrum

El desarrollo aplicó el **modelo iterativo e incremental basado en prácticas ágiles (Scrum adaptado al entorno académico)** con una rotación estructurada de responsabilidades sobre el equipo activo de tres integrantes tras la reorganización de noviembre:

| Integrante | Rol Principal Asumido | Responsabilidades y Participación Efectiva |
| :--- | :--- | :--- |
| **Tito Monteagudo William Dominic** | Líder Técnico (*Scrum Master técnico*) · Desarrollador Backend (Arquitectura API y Transacciones) · Desarrollador Frontend (Ventas, Reportes, Comunicación y Estabilización) · Infraestructura | Diseño de arquitectura API, transacciones ACID `lockForUpdate()`, módulos de usuarios/auditoría, transferencias por estados (`H8`), comunicación interna, modelo ABC valorizado/exportaciones CSV, estabilización frontend `C1`–`C12`, vistas de consultas/reportes/Pareto/escáner/lote/proveedores, perfil Docker de producción (`infra#2`), auditoría UML/PlantUML y consolidación documental. |
| **Quispe Cruz Anthony Junior** | Desarrollador Backend (Base de Datos, Consultas y QA) · Modelador DER/UML | Migraciones y seeders iniciales (`31 tablas` incluyendo `mensajes_internos` y `ComunicacionesSeeder`), correcciones `A1`–`A9` en reportes y consultas multi-sucursal, pruebas automatizadas PHPUnit / Laravel Pint, prueba paralela de concurrencia `FOR UPDATE`, colección Postman/Newman base, modelado `DER v2` (DBML/MD/PDF) y diagramas UML base. |
| **Vilca Carpio Carlos Daniel** | Desarrollador Frontend Base (UI/UX y Almacén) · Documentación de Usuario y Prototipos | Estructuración inicial del layout SPA, vistas base de login, catálogo, ubicaciones y formularios de movimientos (`frontend PR #12`), apoyo en instrumento de validación operativa en campo y documentación de apoyo para el usuario final. |

### 3.2. Planificación general de los Sprints

| Sprint | Marco Temporal | Objetivo del Sprint | Historias Seleccionadas | Incremento Funcional Obtenido |
| :---: | :---: | :--- | :--- | :--- |
| **Sprint 1** | Semanas 4–10 | Definir requisitos, arquitectura cliente-servidor, DER en MySQL 8.4, UML, autenticación Sanctum, sucursales y catálogo técnico base. | `HU-01` – `HU-04` | Entorno Docker dev (`MySQL 8.4` + `Laravel 13` + `Vue 3.5`), autenticación Sanctum + RBAC, gestión de usuarios/auditoría, sucursales, ubicaciones y catálogo técnico electrónico (43 SKUs sembrados). |
| **Sprint 2** | Semanas 11–14 | Construir y estabilizar el motor transaccional ACID, transferencias `H8`, consultas multi-sucursal, alertas, reportes base, Comunicación Interna, etiquetas Code 128B y despliegue web reproducible. | `HU-05` – `HU-15` | Sistema integrado estable (`C1`–`C12` resueltos), entradas/salidas/traslados `FOR UPDATE`, transferencias por estados, buscador técnico, alertas, Dashboard/ABC/Kardex base, Comunicación Interna, etiquetas Code 128B y despliegue `compose.prod.yaml` (`:8080`). |
| **Sprint 3** | Semanas 15–17 | Validar operativamente el producto en tiendas reales del rubro, implementar las mejoras priorizadas derivadas de las entrevistas y antecedentes, y cerrar QA/documentación final. | `HU-16` – `HU-19` | Validación en campo (`n=2`, promedio `4.38/5.00`), Modelo ABC valorizado con Curva de Pareto SVG, Dashboard con Salud % y desgloses, exportación real CSV UTF-8 BOM y PDF, Modo Escáner `F2`, etiquetas en lote, directorio de proveedores y atajo `Coordinar`. |

### 3.3. Desarrollo de los Sprints

#### SPRINT N.º 1 (Semanas 4–10) — Fundamentos, Arquitectura, Seguridad y Catálogo Base

- **a) Objetivo del Sprint:** establecer los requisitos funcionales y no funcionales, el modelo de datos relacional en MySQL 8.4, el entorno multicontenedor Docker, la seguridad Sanctum con RBAC, las sucursales/ubicaciones y el catálogo técnico electrónico.
- **b) Funcionalidades e historias desarrolladas:** `HU-01` (Autenticación y RBAC), `HU-02` (Usuarios y Auditoría), `HU-03` (Sucursales y Ubicaciones) y `HU-04` (Catálogo Técnico con parámetros electrónicos).
- **c) Análisis de las funcionalidades:** se definieron las reglas de negocio para distinguir los tres roles (`admin`, `almacen`, `ventas`), proteger la eliminación de sedes o categorías con registros dependientes (`409 Conflict`) y estructurar especificaciones electrónicas (combinando columnas indexadas como `encapsulado`, `voltaje_operacion` y `tolerancia` con un esquema EAV por categoría y `especificaciones_extra` JSON).
- **d) Decisiones y ajustes de diseño:** se adoptó **MySQL 8.4 LTS (InnoDB)** en lugar de PostgreSQL por ligereza y compatibilidad en contenedores Docker, y **Laravel Sanctum 4.0** en vez de JWT para revocación nativa de sesiones en base de datos (`personal_access_tokens`). Asimismo, se particionaron las rutas de Laravel en `api_transaccional.php` y `api_consultas.php` y se sembraron 43 componentes reales en `CatalogoSeeder`.
- **e) Implementación y participación:** Anthony construyó las migraciones base (`30 tablas` iniciales) y seeders; William implementó la estructura API REST, Sanctum/RBAC, sucursales, ubicaciones, usuarios y auditoría; Carlos implementó la base visual de login, layout con barra lateral y formularios iniciales de catálogo.
- **f) Pruebas realizadas:** `AuthFeatureTest` (5 casos), `BranchLocationFeatureTest` (3 casos), `CatalogFeatureTest` (4 casos) y `UserAuditFeatureTest` (5 casos) ejecutados con PHPUnit 12 y verificados en colección Postman inicial.
- **g) Incremento obtenido:** plataforma base autenticada y multi-sucursal capaz de gestionar usuarios con bitácora y registrar componentes electrónicos con sus coordenadas físicas y parámetros técnicos.
- **h) Dificultades, correcciones y mejoras:** tras detectarse inconsistencias en el Plan de Semana 3 y ocurrir el retiro de un integrante en noviembre, se actualizaron las asignaciones en GitHub, se corrigieron los contratos entre Laravel y Vue (campos `sku`, `unit_cost`, `unit_price`) y se reorientó el trabajo hacia la integración del Sprint 2.
- **i) Evidencias:** migraciones `2026_11_08_*` y `2026_11_14_*`, `Seeders` de catálogo/sucursales, `frontend PR #12` y pruebas base en `Backend CI`.

#### SPRINT N.º 2 (Semanas 11–14) — Motor Transaccional ACID, Transferencias `H8`, Comunicación Interna y Estabilización

Los detalles exhaustivos quedaron registrados en [INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md](./INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md) y se sintetizan a continuación:

- **a) Objetivo del Sprint:** completar los módulos logísticos transaccionales, las consultas multi-sucursal, las alertas y reportes gerenciales, la estabilización integral del frontend (`C1`–`C12`), el módulo incremental de Comunicación Interna, las etiquetas Code 128 (`H10`) y el despliegue de pruebas en Docker/Nginx.
- **b) Funcionalidades e historias desarrolladas:** `HU-05` a `HU-15` (entradas, salidas, traslados atómicos, transferencias por estados `H8`, historial, buscador multi-sucursal, alertas por déficit, Dashboard/Kardex/ABC base, Comunicación Interna, etiquetas Code 128B y despliegue `infra#2`).
- **c) Análisis de las funcionalidades:** se formalizó el ordenamiento determinista por `(product_id, location_id)` e `id_sucursal` antes de adquirir bloqueos `SELECT ... FOR UPDATE` para impedir *deadlocks*; se diseñó la máquina de estados en cuatro pasos de `transferencias` sin alterar existencias hasta el despacho; y se definió el modelo autoreferenciado `mensajes_internos` con filtrado de visibilidad por rol en servidor.
- **d) Decisiones y ajustes de diseño:** se agregó la migración 31 (`mensajes_internos`) + `ComunicacionesSeeder`; se reutilizaron `transferencias` y `detalles_transferencia` configurando `$timestamps = false` para evitar migraciones extra; se implementó el generador puro SVG `code128.js` (107 patrones ISO/IEC 15417) sin dependencias externas; y se consolidó `compose.prod.yaml` con `APP_DEBUG=false`.
- **e) Implementación y participación:** William desarrolló `TransferController`, `CommunicationController`, `StockTransactionService` (estados `H8`), la estabilización frontend `C1`–`C12` (`PR #22`), las vistas de comunicaciones, transferencias por estados y etiquetas (`PR #23`), y el despliegue `infra#2` (`PR #7`); Anthony ejecutó las correcciones `A1`–`A9`, la migración `mensajes_internos` (`backend PR #40`), las evidencias QA iniciales (`backend PR #41`), el `DER v2` (`31 tablas`) y los diagramas UML base (`docs PR #20`).
- **f) Pruebas realizadas:** `Backend CI` (`run 49066763016`) con **44 pruebas aprobadas (1 336 aserciones)** y `Laravel Pint` (161 archivos); prueba paralela `StockConcurrencyFeatureTest` con `409 Conflict`; `Frontend CI` (`run 49066768886`) con **118 módulos**; e `Infra CI` (`run 47712724216`).
- **g) Incremento obtenido:** producto web integrado end-to-end con control transaccional ACID, mensajería interna operativa entre roles y etiquetado Code 128 listo para demostración y validación en tiendas reales.
- **h) Dificultades, correcciones y mejoras:** se resolvieron los 12 defectos de interfaz (`C1`–`C12`: `/sin-acceso` real, paginación completa de los 43 productos, precios decimales, selectores legibles y limpieza de formularios), se normalizó `'Almacén' -> 'almacen'` y `'En Transito'` para cumplir los `CHECK` de MySQL, y se corrigió un error del compilador SFC Vue en `EtiquetaProductoModal.vue` causado por `</script>` literal en cadena HTML.
- **i) Evidencias:** `backend PR #40`–`#43`, `frontend PR #22`–`#23`, `infra PR #7`, `docs PR #20`–`#23` y [INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md](./INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md).

#### SPRINT N.º 3 (Semanas 15–17) — Validación en Campo, Analítica ABC Valorizada, Exportaciones y Cierre Final

- **a) Objetivo del Sprint:** validar el producto desplegado mediante entrevistas estructuradas en establecimientos reales de Puno, cerrar las brechas detectadas aplicando directamente los antecedentes del Plan y completar la verificación QA, los diagramas finales y los entregables académicos.
- **b) Funcionalidades e historias desarrolladas:** `HU-16` (Modelo ABC valorizado global + Curva de Pareto SVG + Índice de Salud en Dashboard), `HU-17` (Exportación real CSV UTF-8 BOM y PDF imprimible), `HU-18` (Modo Escáner USB/HID `F2` e impresión de etiquetas Code 128 en lote) y `HU-19` (Directorio referencial de proveedores y atajo contextual `Coordinar`).
- **c) Análisis de las funcionalidades:** a partir de las dos entrevistas de campo ([VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md](./VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md)) se detectó consenso del **100 %** en exportar reportes hacia Excel/CSV y PDF, necesidad de lectura con escáner e impresión en lote ante catálogos superiores a `1 000 SKUs` (*Universal*, Jr. Lampa), utilidad de coordinar proveedores desde un directorio referencial sin añadir módulos contables de órdenes de compra (Jr. Ilo) y conveniencia de corregir el cálculo ABC para que evalúe el **valor monetario (`cantidad × costo_unitario`) sobre todo el universo filtrado** en servidor conforme a Lima Camizan (2024).
- **d) Decisiones y ajustes de diseño:** se mantuvo intacto el **DER v2 de 31 tablas** (cero migraciones adicionales), reutilizando la tabla `proveedores` mediante `SupplierController` y soportando `supplier_id` opcional en `POST /api/movements/entry` (con baja lógica si existen entradas históricas). Se creó `ReportAnalyticsService` para unificar la lógica de ABC valorizado, alertas y Kardex, y `ReportExportController` para descargas `StreamedResponse` con cabecera `\xEF\xBB\xBF` y neutralización de fórmulas CSV (`=`, `+`, `-`, `@`). En frontend se construyó `CurvaParetoAbc.vue` en SVG puro y `EtiquetasLoteModal.vue` sin agregar librerías npm externas.
- **e) Implementación y participación:** William implementó `backend PR #44` (`ReportAnalyticsService`, `ReportExportController`, `SupplierController`, `Sprint3EnhancementsFeatureTest`), `frontend PR #24` (`CurvaParetoAbc.vue`, `exportacion.js`, modo escáner `F2`, `EtiquetasLoteModal.vue`, vista `/proveedores` y botón `Coordinar`), además de la actualización de colección Postman (`backend PR #45`), UML Sprint 3, capturas reales, Informe Final, Manual y Guion de Exposición, consolidando los aportes previos de Anthony (BD/QA/DER) y Carlos (UI base e instrumento de validación).
- **f) Pruebas realizadas:** `Sprint3EnhancementsFeatureTest` (4 pruebas nuevas), elevando la suite PHPUnit a **48 pruebas aprobadas (2 133 aserciones)**; `Laravel Pint` PASS sobre **168 archivos**; `Frontend CI` (`49162266949`) con `Oxlint` (`0` warnings/errors), `ESLint` (`0` errores) y `vite build` (**126 módulos**); y colección **Postman/Newman** ejecutada con **79 / 79 requests** funcionales aprobadas.
- **g) Incremento obtenido:** versión final integral validada operativamente, con analítica gerencial ABC valorizada, exportación multi-formato segura, lectura rápida por escáner, etiquetado masivo y coordinación contextual completa.
- **h) Dificultades, correcciones y mejoras:** durante las verificaciones finales en vivo se detectó que los 43 productos de la instancia local `proyecto_db` conservaban `costo_unitario` en `NULL` respecto al seeder actualizado de `CatalogoSeeder`, lo cual mostraba `S/ 0.00` en la valorización del Dashboard; se sincronizaron los costos reales desde `CatalogoSeeder` (`43/43` productos valorizados, reflejando `S/ 35 921.30`), y se corrigió en el script de Newman el listado de claves de `/api/communications/summary` (incorporando `urgent_pending`).
- **i) Evidencias:** `backend PR #44` (`f9cee3d`) y `PR #45` (`124e2de`), `frontend PR #24` (`25c6492`), colección Postman de 79 requests, logs en `backend/postman/evidencias/`, entrevistas en `docs/informes/`, capturas en `docs/prototipos/` y diagramas UML finales en `docs/uml/`.

### 3.4. Integración progresiva de los incrementos

La integración continua garantizó que cada incremento se incorporara progresivamente sobre `main` sin regresiones:
1. El **Sprint 1** entregó el esqueleto desacoplado, la seguridad Sanctum/RBAC, sedes, ubicaciones y catálogo técnico.
2. El **Sprint 2** acopló sobre esa base el motor ACID de existencias, el flujo de transferencias `H8`, las consultas cruzadas, la comunicación interna en barra lateral y la estabilización visual completa (`C1`–`C12`), validada con el despliegue Nginx de producción.
3. El **Sprint 3** enriqueció las vistas y servicios existentes sin romper contratos previos: añadió analítica ABC en servidor sobre la misma ruta `/api/reports/rotation`, expuso exportaciones sobre los mismos filtros de consulta, habilitó `supplier_id` sin romper `supplier_name` en entradas e integró el atajo `Coordinar` entre Consultas/Alertas y Comunicación Interna.

### 3.5. Tecnologías y herramientas utilizadas

| Elemento | Tecnología Realmente Utilizada | Justificación de Diferencias respecto del Plan Inicial |
| :--- | :--- | :--- |
| **Lenguajes** | PHP 8.4 (Backend) · JavaScript ES2023, HTML5 y CSS3 (Frontend) | Conforme al Plan actualizado. |
| **Frameworks y Librerías** | **Laravel 13** (`^13.17`) + **Laravel Sanctum 4.0** (`Bearer Token`); **Vue.js 3.5** (`^3.5.42`) + **Pinia 4** (`^4.0.3`) + **Vue Router 5** (`^5.3.1`) + **Vite 8** (`^8.2.2`) | Se reemplazó JWT (mención preliminar de antecedentes) por **Laravel Sanctum 4.0** al ser la solución oficial de Laravel 13 para tokens con revocación en BD. |
| **Base de Datos** | **MySQL 8.4 LTS** con motor **InnoDB** (`31 tablas`, `SELECT ... FOR UPDATE`) | En el Plan inicial de Semana 3 se previó PostgreSQL; durante la construcción se migró a **MySQL 8.4 InnoDB** por menor huella en Docker Compose, soporte nativo de restricciones `CHECK` y bloqueo pesimista por fila. |
| **Modelado y Diagramación** | **DBML**, **PlantUML** (renders PNG/SVG), **Mermaid** y **DBeaver** | Se emplearon fuentes versionables en código (`PlantUML` + `DBML` + `Mermaid`) junto con DBeaver en reemplazo de herramientas exclusivamente visuales (StarUML/Lucidchart), facilitando control de versiones y sincronización exacta con el código. |
| **Control de Versiones y CI/CD** | **Git** y **GitHub** (4 repositorios: `backend`, `frontend`, `infra`, `docs`) con **GitHub Actions** | Permitió validar automáticamente migraciones, PHPUnit, Pint, lint y Nginx en cada *Pull Request*. |
| **Pruebas y Calidad** | **PHPUnit 12.5**, **Laravel Pint 1.27**, **Postman / Newman**, **Oxlint**, **ESLint** y navegador web | Se sustituyó Vitest por pruebas integradas end-to-end en backend PHPUnit 12 + Postman/Newman y verificación estática doble (`Oxlint` + `ESLint`) + `vite build`. |
| **Infraestructura** | **Docker Compose** (`compose.yaml` y `compose.prod.yaml`) + **Nginx Alpine** | Entorno reproducible en desarrollo y producción local sin exposición directa de MySQL en producción. |

### 3.6. Seguimiento del cronograma

El cronograma definitivo quedó consolidado en **17 semanas académicas** distribuidas en Semana 3 (Planificación inicial), **Sprint 1 (Semanas 4–10)**, **Sprint 2 (Semanas 11–14)** y **Sprint 3 (Semanas 15–17)**. El ajuste respecto de los 4 Sprints planteados al inicio del curso respondió al retiro de un integrante en noviembre y a la necesidad de sincronizar la integración backend-frontend antes de la validación en tiendas reales; no obstante, **todas las actividades hasta el Hito de Semana 17 concluyeron con el 100 % del alcance cubierto**.

---

## CAPÍTULO IV. VERIFICACIÓN, VALIDACIÓN Y RESULTADOS FINALES

### 4.1. Estado final del producto de software

Al término del Sprint 3, el sistema web se encuentra **100 % integrado, probado y operativo** en entorno Docker Compose + Nginx, comprendiendo los siguientes módulos implementados y verificados:

1. **Autenticación Sanctum 4.0, Usuarios y Auditoría (`RF01`, `RF08`):** gestión RBAC por tres roles, bloqueo ante cuentas inactivas o tokens ausentes y bitácora `logs_auditoria` con comparación de valores.
2. **Catálogo Técnico, Sucursales, Ubicaciones y Proveedores (`RF02`, `RF06`):** 43 componentes electrónicos con atributos técnicos, costos/precios decimales, 3 sucursales operativas, estanterías detalladas, directorio referencial de proveedores (`/proveedores`), generación SVG de etiquetas **Code 128B** individual y en lote (`/catalogo`).
3. **Motor Transaccional ACID y Transferencias por Estados (`RF04`, `RF05`, `H8`):** entradas (vinculables a proveedor), salidas por venta/deterioro/uso interno con control de sobregiro `SELECT ... FOR UPDATE`, modo escáner `F2`, traslados atómicos directos, flujo multi-etapa `Pendiente → En tránsito → Recibida` e historial filtrable con Kardex cronológico.
4. **Consultas Multi-Sucursal, Reportes Analíticos y Exportación (`RF03`, `RF07`):** buscador multicriterio con matriz por sede y modo escáner, alertas priorizadas de stock mínimo, Dashboard gerencial (`valorización S/ 35 921.30`, `Salud de Inventario 96.1 %`), **Modelo ABC valorizado global con Curva de Pareto SVG** y exportación real **CSV UTF-8 BOM y PDF**.
5. **Comunicación Interna entre Roles (Incremento):** mensajería por hilos con categorías, prioridades, estados, contador en barra lateral y atajo contextual **`Coordinar`** desde Stock y Alertas.

Como limitación documentada de implementación (sin impacto funcional para el usuario), las tablas `ajustes_inventario` y `detalles_ajuste` existen en el esquema relacional de 31 tablas, canalizándose operativamente las bajas por deterioro o uso interno a través de `POST /api/movements/exit` con asiento `Ajuste Negativo` en `movimientos_kardex`.

### 4.2. Pruebas finales del software (`P01` – `P19`)

Las pruebas finales integradas se ejecutaron mediante **PHPUnit 12.5** sobre MySQL 8.4 (`proyecto_db_testing`), análisis estático (**Laravel Pint**, **Oxlint**, **ESLint**), **Postman / Newman** (colección de 12 carpetas / 79 solicitudes HTTP sobre `http://127.0.0.1:8000`) y **GitHub Actions CI/CD** sobre la rama `main`:

| ID | Requisito / Funcionalidad | Prueba Realizada | Resultado Esperado | Resultado Obtenido | Estado |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **P01** | `RF01`, `RNF02` · Autenticación Sanctum y RBAC | `AuthFeatureTest` (5 casos: login, `401`, `403` inactivo, `/me` + `/logout`, RBAC) y Newman `01`. | Token Sanctum válido, revocación y `401`/`403` estrictos. | **5/5 PHPUnit aprobadas** y rutas sin token/permiso bloqueadas en SPA (`/sin-acceso`). | **Cumple** |
| **P02** | `RF08`, `RNF02` · Usuarios y auditoría | `UserAuditFeatureTest` (5 casos) y Newman `06`. | CRUD exclusivo `admin`, registro en `logs_auditoria` y sin auto-desactivación. | **5/5 PHPUnit aprobadas**; auditoría verifica actor, acción y valores. | **Cumple** |
| **P03** | `RF06` · Sucursales y ubicaciones | `BranchLocationFeatureTest` (3 casos) y Newman `03`. | CRUD `admin`/`almacen` y bloqueo `409` si existe stock. | **3/3 PHPUnit aprobadas**; integridad referencial preservada. | **Cumple** |
| **P04** | `RF02` · Catálogo técnico | `CatalogFeatureTest` (4 casos) y Newman `02`. | CRUD técnico, decimales, JSON y rechazo `403` a `ventas`. | **4/4 PHPUnit aprobadas**; catálogo carga 43 componentes sin truncar. | **Cumple** |
| **P05** | `RF04`, `RNF03` · Entradas y salidas ACID | `MovementTransactionFeatureTest` (3 casos entrada/salida) y Newman `04`. | Incremento/descuento atómico, Kardex y `409` ante sobregiro. | **3/3 PHPUnit aprobadas**; sobregiro abortado sin alterar saldos. | **Cumple** |
| **P06** | `RF05`, `RNF03` · Traslados atómicos | `MovementTransactionFeatureTest::test_traslado_entre_sucursales...`. | Descuento en origen e incremento en destino atómicos + doble Kardex. | **Aprobada**; saldos y Kardex consistentes entre sedes. | **Cumple** |
| **P07** | `RNF03` · Concurrencia paralela (`FOR UPDATE`) | `StockConcurrencyFeatureTest` (2 procesos PHP simultáneos pidiendo 6 u. sobre stock 10). | Una salida procesa (saldo `4`) y la otra retorna `409 Conflict`. | **Aprobada** (`4 assertions`); bloqueo pesimista evita stock negativo. | **Cumple** |
| **P08** | `RF03`, `RNF01` · Buscador y disponibilidad | `ReportsFeatureTest` (`search`, `availability`, `by-branch`) y Newman `04`. | Respuesta precisa en `< 2.0 s` sin falsos positivos entre sedes. | **Aprobadas**; promedio general API Newman **745 ms** (mín. `140 ms`). | **Cumple** |
| **P09** | `RF07` · Dashboard y alertas de stock mínimo | `ReportsFeatureTest` (exclusión sedes inactivas, déficit y severidad). | Valorización de sedes activas y alertas críticas (`stock = 0`) primero. | **Aprobadas**; valorización real verificada en UI (`S/ 35 921.30`). | **Cumple** |
| **P10** | `RF04`, `RF07` · Kardex y rotación base | `ReportsFeatureTest` (`date_to` inclusivo y traslados sin duplicar). | Kardex completo hasta `23:59:59` y rotación consolidada exacta. | **Aprobadas**; filtros parciales y agregación global consistentes. | **Cumple** |
| **P11** | `RNF04`, `RNF05` · Calidad estática y build SPA | `Frontend CI` (`run 49162266949`): `Oxlint` + `ESLint` + `Vite build`. | 0 errores/advertencias de lint y empaquetado `dist/` exitoso. | **PASS en 23 s** (`0` errores Oxlint/ESLint, **126 módulos** compilados). | **Cumple** |
| **P12** | `RNF01`–`RNF05` · Despliegue Docker + Nginx | `Infra CI` (`run 47712724216`) + prueba en `compose.prod.yaml` (`:8080`). | `nginx -t` PASS, `APP_DEBUG=false`, cabeceras de seguridad activas. | **PASS**; `GET /` y `/up` HTTP `200` con `X-Frame-Options` y sin `X-Powered-By`. | **Cumple** |
| **P13** | `RF05`, `RNF03` · Transferencias por estados (`H8`) | `TransferWorkflowFeatureTest` (3 casos) y Newman `08`. | Estados `Pendiente → En tránsito → Recibida Completa/Parcial`, `Cancelada` y `403` `ventas`. | **3/3 PHPUnit y 9/9 Newman aprobadas**; diferencias de recepción calculadas. | **Cumple** |
| **P14** | Incremento · Comunicación Interna | `CommunicationFeatureTest` (3 casos) y Newman `09`. | Hilos por rol, visibilidad estricta, resumen (`5` llaves) y cambio de estado. | **3/3 PHPUnit y 6/6 Newman aprobadas**; badge en barra lateral activo. | **Cumple** |
| **P15** | `RF02` · Etiquetas Code 128B (`H10`) | Verificación ISO/IEC 15417 (`code128.js`: 107 patrones + mod 103) y vista catálogo. | Generación SVG determinística e impresión desde `/catalogo`. | **Aprobada**; modal verificado visualmente con código de barras `CIR-LM358`. | **Cumple** |
| **P16** | `RF07` · Modelo ABC valorizado y KPIs salud | `Sprint3EnhancementsFeatureTest` (ABC valorizado sin sesgo de paginación + salud). | Consistencia global de `rank` y `abc_class` al paginar; `stock_health_rate` y desgloses. | **Aprobadas** y **Curva de Pareto SVG** renderizada en `/reportes/rotacion`. | **Cumple** |
| **P17** | `RF07`, `RF03` · Exportación CSV y PDF | `Sprint3EnhancementsFeatureTest::test_exportaciones_csv...` y Newman `10`. | BOM UTF-8, saneamiento anti-fórmulas (`'=SUM...`), `403` `ventas` en Kardex/ABC y PDF. | **Aprobada**; 4 rutas `/api/reports/export/*` verificadas en PHPUnit y Newman. | **Cumple** |
| **P18** | `RF02`–`RF04` · Modo escáner `F2` y lote Code 128 | Verificación estática (`Vite 126 módulos`) y flujo interactivo en Buscador, Entradas y Lote. | Captura instantánea SKU/barras + `Enter` y planilla multipágina Code 128. | **Aprobada**; búsqueda/selección e impresión en lote integradas en UI. | **Cumple** |
| **P19** | `RF04`, Inc. · Proveedores y atajo `Coordinar` | `Sprint3EnhancementsFeatureTest::test_crud_proveedores...` y Newman `10`. | Lectura todos, escritura `admin/almacen`, baja lógica con historial, vínculo `supplier_id`. | **Aprobada** en PHPUnit, Newman (`14/14` en carpeta `10`) y navegación contextual SPA. | **Cumple** |

#### Resumen de Ejecuciones Finales Verificadas
- **Backend CI (`main`, [`49699932197`](https://github.com/wdominic6/inventario-electronico-backend/actions/runs/49699932197)):** **PASS (45 s)** — **48 pruebas aprobadas (2 133 aserciones)** sobre MySQL 8.4 + **Laravel Pint PASS (168 archivos)**.
- **Postman / Newman (`backend/postman/evidencias/postman-newman.log`):** **79 / 79 solicitudes HTTP** y **158 / 158 scripts funcionales aprobados** (promedio `745 ms`, mín. `140 ms`; 5 picos iniciales de lectura en frío sobre el bind-mount Windows NTFS de desarrollo en `compose.yaml` no afectan la validez funcional ni el cumplimiento regular `< 2.0 s`).
- **Frontend CI (`main`, [`49162266949`](https://github.com/wdominic6/inventario-electronico-frontend/actions/runs/49162266949)):** **PASS (23 s)** — `Oxlint` (`0` errores) + `ESLint` (`0` errores) + `vite build` (**126 módulos**).
- **Infra CI (`main`, [`47712724216`](https://github.com/wdominic6/inventario-electronico-infra/actions/runs/47712724216)):** **PASS (10 s)** — Validación de `compose.yaml`, `compose.prod.yaml` y configuraciones Nginx (`nginx -t`).

### 4.3. Validación del producto

Durante el Sprint 3 se ejecutó la validación operativa en campo el **08/12/2026** aplicando el instrumento estructurado [INSTRUMENTO_VALIDACION_TIENDAS.md](./INSTRUMENTO_VALIDACION_TIENDAS.md) mediante demostraciones en vivo a dos establecimientos reales del sector en Puno (`n = 2`):

1. **Establecimiento #1 (Puno, Jr. Ilo):** comercio eléctrico/ferretería (`< 200 SKUs`, operación manual en cuaderno, operador integral). Evidencia: [ENTREVISTA_01_VALIDACION_TIENDA.md](./ENTREVISTA_01_VALIDACION_TIENDA.md).
2. **Establecimiento #2 (*Universal* — Puno, Jr. Lampa):** tienda especializada en componentes electrónicos (`> 1 000 SKUs`, sistema local y código de barras en el 100 % de productos). Evidencia: [ENTREVISTA_02_VALIDACION_TIENDA.md](./ENTREVISTA_02_VALIDACION_TIENDA.md).

#### Resultados cuantitativos de aceptación (Escala Likert 1–5)

| Cód. | Criterio Evaluado | Est. #1 | Est. #2 (*Universal*) | Promedio |
| :---: | :--- | :---: | :---: | :---: |
| **V1** | Interfaz web clara, intuitiva y adecuada para mostrador/almacén (`RNF04`). | 4 | 4 | **4.00** |
| **V2** | Parámetros técnicos (`voltaje`, `encapsulado`, `tolerancia`) y ubicación reducen errores (`RF02`). | 5 | 4 | **4.50** |
| **V3** | Búsqueda multicriterio y matriz por sucursal agilizan atención (`RF03`, `RNF01`). | 5 | 4 | **4.50** |
| **V4** | Registro de entradas, salidas y transferencias mejora trazabilidad (`RF04`, `RF05`). | 4 | 5 | **4.50** |
| **V5** | Alertas de stock mínimo y rotación apoyan la planificación de compras (`RF07`). | 4 | 4 | **4.00** |
| **V6** | Comunicación interna entre roles evita descoordinaciones *(Incremento)*. | 5 * | 5 | **5.00** |
| **V7** | Generación de etiquetas con código de barras aporta orden en almacén (`H10`). | 4 | 5 | **4.50** |
| **V8** | En general, la solución cubre las necesidades logísticas prioritarias de una pyme electrónica. | 4 | 4 | **4.00** |
| | **Promedio Global de Validación (`n = 2`)** | **4.38** | **4.38** | **4.38 / 5.00 (87.5 %)** |

*\*Nota metodológica: el entrevistado #1 asignó `6` a `V6` para enfatizar su utilidad; conforme al rango 1–5 fue normalizado al máximo (`5`).*

#### Mejoras implementadas a partir de la validación y antecedentes
Las entrevistas arrojaron cuatro mejoras accionables ejecutadas íntegramente en el **Sprint 3**: **(1)** exportación real de reportes en **CSV/Excel y PDF** (consenso `100 %` en ítem `P7`), **(2)** **Modo Escáner USB/HID e impresión de etiquetas Code 128 en lote** ante el uso de barras en el `100 %` de SKUs en *Universal* (aplicando Part-DB, s. f.), **(3)** evolución hacia el **Modelo ABC valorizado global en servidor con Curva de Pareto SVG** e Índice de Salud (aplicando Lima Camizan, 2024 y Chávez Palomino, 2024), y **(4)** exposición de un **Directorio referencial de proveedores** más atajo **`Coordinar`** hacia Comunicación Interna (`P8`–`P9`).

### 4.4. Cumplimiento de requisitos y objetivos (Matriz de Trazabilidad)

| Objetivo Específico | Requisito(s) | Sprint | Funcionalidad / Módulo Implementado | Prueba(s) | Resultado |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **OE1.** Levantar y especificar necesidades mediante HU, UML y validación de campo. | `RF01`–`RF08`, `RNF01`–`RNF05` | 1–3 | Especificación de requisitos, Product Backlog (`HU-01`–`HU-19`), Casos de Uso (`UC01`–`UC14`) y entrevistas `n=2`. | Revisión cruzada + validación campo + `P01`–`P19` | **Cumplido (100 %)** |
| **OE2.** Formular arquitectura web API REST y DER modular escalable. | `RNF05`, `RNF02`, `RF06` | 1–3 | Arquitectura Laravel 13 + Vue 3.5 + Docker/Nginx y **DER v2** normalizado de **31 tablas** en MySQL 8.4 InnoDB. | `P03`, `P11`, `P12` | **Cumplido (100 %)** |
| **OE3.** Codificar e integrar catálogo técnico, motor ACID, consultas y analítica. | `RF01`–`RF08`, Inc. | 1–3 | Seguridad Sanctum/RBAC, catálogo Code 128B individual/lote, proveedores, movimientos `FOR UPDATE`, transferencias `H8`, buscador/escáner, Dashboard/ABC Pareto, exportación CSV/PDF y Comunicación Interna. | `P01`–`P06`, `P08`–`P10`, `P13`–`P19` | **Cumplido (100 %)** |
| **OE4.** Ejecutar pruebas técnicas (endpoints y concurrencia) y validación operativa. | `RNF01`–`RNF04` | 2–3 | PHPUnit 12 (**48 pruebas, 2 133 aserciones**), `FOR UPDATE` paralelo, Pint (**168 archivos**), Newman (**79 requests**), Oxlint/ESLint/Vite (**126 módulos**) e Infra CI. | `P01`–`P19` | **Cumplido (100 %)** |

**Balance final:** `8 / 8` Requisitos Funcionales cumplidos (**100 %**), `5 / 5` Requisitos No Funcionales cumplidos (**100 %**), `19 / 19` Historias de Usuario completadas (**100 %**) y `4 / 4` Objetivos Específicos alcanzados.

### 4.5. Comparación entre lo planificado y lo ejecutado

| Aspecto | Planificado (Semana 3 y Revisiones) | Ejecutado Realmente | Cambio y Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Alcance** | Control logístico interno sin e-commerce, SUNAT ni reservas bloqueantes; exportaciones CSV/PDF dejadas como planificación futura y proveedores sin interfaz propia. | Módulos base completos + **Comunicación Interna**, **Transferencias `H8`**, **Code 128B (individual y lote)**, **Exportación CSV/PDF real**, **ABC valorizado + Pareto**, **Modo escáner `F2`** y **Directorio referencial de proveedores**. | Las mejoras se integraron en los Sprints 2 y 3 sin romper exclusiones (sin OC formales ni reservas bloqueantes) como respuesta directa a la validación en campo (`P6`–`P9`) y antecedentes. |
| **Funcionalidades** | 8 RF base y actualización en tiempo real sin especificar mecanismo de mensajería ni flujo multi-etapa detallado en código. | Flujo de estados en `transferencias`, hilos por rol en `mensajes_internos`, cálculo ABC en servidor y refresco inmediato vía API REST. | Se resolvió la coordinación entre mostrador y almacén con Comunicación Interna y se garantizó precisión financiera mediante servidor Laravel. |
| **Tecnologías** | Plan inicial citó PostgreSQL, Postman único y herramientas visuales (StarUML/Lucidchart); luego actualizado a Laravel 13, Sanctum 4.0, Vue 3.5 y MySQL 8.4. | **PHP 8.4 / Laravel 13 / Sanctum 4.0**, **MySQL 8.4 LTS (InnoDB)**, **Vue 3.5 / Pinia 4 / Vue Router 5 / Vite 8**, **Docker Compose + Nginx**, **PHPUnit 12 / Pint / Newman / Oxlint / ESLint**, **PlantUML / DBML**. | MySQL 8.4 simplificó la pila Docker garantizando `FOR UPDATE`; Sanctum evitó sobrecarga JWT; PlantUML/DBML aseguraron trazabilidad versionada en Git. |
| **Sprints / Cronograma** | 4 Sprints iniciales (`Semanas 4–17`), reordenado posteriormente en **3 Sprints** sincronizados con los hitos (`Sem. 8, 13, 17`). | Ejecución efectiva en **3 Sprints** (`Sprint 1`: Sem. 4–10; `Sprint 2`: Sem. 11–14; `Sprint 3`: Sem. 15–17) culminando en Semana 17. | La reorganización a 3 Sprints permitió absorber la salida de un integrante y alinear construcción, estabilización y validación en tiendas reales. |
| **Responsabilidades** | Equipo inicial de 4 integrantes (incluyendo a Quispe Huaman Franklin Victor en requisitos, ventas y reportes). | Equipo activo de **3 integrantes**; William asumió ventas, reportes y estabilización frontend junto al backend transaccional; Anthony lideró BD/QA/DER y Carlos UI base e instrumento inicial. | Reasignación documentada en repositorios y trazabilidad sin pérdida de funcionalidades ni de calidad técnica. |

### 4.6. Limitaciones y mejoras pendientes

1. **Tablas `ajustes_inventario` y `detalles_ajuste`:** aunque existen en el esquema relacional de 31 tablas con integridad `CHECK`, los ajustes negativos por deterioro o uso interno operan vía `POST /api/movements/exit`; en una versión posterior puede habilitarse un módulo independiente de toma de inventario físico (conteo cíclico con ajustes positivos y negativos).
2. **Impresión térmica directa (`ESC/POS` / `ZPL`):** actualmente la impresión de planillas Code 128 y reportes PDF utiliza el motor de impresión estándar del navegador (`window.print()`); futuras iteraciones pueden incorporar plantillas térmicas dedicadas (`50×25 mm`).
3. **Notificaciones *push* en tiempo real:** el contador de mensajes pendientes y métricas se actualizan al navegar o refrescar vía API REST; la incorporación opcional de *Laravel Reverb* (WebSockets) permitiría alertas instantáneas sin recarga.
4. **Métricas de rendimiento bajo bind-mount Windows en desarrollo:** las 5 alertas de latencia inicial (`> 2.0 s`) observadas en Newman sobre `compose.yaml` provienen de la lectura en frío de archivos PHP a través del sistema de archivos NTFS/WSL2; en entornos productivos Linux nativos o contenedores basados en imagen (`compose.prod.yaml`), el rendimiento es consistentemente sub-segundo.

---

## CONCLUSIONES

1. **Cumplimiento de objetivos y alcance (`100 %`):** se desarrolló e integró íntegramente el *Sistema Web de Gestión Logística e Inventario de Productos Electrónicos* sobre Laravel 13, Sanctum 4.0, Vue.js 3.5 y MySQL 8.4 LTS, alcanzando las **19 historias de usuario**, los **8 requisitos funcionales**, los **5 requisitos no funcionales** y la trazabilidad completa de requisitos hasta pruebas.
2. **Confiabilidad transaccional y seguridad verificadas:** el uso de transacciones ACID con bloqueo pesimista `SELECT ... FOR UPDATE`, ordenamiento determinista de ítems y control de acceso RBAC en servidor y SPA quedó demostrado mediante **48 pruebas PHPUnit aprobadas (2 133 aserciones)**, incluyendo la ejecución paralela real contra sobregiros (`409 Conflict`), y **79 solicitudes funcionales aprobadas en Postman/Newman**.
3. **Aplicación efectiva del desarrollo iterativo Scrum y los antecedentes:** la organización en tres Sprints permitió estabilizar doce defectos de integración en el Sprint 2, incorporar el incremento de Comunicación Interna y aplicar directamente en el Sprint 3 el Modelo ABC valorizado con Curva de Pareto (Lima Camizan, 2024), el ciclo de barras y escáner (Part-DB, s. f.) y los KPIs de salud de inventario (Chávez Palomino, 2024).
4. **Pertinencia validada en el entorno real:** la demostración guiada ante comercios de Puno (`n = 2`) alcanzó una aceptación global de **4.38 / 5.00 (87.5 %)**, destacando la Comunicación Interna (`5.00/5.00`) y confirmando la utilidad práctica de las exportaciones CSV/PDF y el soporte para lectores de código de barras.

## RECOMENDACIONES

1. **Despliegue productivo sobre contenedores Linux nativos:** utilizar el perfil endurecido `infra/compose.prod.yaml` (`APP_ENV=production`, `APP_DEBUG=false`, Nginx sirviendo `frontend/dist` compilado y MySQL en red interna privada) en servidor Linux para garantizar latencias homogéneas inferiores a `500 ms` y evitar el sobrecosto del bind-mount de desarrollo.
2. **Implementar respaldos automatizados y rotación de bitácora:** programar copias diarias mediante `mysqldump` sobre `proyecto_db` y políticas de retención periódica para `logs_auditoria` y `movimientos_kardex`.
3. **Evolución futura controlada:** evaluar la adición de WebSockets con *Laravel Reverb* para notificaciones inmediatas de Comunicación Interna y habilitar un submódulo de conteo físico cíclico sobre las tablas `ajustes_inventario` y `detalles_ajuste` ya normalizadas en el `DER v2`.

---

## REFERENCIAS BIBLIOGRÁFICAS

Chávez Palomino, A. M. (2024). *Implementación de un sistema web y el control de inventario para una empresa de Lima, 2023* [Tesis de pregrado, Universidad Nacional del Callao]. Repositorio Institucional UNAC. https://repositorio.unac.edu.pe/item/e4f4788f-52d1-4fb7-9e17-1c0c11accd50

Lima Camizan, J. W. (2024). *Sistema web basado en el modelo ABC, para el control de inventarios en la empresa Negocios Prieto Company S.A.C.* [Tesis de licenciatura, Universidad Católica Santo Toribio de Mogrovejo]. Repositorio de Tesis USAT. https://hdl.handle.net/20.500.12423/8419

Lugmaña Llumiquinga, M. J. (2025). *Desarrollo de un sistema responsivo para gestionar pedidos e inventario de componentes electrónicos mediante tecnologías web* [Tesis de grado, Universidad Técnica Particular de Loja]. Repositorio Institucional UTPL. https://dspace.utpl.edu.ec/handle/29.500.19856/72783

Part-DB. (s. f.). *Part-DB-server: Open source inventory management system for your electronic components* [Software]. GitHub. https://github.com/Part-DB/Part-DB-server

---

## ANEXOS

- **Anexo A — Product Backlog Final, Matriz de Trazabilidad y Pruebas `P01`–`P19`:** [PRODUCT_BACKLOG_TRAZABILIDAD_Y_PRUEBAS.md](./PRODUCT_BACKLOG_TRAZABILIDAD_Y_PRUEBAS.md)
- **Anexo B — Informe Detallado de Construcción y Verificación (Sprint 2):** [INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md](./INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md)
- **Anexo C — Validación Operativa en Campo (Instrumento, Tabulación y Entrevistas):** [INSTRUMENTO_VALIDACION_TIENDAS.md](./INSTRUMENTO_VALIDACION_TIENDAS.md), [ENTREVISTA_01_VALIDACION_TIENDA.md](./ENTREVISTA_01_VALIDACION_TIENDA.md), [ENTREVISTA_02_VALIDACION_TIENDA.md](./ENTREVISTA_02_VALIDACION_TIENDA.md) y [VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md](./VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md)
- **Anexo D — Diagramas UML y Modelo de Datos (`DER v2`):** [docs/uml/](../uml/DER_v2_Logistica_Inventario.md) (fuentes PlantUML `.puml` y renders `.png`/`.svg`)
- **Anexo E — Capturas del Sistema Final Integrado:** [docs/prototipos/README.md](../prototipos/README.md)
- **Anexo F — Manual de Usuario por Rol:** [MANUAL_DE_USUARIO_GRUPO6.md](./MANUAL_DE_USUARIO_GRUPO6.md)
- **Anexo G — Guion de Diapositivas y Exposición Final:** [DIAPOSITIVAS_Y_GUION_EXPOSICION_GRUPO6.md](./DIAPOSITIVAS_Y_GUION_EXPOSICION_GRUPO6.md)
- **Anexo H — Repositorios de Código Fuente y Evidencias QA (GitHub):**
  - Backend API REST: https://github.com/wdominic6/inventario-electronico-backend
  - Frontend SPA: https://github.com/wdominic6/inventario-electronico-frontend
  - Infraestructura Docker/Nginx: https://github.com/wdominic6/inventario-electronico-infra
  - Documentación Técnica: https://github.com/wdominic6/inventario-electronico-docs
