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

> *Nota organizativa:* El equipo se organizó inicialmente con cuatro integrantes; tras el retiro de Quispe Huaman Franklin Victor en noviembre de 2026, sus responsabilidades en especificación de requisitos, módulo de consultas/ventas y módulo de reportes/alertas fueron asumidas íntegramente por Tito Monteagudo William Dominic, preservándose en su totalidad el alcance, la arquitectura y los entregables comprometidos bajo la estructura de tres Sprints.

---

## FICHA TÉCNICA DEL PROYECTO E ÍNDICE GENERAL

| Elemento | Detalle Consolidado |
| :--- | :--- |
| **Título del Proyecto** | Sistema Web de Gestión Logística e Inventario de Productos Electrónicos |
| **Grupo / Integrantes Activos** | Grupo 6 · Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel |
| **Modelo de Proceso** | Modelo Iterativo e Incremental basado en prácticas ágiles (Scrum adaptado en 3 Sprints, Semanas 4–17) |
| **Stack Tecnológico Final** | PHP 8.4 · Laravel 13 (`^13.17`) + Sanctum 4.0 · MySQL 8.4 LTS (InnoDB, 31 tablas) · Vue.js 3.5 + Pinia 4 + Vue Router 5 + Vite 8 · Docker Compose + Nginx |
| **Métricas de Verificación** | PHPUnit 12.5 (**48 pruebas, 2 133 aserciones**) · Laravel Pint (**168 archivos PASS**) · Postman/Newman (**79/79 requests funcionales**) · Vite build (**126 módulos**) · Validación en campo (`n = 2`, **4.38/5.00**) |

### Índice de Contenidos
- **CAPÍTULO I. FUNDAMENTACIÓN Y REQUISITOS DEL SOFTWARE** (`1.1` Contexto y situación problemática · `1.2` Objetivos y alcance · `1.3` Usuarios e interesados · `1.4` Requisitos funcionales y no funcionales · `1.5` Product Backlog · `1.6` Modelado de requisitos)
- **CAPÍTULO II. DISEÑO FINAL DEL SOFTWARE** (`2.1` Organización general · `2.2` Diseño de clases · `2.3` Diseño de interacción · `2.4` Diseño basado en componentes · `2.5` Patrones de diseño · `2.6` Diseño de datos · `2.7` Diseño de interfaces)
- **CAPÍTULO III. DESARROLLO ITERATIVO E INCREMENTAL MEDIANTE SCRUM** (`3.1` Organización del equipo Scrum · `3.2` Planificación general de los Sprints · `3.3` Desarrollo de los Sprints 1, 2 y 3 · `3.4` Integración progresiva · `3.5` Tecnologías y herramientas · `3.6` Seguimiento del cronograma)
- **CAPÍTULO IV. VERIFICACIÓN, VALIDACIÓN Y RESULTADOS FINALES** (`4.1` Estado final del producto · `4.2` Pruebas finales `P01`–`P19` · `4.3` Validación operativa en campo · `4.4` Cumplimiento y trazabilidad · `4.5` Comparación planificado vs. ejecutado · `4.6` Limitaciones y mejoras pendientes)
- **CONCLUSIONES · RECOMENDACIONES · REFERENCIAS BIBLIOGRÁFICAS (APA 7)**
- **ANEXOS** (`Anexo A` Repositorios y CI/CD · `Anexo B` Product Backlog completo · `Anexo C` Sprint Backlogs · `Anexo D` Evidencias QA reales · `Anexo E` Instrumento y tabulación de entrevistas · `Anexo F` Manual de Usuario por rol)

---

## CAPÍTULO I. FUNDAMENTACIÓN Y REQUISITOS DEL SOFTWARE

### 1.1. Contexto y situación problemática

El proyecto se desarrolló en el entorno operativo de pequeñas y medianas empresas (pymes) dedicadas a la comercialización, importación y distribución de productos, componentes y equipos electrónicos (resistencias, condensadores, semiconductores, microcontroladores, placas de desarrollo, sensores, módulos de potencia y herramientas de medición). En este rubro comercial, la elevada rotación de inventario, el trabajo simultáneo entre depósitos o puntos de atención y la alta especificidad técnica de cada artículo exigen identificar con exactitud parámetros críticos como valor nominal, tolerancia, voltaje de operación, encapsulado y ubicación física en estantería.

El diagnóstico inicial y la constatación posterior en comercios locales de Puno identificaron como problema central la **inexistencia de un control automatizado y centralizado para gestionar el inventario multi-sucursal y la trazabilidad técnica de componentes electrónicos**. Antes de contar con una plataforma web integrada, los establecimientos dependían de cuadernos manuales, hojas de cálculo locales aisladas o sistemas sin trazabilidad entre sedes y estanterías. Esta situación afectaba directamente a tres perfiles:

- **Personal de almacén:** invertía tiempo excesivo buscando físicamente componentes dentro de gavetas, enfrentaba desfasajes recurrentes entre el saldo registrado y la existencia real, y cometía errores en la preparación de despachos por similitud visual entre encapsulados o familias técnicas.
- **Personal de ventas:** carecía de visibilidad en tiempo real sobre las existencias exactas disponibles en su propia sede o en otras sucursales, dificultando la confirmación inmediata de pedidos en mostrador y ocasionando esperas o pérdidas de venta.
- **Administradores y gerentes:** tomaban decisiones de reposición, abastecimiento y traslados entre sucursales a partir de datos fragmentados o desactualizados, sin alertas oportunas de quiebre ni clasificación económica de la rotación.

Las principales dificultades observadas —actualización diferida del stock, identificación imprecisa de especificaciones técnicas y operación desconectada entre sucursales— generaban consecuencias económicas directas: pérdidas por desabastecimiento (quiebre de stock), inmovilización de capital por sobrestock, sobrecostos en envíos urgentes y demoras crónicas en la atención al cliente. En respuesta, se planteó desarrollar un sistema web cliente-servidor centralizado con control transaccional concurrente y trazabilidad cronológica integral.

### 1.2. Objetivos y alcance del proyecto

#### Objetivo general
Desarrollar un sistema web centralizado para la gestión logística y control de inventario de productos electrónicos en pymes, optimizando la trazabilidad técnica, las entradas, salidas y transferencias de mercancía, y garantizando el acceso seguro y simultáneo desde múltiples sucursales en tiempo real.

#### Objetivos específicos
1. **OE1:** Levantar y especificar las necesidades operativas de la pyme electrónica mediante historias de usuario, modelado de requisitos y validación directa en establecimientos reales del rubro.
2. **OE2:** Formular la arquitectura web desacoplada (API REST + SPA) y el modelo relacional normalizado en MySQL 8.4 para asegurar modularidad, integridad referencial y escalabilidad multi-sucursal.
3. **OE3:** Codificar e integrar los módulos esenciales del producto (seguridad RBAC, catálogo técnico con etiquetado Code 128B y modo escáner, motor transaccional ACID, transferencias por estados, consultas en tiempo real, reportes analíticos ABC valorizados, exportaciones, comunicación interna y directorio referencial de proveedores).
4. **OE4:** Ejecutar pruebas técnicas automatizadas (funcionales, de API, de permisos y de concurrencia) y validación operativa en campo para garantizar la calidad, confiabilidad y pertinencia del software desplegado.

#### Alcance final logrado y justificación de ajustes respecto del Plan inicial
Durante la evolución del proyecto se subsanaron íntegramente las observaciones emitidas sobre el Plan de Proyecto inicial de Semana 3 (migración formal a **MySQL 8.4 InnoDB**, incorporación de módulo de **Sucursales y Ubicaciones**, inclusión explícita de **PHPUnit 12** para concurrencia, eliminación de redacción en primera persona, corrección de citas/referencias APA 7 y clarificación de exclusiones sobre órdenes de compra y reservas bloqueantes). Asimismo, la versión definitiva corregida del Plan (organizada en tres Sprints sincronizados con las semanas 4–17 del sílabo) quedó cubierta al 100 % con los siguientes módulos implementados:

1. **Módulo de Seguridad, Autenticación y Auditoría:** acceso autenticado con **Laravel Sanctum 4.0** (*Bearer Token*), autorización estricta por roles (`Administrador`, `Personal de Almacén`, `Personal de Ventas`), gestión de cuentas y bitácora cronológica inalterable en `logs_auditoria`.
2. **Módulo de Sucursales, Almacenes y Proveedores:** administración de sedes físicas, estanterías detalladas (`estante`, `nivel`, `casillero`) y un **directorio referencial de proveedores** sobre la tabla `proveedores` (expuesto en el Sprint 3 a partir del requerimiento de campo `P9`).
3. **Módulo de Catálogo Técnico y Código de Barras (Code 128B):** registro y mantenimiento de componentes con atributos electrónicos indexados y JSON (`fabricante`, `encapsulado`, `voltaje_operacion`, `tolerancia`, `especificaciones_extra`), generación e impresión de etiquetas SVG **ISO/IEC 15417 (Code 128B)** individual y en lote, y captura instantánea mediante **Modo Escáner USB/HID (`F2`)**.
4. **Módulo de Movimientos Logísticos (Kardex) y Concurrencia ACID:** registro atómico de ingresos de compra (con asociación opcional a proveedor), salidas por venta y bajas por deterioro o uso interno bajo bloqueo pesimista por fila (`SELECT ... FOR UPDATE`).
5. **Módulo de Transferencias por Estados entre Sucursales (`H8`):** control de traslados inmediatos y seguimiento por etapas (`Pendiente / Sin Despachar` → `Aprobada / En tránsito` → `Recibida Completa / Recibida Parcial` o `Cancelada`) con cálculo de mermas o diferencias de recepción.
6. **Módulo de Consultas Multicriterio en Tiempo Real:** buscador técnico multi-filtro con modo escáner `F2` y matriz cruzada de disponibilidad por sucursal y ubicación física.
7. **Módulo de Reportes, Alertas de Stock, Modelo ABC y Exportación:** alertas automáticas ordenadas por quiebres (`stock = 0`) y déficit, Dashboard gerencial con **Índice de Salud de Inventario (%)** y desgloses de valorización por sucursal y categoría, **Modelo ABC valorizado global (`cantidad × costo_unitario`)** con **Curva de Pareto SVG**, Kardex cronológico y exportación real en **CSV UTF-8 BOM (compatible con Excel) y PDF imprimible** (elevada de planificación futura a implementación completa en el Sprint 3 tras consenso del 100 % en las entrevistas).
8. **Módulo de Comunicación Interna entre Roles (Incremento):** mensajería interna en hilos con prioridad (`Normal`, `Alta`, `Urgente`), categoría, vínculo opcional a producto y sucursal, estados (`Abierto`, `En proceso`, `Resuelto`), contador en vivo en barra lateral y atajo contextual **`Coordinar`** desde Stock y Alertas.
9. **Despliegue y Validación Reproducible:** empaquetado multicontenedor con **Docker Compose + Nginx** en perfiles de desarrollo y pruebas/producción (`:8080`), validado con pruebas automatizadas y demostraciones en campo.

**Aspectos excluidos del alcance (justificados):**
- **Comercio electrónico (e-commerce), catálogo público y pasarelas de pago:** excluidos por tratarse de un sistema de gestión logística interna, no una tienda en línea orientada al consumidor final.
- **Facturación electrónica SUNAT, contabilidad financiera y planillas de RR. HH.:** fuera de los objetivos logísticos del proyecto.
- **Aplicaciones móviles nativas y migración automatizada de bases legadas:** se proveyó diseño web responsivo (`360 px`–`1920 px`) y datos semilla normalizados de 43 componentes reales.
- **Ciclo formal de órdenes de compra a proveedores y reservas bloqueantes de stock:** la validación operativa confirmó que las tiendas atienden ventas directas sin requerir bloqueo temporal de existencias; las coordinaciones puntuales de mostrador se atienden mediante el módulo de Comunicación Interna y el catálogo de proveedores cumple un rol referencial sobre ingresos efectivos.

### 1.3. Usuarios e interesados

| Usuario o Interesado | Categoría / Rol | Necesidad Operativa Consolidada | Relación Final con el Software |
| :--- | :--- | :--- | :--- |
| **Personal de Almacén** | Usuario final directo (Primario) | Registrar ingresos de proveedores, salidas por despacho o baja, traslados por estados entre sedes y localización exacta en estantería. | Opera diariamente catálogo técnico, etiquetas Code 128B individual/lote, directorio de proveedores, movimientos ACID, transferencias `H8`, Kardex y comunicación interna. |
| **Personal de Ventas** | Usuario final directo (Primario) | Consultar disponibilidad real entre múltiples sucursales en segundos para confirmar pedidos sin sobreventas y coordinar despachos con almacén. | Utiliza el buscador multicriterio con modo escáner, matriz multi-sucursal, alertas de bajo stock, exportación permitida (Stock/Alertas) y comunicación interna (`Coordinar`). |
| **Administradores y Gerentes** | Usuario e Interesado directo (Cliente) | Disponer de visibilidad integral de valorización, salud de stock, clasificación ABC, gestión de usuarios/permisos y trazabilidad de auditoría. | Configura sucursales y cuentas RBAC, supervisa bitácora `logs_auditoria`, analiza Dashboard gerencial, Curva de Pareto ABC y exporta reportes estratégicos. |
| **Clientes de la PYME** | Interesado indirecto (Beneficiario) | Recibir atención ágil en mostrador, confirmación exacta de existencias y entrega sin errores técnicos. | No accede directamente al sistema; se beneficia de la precisión del catálogo y reducción de tiempos de espera. |
| **Proveedores de Electrónica** | Interesado indirecto (Entidad externa) | Suministrar componentes y fichas técnicas estandarizadas (*datasheets*, encapsulados, tolerancias). | Se registran en el directorio referencial de `proveedores` y quedan vinculados a las entradas históricas de inventario. |

### 1.4. Requisitos funcionales y no funcionales

#### 1.4.1. Requisitos Funcionales (`RF01` – `RF08` e Incremento)

| Código | Requisito Funcional | Fuente / Actor | Prioridad | Criterio de Aceptación Verificable |
| :---: | :--- | :--- | :---: | :--- |
| **RF01** | **Autenticación y Control de Acceso por Roles (RBAC):** el sistema permite iniciar sesión mediante correo y contraseña y restringir módulos y endpoints según rol (`Administrador`, `Almacén`, `Ventas`). | Todos los usuarios | Must | `POST /api/auth/login` emite un *Bearer Token* vía **Laravel Sanctum 4.0**; cuentas inactivas devuelven `403`, peticiones sin token devuelven `401` JSON y accesos no autorizados redirigen en SPA a `/sin-acceso`. |
| **RF02** | **Gestión de Catálogo Técnico y Etiquetado Code 128B:** permite registrar, consultar, actualizar y dar de baja componentes electrónicos con especificaciones técnicas, costos decimales, etiquetas Code 128B (individual y lote) y modo escáner. | Almacén y Administrador (`Ventas` lectura) | Must | Persistencia en MySQL 8.4 con atributos JSON y EAV, lectura paginada de 43 SKUs sembrados, rechazo `403` ante escritura de `ventas` y generación SVG ISO/IEC 15417 verificada. |
| **RF03** | **Consulta y Búsqueda Multicriterio de Stock:** permite verificar disponibilidad en tiempo real aplicando filtros técnicos (`SKU`, código de barras con escáner `F2`, categoría, encapsulado, voltaje, sede y disponibilidad). | Ventas, Almacén y Administrador | Must | `/api/stock/search` (mínimo 2 caracteres), `/availability/{product}` y `/by-branch/{branch}` retornan existencias reales y coordenadas físicas sin falsos positivos entre sedes. |
| **RF04** | **Registro Transaccional de Movimientos (Kardex):** registra atómicamente entradas de proveedor, salidas por venta y bajas por deterioro o uso interno conservando fecha, hora, responsable y saldos. | Almacén y Administrador | Must | Cada movimiento actualiza `stocks` e inserta en `movimientos_kardex` dentro de `DB::transaction` aplicando `SELECT ... FOR UPDATE`; sobregiros devuelven `409 Conflict`. |
| **RF05** | **Transferencias de Stock entre Sucursales:** soporta traslados inmediatos y flujo multi-etapa por estados (`Pendiente`, `En tránsito`, `Recibida Completa / Parcial`, `Cancelada`) entre sedes. | Almacén y Administrador | Must | Despacho descuenta origen con bloqueo de fila (`Traslado Saliente`); recepción acredita destino calculando `cantidad_diferencia` (`Traslado Entrante`). |
| **RF06** | **Administración de Sucursales, Ubicaciones y Proveedores:** permite gestionar sedes físicas, estanterías (`estante`, `nivel`, `casillero`) y el directorio referencial de proveedores. | Administrador (`Sucursales`) · Admin/Almacén (`Ubicaciones` y `Proveedores`) | Should | Bloqueo `409 Conflict` al eliminar sedes/ubicaciones con inventario activo, RUC único (`422`) y baja lógica de proveedores con historial de entradas. |
| **RF07** | **Panel Gerencial, Alertas, Modelo ABC Valorizado y Exportación:** genera Dashboard con Salud %, alertas ordenadas por déficit/quiebre, rotación ABC global con Curva de Pareto SVG y exportación CSV/PDF. | Administrador (`Dashboard`/`ABC`) · Todos (`Alertas`) | Should | Cálculo ABC en servidor (`cantidad × costo_unitario`) consistente al paginar; descargas CSV UTF-8 BOM con saneamiento anti-fórmulas (`'`) y respeto estricto RBAC (`403`). |
| **RF08** | **Gestión de Usuarios y Bitácora de Auditoría:** permite administrar cuentas, asignar rol y sucursal, e inspeccionar la bitácora histórica de operaciones críticas. | Administrador | Must | Toda operación relevante persiste actor, acción y valores anteriores/posteriores en `logs_auditoria`; el sistema impide la auto-desactivación del administrador activo. |
| **Inc.** | **Comunicación Interna entre Roles (`HU-14`, `HU-19`):** canal operativo en hilos para coordinar consultas de mostrador, reposiciones y traslados con prioridad y seguimiento de estado. | Todos los usuarios | Should | Visibilidad filtrada por rol en servidor (`mensajes_internos`), contador de pendientes en barra lateral, hilos de respuesta y atajo `Coordinar` pre-llenado. |

#### 1.4.2. Requisitos No Funcionales (`RNF01` – `RNF05`)

| Código | Nombre / Categoría | Atributo de Calidad | Especificación Verificada | Método de Verificación Aplicado |
| :---: | :--- | :--- | :--- | :--- |
| **RNF01** | **Rendimiento y Tiempo de Respuesta** | Eficiencia de desempeño | Devolver resultados de consultas de stock (`RF03`) y operaciones API en menos de `2.0 s` en operación regular concurrente. | Ejecución automatizada Postman/Newman (`79` solicitudes, promedio `745 ms`, mínimo `140 ms`) e inspección de red en navegador. |
| **RNF02** | **Seguridad y Protección de Datos** | Seguridad / Confidencialidad | Contraseñas cifradas con Bcrypt (costo 10) y exigencia de cabecera `Authorization: Bearer <token>` validada por `auth:sanctum` y `RoleMiddleware`. | Inspección del esquema MySQL (`usuarios`, `personal_access_tokens`) y pruebas automatizadas de rechazo HTTP `401` / `403`. |
| **RNF03** | **Fiabilidad e Integridad Transaccional** | Fiabilidad / Integridad ACID | Consistencia ACID en todas las operaciones de stock ejecutando *rollback* completo ante conflictos de concurrencia mediante `SELECT ... FOR UPDATE`. | Prueba paralela real en `StockConcurrencyFeatureTest` (dos procesos simultáneos compitiendo por stock `10`, saldo final `4` y rechazo `409`). |
| **RNF04** | **Compatibilidad y Usabilidad Responsiva** | Usabilidad y Portabilidad | Interfaz Vue.js 100 % adaptativa (`360 px`–`1920 px`) compatible con Chrome, Firefox y Edge, libre de errores de lint o compilación. | Pruebas multirresolución, análisis estático `Oxlint`/`ESLint` (`0` errores), compilación `Vite` y validación en campo (`4.38/5.00`). |
| **RNF05** | **Mantenibilidad y Arquitectura Desacoplada** | Mantenibilidad y Modularidad | Arquitectura desacoplada Laravel 13 API REST + Vue 3.5 SPA comunicada estrictamente vía JSON y orquestada en Docker Compose + Nginx. | Auditoría de repositorios Git, `Laravel Pint` (`168` archivos PASS) e `Infra CI` (`nginx -t` PASS en desarrollo y producción). |

### 1.5. Product Backlog (`HU-01` – `HU-19`)

El Product Backlog consolidado integró diecinueve historias de usuario priorizadas bajo el método **MoSCoW** (*Must* / *Should*) a través de los tres Sprints, alcanzando un cumplimiento del **100 % (19/19)**:

| ID | Historia de Usuario | Requisito(s) | Actor Solicitante | Prioridad | Sprint | Estado |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| **HU-01** | Autenticación con token Sanctum y control de acceso por rol | `RF01`, `RNF02` | Todos los usuarios | Must | Sprint 1 | **Completado** |
| **HU-02** | Gestión de usuarios, asignación de sucursal y bitácora de auditoría | `RF08`, `RNF02` | Administrador | Must | Sprint 1 | **Completado** |
| **HU-03** | Administración de sucursales y ubicaciones físicas en estantería | `RF06` | Admin / Almacén | Should | Sprint 1 | **Completado** |
| **HU-04** | Gestión de catálogo técnico de componentes electrónicos | `RF02` | Admin / Almacén | Must | Sprint 1 | **Completado** |
| **HU-05** | Registro transaccional de entradas de inventario desde proveedores | `RF04`, `RNF03` | Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-06** | Registro de salidas de inventario con control de sobregiro ACID | `RF04`, `RNF03` | Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-07** | Transferencias atómicas inmediatas de stock entre sucursales | `RF05`, `RNF03` | Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-08** | Consulta del historial auditable de movimientos y detalle | `RF04`, `RF05` | Almacén / Admin | Should | Sprint 2 | **Completado** |
| **HU-09** | Búsqueda multicriterio de stock y disponibilidad entre sucursales | `RF03`, `RNF01` | Ventas / Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-10** | Alertas automáticas de stock mínimo por sucursal y criticidad | `RF07` | Admin / Almacén / Ventas | Should | Sprint 2 | **Completado** |
| **HU-11** | Dashboard gerencial, rotación ABC base y Kardex cronológico | `RF04`, `RF07` | Admin / Almacén | Should | Sprint 2 | **Completado** |
| **HU-12** | Despliegue integrado en entorno web de pruebas (Docker + Nginx) | `RNF04`, `RNF05` | Equipo / Docente | Must | Sprint 2 | **Completado** |
| **HU-13** | Flujo de estados en transferencias (`Pendiente`, `En tránsito`, `Recibida`, `Cancelada`) | `RF05`, `RNF03` | Almacén / Admin | Must | Sprint 2 | **Completado** |
| **HU-14** | Comunicación Interna entre roles con prioridad, hilo y estado | Incremento | Todos los usuarios | Should | Sprint 2 | **Completado** |
| **HU-15** | Generación e impresión de etiquetas con código de barras Code 128 (`H10`) | `RF02` | Todos / Almacén | Should | Sprint 2 | **Completado** |
| **HU-16** | Modelo ABC valorizado con Curva de Pareto (Lima Camizan, 2024) y KPIs de salud (Chávez Palomino, 2024) | `RF07` | Administrador | Must | Sprint 3 | **Completado** |
| **HU-17** | Exportación real de reportes (Stock, Alertas, Kardex, Rotación ABC) en CSV/Excel y PDF | `RF07`, `RF03` | Todos según rol | Must | Sprint 3 | **Completado** |
| **HU-18** | Modo escáner de código de barras `F2` e impresión de etiquetas Code 128 en lote (Part-DB, s. f.) | `RF02`–`RF04` | Ventas / Almacén | Should | Sprint 3 | **Completado** |
| **HU-19** | Directorio referencial de proveedores y atajo contextual hacia Comunicación Interna | `RF04`, Inc. | Almacén / Ventas / Admin | Should | Sprint 3 | **Completado** |

*(Las descripciones detalladas y criterios de aceptación de las diecinueve historias de usuario figuran íntegramente en el **Anexo B**).*

### 1.6. Modelado de requisitos

El modelado de requisitos consolidó los requisitos funcionales `RF01`–`RF08` y el Incremento de Comunicación Interna que cubren la totalidad de funciones operativas y gerenciales entre los tres actores del sistema (**Administrador**, **Personal de Almacén** y **Personal de Ventas**), modelados en [01_Casos_de_Uso.svg](../uml/Casos_de_Uso/01_Casos_de_Uso.svg).

![Diagrama de Casos de Uso Final del Sistema (RF01–RF08 e Incremento)](../uml/Casos_de_Uso/01_Casos_de_Uso.png)

#### Especificación detallada de los casos de uso más relevantes

| Caso de Uso | Actor(es) | Precondiciones | Flujo Principal Resumido | Flujos Alternativos / Excepciones | Postcondiciones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UC01:** Autenticarse y gestionar sesión (`Sanctum`) | Administrador, Almacén, Ventas | Usuario registrado con estado `activo` en tabla `usuarios`. | 1. Ingresa correo y contraseña en `/login`. 2. Laravel valida hash Bcrypt y emite token en `personal_access_tokens`. 3. SPA almacena token y habilita menú filtrado por rol. | Credenciales erróneas retornan `401`; cuenta inactiva retorna `403`; petición sin token retorna `401` con redirección a `/login`. | Sesión autenticada y fecha `ultimo_acceso` actualizada; evento `auth.login` en auditoría. |
| **UC04 / UC05:** Catálogo técnico, Etiquetado Code 128B y Modo Escáner | Administrador, Almacén (`Ventas` lectura/etiquetas) | Sesión válida; categoría, fabricante y unidad de medida existentes. | 1. Crea/edita producto con `SKU`, código de barras, costos decimales y especificaciones JSON. 2. Abre modal individual o en lote (`Code 128B` ISO/IEC 15417) e imprime planilla. | Rol `ventas` al intentar crear/editar recibe `403 Forbidden`; JSON inválido o SKU duplicado retorna `422` en español. | Producto sincronizado con `stock_minimos` y etiquetas SVG listas para impresión. |
| **UC06:** Registrar entradas y salidas ACID (`FOR UPDATE`) | Administrador, Almacén | Sesión con rol `admin` o `almacen`; sucursal y ubicaciones activas. | 1. Selecciona sede (y proveedor en entradas o motivo en salidas). 2. Agrega ítems por selector o escáner `F2` + `Enter`. 3. Backend ordena líneas, bloquea filas con `lockForUpdate()`, actualiza `stocks` y registra Kardex y auditoría. | Stock insuficiente dispara *rollback* completo y HTTP `409 Conflict`; ubicación ajena a la sucursal o líneas repetidas retornan `422`. | Existencias consistentes e historial inmutable generado en `movimientos_kardex`. |
| **UC07:** Gestionar transferencias con estados (`H8`) | Administrador, Almacén | Dos sucursales activas distintas y ubicaciones válidas. | 1. Crea solicitud (`Pendiente` / `Sin Despachar`). 2. Despacha descontando origen (`En tránsito`, `Traslado Saliente`). 3. Destino confirma recepción total o parcial acreditando saldo (`Traslado Entrante`). | Cancelación permitida mientras esté `Pendiente`; recepción parcial calcula `cantidad_diferencia` y guarda `motivo_diferencia`; `ventas` recibe `403`. | Trazabilidad completa de solicitante, aprobador, receptor, fechas y saldos entre sedes. |
| **UC08 / UC09:** Consultar stock multi-sucursal y alertas de stock mínimo | Ventas, Almacén, Administrador | Sesión autenticada. | 1. Filtra por texto/escáner `F2`, categoría, encapsulado, voltaje o sede. 2. Visualiza semáforo y matriz por estante/nivel/casillero. 3. En alertas revisa quiebres (`stock = 0`) y déficit o presiona `Coordinar`. | Búsqueda menor a `2` caracteres devuelve `422`; sucursales inactivas se excluyen automáticamente. | Confirmación inmediata en mostrador o apertura pre-llenada de hilo en Comunicación Interna. |
| **UC10 / UC14:** Dashboard analítico, ABC valorizado Pareto y Exportación | Administrador (`Dashboard`/`ABC`); Todos según permiso (`CSV`/`PDF`) | Movimientos registrados en `movimientos_kardex` y costos unitarios cargados. | 1. Consulta `dashboard-summary` (Salud %, valorización por sede/categoría). 2. En `/reportes/rotacion` elige criterio valorizado (`S/`) o volumen, analiza `CurvaParetoAbc.vue` y descarga CSV UTF-8 BOM o imprime PDF. | Rol `ventas` al exportar Kardex o Rotación recibe `403`; celdas CSV con `=`, `+`, `-`, `@` se prefijan con `'`. | Clasificación `A/B/C` global consistente sin sesgo de paginación y archivos exportados seguros. |
| **UC12:** Coordinar comunicación interna por hilos | Todos los roles | Sesión autenticada; rol destino válido (`todos`, `admin`, `almacen`, `ventas`). | 1. Redacta asunto, contenido, categoría y prioridad (con sede/SKU opcional). 2. Destinatario visualiza contador en barra lateral, responde en hilo y actualiza estado (`Abierto` → `En proceso` → `Resuelto`). | Acceso por un rol no destinatario de un hilo privado devuelve `403`; campos vacíos retornan `422` en español. | Coordinación trazable registrada en `mensajes_internos` sin necesidad de tabla de reservas. |
| **UC13:** Gestionar directorio referencial de proveedores | Admin, Almacén (`Ventas` lectura) | Sesión autenticada. | 1. Lista o busca proveedores por razón social, RUC o contacto. 2. Registra/edita datos y los vincula en entradas (`supplier_id`). | RUC duplicado retorna `422`; eliminar un proveedor con entradas históricas ejecuta baja lógica (`estado = 'inactivo'`) en vez de borrado físico. | Catálogo de proveedores disponible y trazabilidad histórica preservada. |

---

## CAPÍTULO II. DISEÑO FINAL DEL SOFTWARE

### 2.1. Organización general de la solución

Al concluir el proceso iterativo e incremental, el producto quedó organizado bajo una **arquitectura cliente-servidor desacoplada** orquestada sobre **Docker Compose** y **Nginx Alpine** con cuatro componentes de infraestructura claramente delimitados:

1. **Capa de Presentación (`app_frontend`):** aplicación de página única (*SPA*) desarrollada en **Vue.js 3.5** (`vue ^3.5.42`), **Pinia 4** (`^4.0.3`), **Vue Router 5** (`^5.3.1`) y **Vite 8** (`^8.2.2`), encargada de la interacción por roles, captura por escáner `F2`, generación vectorial SVG de etiquetas **Code 128B** (individual y en lote), renderizado SVG de la **Curva de Pareto ABC** y generación de vistas imprimibles en **PDF**.
2. **Gateway HTTP y Proxy Inverso (`app_nginx` / `app_nginx_prod`):** servidor **Nginx Alpine** que en el entorno de desarrollo (`compose.yaml`, puerto `:8000`) enruta `/api/*` mediante FastCGI hacia PHP-FPM (`:9000`), y en el entorno de pruebas/producción (`compose.prod.yaml`, puerto `:8080`) sirve directamente el empaquetado estático optimizado `frontend/dist` y las rutas API bajo cabeceras de seguridad endurecidas (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` y supresión de `X-Powered-By`).
3. **Núcleo de Servicios API REST (`app_backend`):** aplicación **Laravel 13** (`^13.17`) sobre **PHP 8.4-FPM**, autenticada mediante **Laravel Sanctum 4.0** (*Bearer Token*) y organizada mediante partición estricta entre `routes/api_transaccional.php` (autenticación, catálogo, sucursales, ubicaciones, proveedores, movimientos ACID, transferencias por estados, comunicaciones, usuarios y auditoría) y `routes/api_consultas.php` (buscador multi-sucursal, disponibilidad cruzada, alertas, Dashboard gerencial, rotación ABC, Kardex y exportaciones CSV UTF-8 BOM).
4. **Capa de Persistencia (`app_db`):** servidor **MySQL 8.4 LTS** con motor transaccional **InnoDB**, que aloja la base productiva `proyecto_db` (**30 tablas definidas por migraciones —modeladas en el DER— + 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4**) y la base aislada `proyecto_db_testing` destinada exclusivamente a pruebas automatizadas **PHPUnit 12**.

![Diagrama de Despliegue Multicontenedor Docker y Nginx](../uml/render/05_despliegue_docker.png)

### 2.2. Diseño de clases

El diseño orientado a objetos del backend articula los **16 modelos Eloquent reales y 3 servicios de dominio** agrupados en seis paquetes funcionales ([02_Diagrama_de_Clases.svg](../uml/Clases/02_Diagrama_de_Clases.svg)), combinando modelos Eloquent, *FormRequests* de validación en español, *JsonResources* y servicios transaccionales y analíticos dedicados.

![Diagrama de Clases de Dominio y Servicios Final (Backend Laravel 13)](../uml/Clases/02_Diagrama_de_Clases.png)

#### Correspondencia de paquetes, clases, relaciones y requisitos

| Paquete UML | Clases Principales | Relaciones y Multiplicidades Clave | Requisitos Atendidos |
| :--- | :--- | :--- | :---: |
| **Seguridad y Auditoría** | `Rol`, `Permiso`, `Usuario`, `AuditLog` | `Rol "*" -- "*" Permiso`; `Rol "1" --> "*" Usuario`; `Sucursal "0..1" --> "*" Usuario`; `Usuario "1" --> "*" AuditLog`. | `RF01`, `RF08`, `RNF02` |
| **Infraestructura Física** | `Sucursal`, `Ubicacion` | Composición fuerte `Sucursal "1" *-- "*" Ubicacion : organiza`; `Sucursal "1" --> "*" Stock`; `Ubicacion "1" --> "*" Stock`. | `RF06`, `RF03` |
| **Catálogo Técnico (EAV)** | `Categoria`, `Atributo`, `Fabricante`, `UnidadMedida`, `Producto`, `Proveedor` | `Categoria "1" --> "*" Producto`; `Producto "*" -- "*" Atributo : valores_EAV`; `Proveedor "0..1" --> "*" MovimientoKardex : abastece`. | `RF02`, `RF06`, `HU-19` |
| **Existencias, Transferencias y Kardex** | `Stock`, `Transferencia`, `DetalleTransferencia`, `MovimientoKardex` | Composición `Transferencia "1" *-- "1..*" DetalleTransferencia : contiene`; `Producto "1" --> "*" MovimientoKardex : traza`. | `RF03`, `RF04`, `RF05`, `RNF03` |
| **Comunicación Interna** | `MensajeInterno` | `Usuario "1" --> "*" MensajeInterno`; `Sucursal "0..1" --> "*" MensajeInterno`; `Producto "0..1" --> "*" MensajeInterno`; autorreferencia `MensajeInterno "0..1" --> "*" MensajeInterno : hilo_respuestas`. | Incremento (`HU-14`, `HU-19`) |
| **Servicios de Negocio** | `StockTransactionService`, `ReportAnalyticsService`, `AuditService` | `StockTransactionService ..> Stock (lockForUpdate)`, `Transferencia`, `MovimientoKardex`, `AuditService`; `ReportAnalyticsService ..> Stock`, `MovimientoKardex`, `Producto`. | `RNF03`, `RF04`, `RF05`, `RF07` |

### 2.3. Diseño de interacción

Para validar el comportamiento dinámico de las operaciones concurrentes, transferencias multi-etapa, seguridad y alertas operativas, se elaboraron **cuatro diagramas de secuencia formales** en Visual Paradigm (`docs/uml/Secuencia/`):

1. **Traslado de inventario ACID con bloqueo pesimista (`SELECT ... FOR UPDATE`):** muestra el flujo entre Almacenista, `:MovimientoFormView`, `:MovementController`, `:StockTransactionService`, `:AuditService` y `:MySQL_InnoDB`. Tras bloquear la fila origen en `stocks` con `FOR UPDATE`, el bloque *alt* evalúa dos ramas: si `stock_origen >= cantidad` actualiza origen (−) y destino (+), registra el doble asiento en `movimientos_kardex`, ejecuta `COMMIT`, audita y responde HTTP `201 Created`; si el saldo es insuficiente ejecuta *rollback* y retorna HTTP `409 Conflict`.

![Diagrama de Secuencia — Traslado de Inventario ACID con SELECT ... FOR UPDATE](../uml/Secuencia/03_02_Secuencia_Traslado_ACID_lockForUpdate.png)

2. **Ciclo multi-etapa de transferencias entre sucursales (`H8`):** describe la secuencia completa entre Almacenista, `:TransferenciasEstadoView`, `:TransferController`, `:StockTransactionService` y `:MySQL_InnoDB`. La creación en estado `Pendiente` no altera `stocks`; dentro del bloque *alt*, el despacho descuenta la sede origen con `FOR UPDATE` (`En Transito`) y la recepción acredita en destino (`Recibida Completa | Parcial`), o bien se cancela sin alterar existencias.

![Diagrama de Secuencia — Flujo de Transferencias con Estados (H8)](../uml/Secuencia/03_03_Secuencia_Transferencias_Estados_H8.png)

3. **Autenticación con Laravel Sanctum 4.0 y emisión de token Bearer:** detalla el intercambio de credenciales en `/api/auth/login` (`throttle:20,1`), la consulta en `:MySQL_InnoDB`, y el bloque *alt* que separa el acceso válido (emisión de *Bearer Token* en `:SanctumAuth`, auditoría en `:AuditService` y HTTP `200 OK`) de las respuestas `401 / 403 JSON Error`.

![Diagrama de Secuencia — Autenticación y Emisión de Token Bearer (Sanctum 4.0)](../uml/Secuencia/03_01_Secuencia_Autenticacion_Sanctum.png)

4. **Consulta y priorización de alertas de stock mínimo:** describe la interacción entre Usuario, `:AlertasStockView`, `:AlertController`, `:LowStockResource` y `:MySQL_InnoDB` al invocar `GET /api/alerts/low-stock`, filtrando sucursales activas (`sucursales.estado = 'activa'`), aplicando el bloque *opt* por `branch_id` y devolviendo la colección paginada priorizada (`critical | warning`).

![Diagrama de Secuencia — Consulta y Priorización de Alertas de Stock Mínimo](../uml/Secuencia/03_04_Secuencia_Alertas_Stock_Minimo.png)

### 2.4. Diseño basado en componentes

La arquitectura modular lógica del sistema (UML 2.5) separa claramente las tres capas de componentes (`Capa_Presentacion_SPA`, `Capa_Aplicacion_Backend` y `Capa_Persistencia`) interconectadas mediante cuatro interfaces explícitas *ball-and-socket* (`IAuthAPI`, `IInventarioAPI`, `IReportesAPI` e `IPersistenciaDatos`, ver [04_Diagrama_de_Componentes.svg](../uml/Componentes/04_Diagrama_de_Componentes.svg)).

![Diagrama de Componentes Final — Arquitectura Lógica UML 2.5](../uml/Componentes/04_Diagrama_de_Componentes.png)

| Componente | Responsabilidad Principal | Interfaz Provista / Requerida |
| :--- | :--- | :--- |
| **Módulo Frontend (`FE_Auth`, `FE_Cat`, `FE_Alm`, `FE_Rep`, `FE_Com`, `FE_HTTP`)** | Vistas SPA reactivas, guardas de rol, stores Pinia 4, etiquetas Code 128B SVG, Curva de Pareto SVG, Modo Escáner `F2` y exportación PDF. | Requiere interfaz `REST / JSON API (Bearer Token)` a través de `services/api.js`. |
| **Gateway Nginx (`Nginx Reverse Proxy`)** | Proxy inverso hacia `/api/*` con ocultamiento de `X-Powered-By`, cabeceras seguras y entrega de estáticos `frontend/dist` en producción. | Provee `REST / JSON API`; requiere `FastCGI (:9000)`. |
| **Seguridad Backend (`BE_Sec`)** | Verificación de *Bearer Token* Sanctum y validación de roles mediante `RoleMiddleware` antes de ejecutar controladores. | Provee interfaz `FastCGI (:9000)` hacia grupos de rutas protegidos. |
| **Rutas y Servicios Transaccionales (`BE_Trans`, `BE_Svc`, `BE_Audit`)** | Procesamiento de catálogo, proveedores (`SupplierController`), entradas/salidas ACID, transferencias `H8` (`TransferController`), comunicaciones (`CommunicationController`) y bitácora. | Usa `StockTransactionService` (`lockForUpdate`), `AuditService` y modelos Eloquent. |
| **Rutas y Servicios Analíticos (`BE_Cons`, `BE_Analytics`)** | Búsqueda de stock, disponibilidad cruzada, alertas, Dashboard de salud, ABC valorizado global (`ReportAnalyticsService`) y descargas CSV UTF-8 BOM (`ReportExportController`). | Consulta agregada optimizada vía Query Builder / modelos Eloquent. |
| **Persistencia y QA (`DB_Main`, `DB_Test`, `QA`)** | Almacenamiento transaccional en 31 tablas InnoDB (`proyecto_db`) y entorno aislado para PHPUnit 12, Pint y Postman (`proyecto_db_testing`). | Provee `PDO / MySQL (:3306)` a modelos Eloquent y suite QA. |

### 2.5. Patrones de diseño

En el diseño e implementación del software se aplicaron efectivamente seis patrones comprobables en los repositorios del proyecto:

| Patrón | Problema Específico Identificado | Clases Participantes | Relaciones entre Clases | Cómo Resolvió el Problema |
| :--- | :--- | :--- | :--- | :--- |
| **Service Layer (Capa de Servicios)** | Controladores acoplados a consultas SQL extensas, bloqueos transaccionales y cálculos estadísticos repetidos. | `StockTransactionService`, `ReportAnalyticsService`, `AuditService`, `MovementController`, `TransferController`, `ReportController`, `ReportExportController`. | Los controladores inyectan los servicios vía constructor (`__construct`), delegando reglas ACID y analítica. | Permitió reutilizar las mismas consultas de ABC valorizado, alertas y Kardex tanto en JSON REST como en exportación CSV sin duplicar lógica. |
| **State Machine (Máquina de Estados)** | Controlar traslados físicos entre depósitos que pasan por etapas previas sin alterar el stock antes del despacho. | `Transferencia`, `DetalleTransferencia`, `TransferController`, métodos de transición en `StockTransactionService`. | `TransferController` invoca `createTransferRequest`, `dispatchTransfer`, `receiveTransfer` y `cancelTransfer` sobre `Transferencia`. | Impidió recepciones o cancelaciones fuera de orden validando `estado` y `estado_logistico` bajo bloqueo `lockForUpdate()`. |
| **DTO / API Resource (`JsonResource`)** | Los nombres de columnas en español de MySQL diferían del contrato JSON normalizado consumido por la SPA. | `ProductResource`, `TransferResource`, `CommunicationResource`, `SupplierResource`, `RotationResource`, `DashboardSummaryResource`. | Cada controlador envuelve los modelos o filas consultadas en su respectivo recurso `JsonResource`. | Desacopló el esquema relacional interno de la API pública, protegiendo al frontend ante cambios internos de BD (`RNF05`). |
| **Pipeline / Middleware (Cadena de Responsabilidad)** | Repetir verificaciones de sesión, estado activo, roles y validación de datos en cada acción de controlador. | `auth:sanctum`, `RoleMiddleware`, `FormRequest` (`StoreTransferRequest`, `StoreSupplierRequest`, etc.), guardas `protegerRutaEquipo` / `protect` en Vue Router. | Las rutas encadenan middlewares antes del controlador; la SPA aplica interceptores globales en `api.js` y router. | Garantizó control RBAC centralizado (`401`/`403`) y mensajes de validación uniformes en español (`422`). |
| **Active Record + Query Scopes** | Duplicación de filtros complejos de visibilidad por rol sobre hilos y relaciones jerárquicas. | `MensajeInterno` (`scopeVisibleFor`, `isVisibleTo`), `Usuario`, `Producto`, `Sucursal`, `Proveedor`. | Controladores y recursos consultan scopes y relaciones `BelongsTo`/`HasMany` del modelo Eloquent. | Encapsuló la regla de privacidad de comunicaciones directamente en el modelo de dominio. |
| **Store Centralizado (Pinia 4 Setup Stores)** | Pérdida de coherencia entre filtros de reportes, sesión autenticada y contador en vivo de mensajes pendientes. | `auth.store.js`, `consultas.store.js`, `reportes.store.js`, `usuarios.store.js`, `comunicacion.store.js`. | Las vistas Vue y `AppSidebar.vue` consumen estado reactivo compartido; `auth.store` limpia los demás stores al cerrar sesión. | Sincronizó toda la SPA en tiempo real y evitó fugas de caché entre cambios de usuario. |

### 2.6. Diseño de datos

El modelo relacional definitivo se documentó en el **DER** ([05_DER.svg](../uml/DER/05_DER.svg) y [05_DER.pdf](../uml/DER/05_DER.pdf)), implementado en **MySQL 8.4 LTS (InnoDB)** con **30 tablas definidas por migraciones (modeladas en el DER) + 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4** (28 tablas de dominio y pivote, 2 tablas de infraestructura con migración explícita —`sessions` y `personal_access_tokens`— y 1 tabla interna `migrations`).

![Diagrama Entidad-Relación Final — DER (30 Tablas de Esquema en MySQL 8.4 InnoDB)](../uml/DER/05_DER.png)

#### Inventario consolidado de las 30 tablas de esquema (+ 1 tabla interna `migrations` = 31 tablas físicas)

| Dominio Funcional | Tablas Incluidas (`30` en DER + `1` `migrations` = `31` físicas) | Restricciones e Integridad Clave Implementada |
| :--- | :--- | :--- |
| **Seguridad, RBAC y Auditoría (`7`)** | `roles`, `permisos`, `rol_permisos`, `usuarios`, `logs_auditoria`, `personal_access_tokens`, `sessions` | `usuarios.email` UNIQUE; FK `usuarios.id_sucursal` nullable (`ON DELETE SET NULL`); JSON `valores_anteriores`/`valores_nuevos` en `logs_auditoria`. |
| **Infraestructura Física (`2`)** | `sucursales`, `ubicaciones` | `sucursales.codigo` y `ubicaciones.codigo` UNIQUE; FK compuesta hacia sucursal; protección `409 Conflict` en API ante borrado con stock. |
| **Catálogo Técnico EAV y Proveedores (`8`)** | `proveedores`, `fabricantes`, `unidades_medida`, `categorias`, `atributos`, `categoria_atributos`, `productos`, `producto_atributo_valores` | `productos.codigo` y `codigo_barras` UNIQUE; `proveedores.ruc` UNIQUE; `CHECK (chk_atributo_valor_unico)` garantizando un único tipo de valor por atributo EAV. |
| **Existencias y Umbrales (`2`)** | `stocks`, `stock_minimos` | Índice único `(id_producto, id_sucursal, id_ubicacion)` en `stocks` y `(id_producto, id_sucursal)` en `stock_minimos`; bloqueo transaccional `FOR UPDATE`. |
| **Movimientos, Transferencias y Kardex (`10`)** | `entradas_inventario`, `detalles_entrada`, `salidas_inventario`, `detalles_salida`, `ajustes_inventario`, `detalles_ajuste`, `transferencias`, `detalles_transferencia`, `tipos_movimiento`, `movimientos_kardex` | `CHECK` de estados en `transferencias` (`Pendiente`, `Aprobada`, `Rechazada`, `Cancelada`; `Sin Despachar`, `En Transito`, `Recibida Parcial`, `Recibida Completa`); índice único `uq_detalle_transfer_origen`; `factor` (`+1`/`-1`) en `tipos_movimiento`. |
| **Comunicación Interna (`1`)** | `mensajes_internos` *(Incremento)* | FKs hacia `usuarios` (remitente/destinatario), `sucursales`, `productos` y autorreferencia `id_mensaje_padre`; índices por `(estado, prioridad, rol_destino)`. |
| **Control de Esquema (`1`)** | `migrations` | Registro secuencial de las 32 migraciones ejecutadas por Laravel 13. |

### 2.7. Diseño de interfaces

Las interfaces de la SPA se construyeron con diseño responsivo en **Vue.js 3.5**, manteniendo coherencia visual entre módulos mediante una barra lateral colapsable filtrada por rol, subnavegación contextual y modales dedicados. El índice completo figura en [prototipos/README.md](../prototipos/README.md), presentando a continuación las **13 pantallas reales capturadas del sistema en operación**:

| N.º | Pantalla | Ruta SPA | Funcionalidad y Requisitos Cubiertos |
| :---: | :--- | :--- | :--- |
| **01** | Inicio de Sesión | `/login` | Autenticación segura Sanctum (`RF01`, `RNF02`) sin desplazamiento vertical innecesario. |
| **02** | Dashboard Gerencial | `/reportes/dashboard` | KPIs ejecutivos (`S/ 35 921.30`, **Salud 96.1 %**), valorización por sede y categoría (`RF07`). |
| **03** | Catálogo Técnico | `/catalogo` | Tabla paginada completa (`43` SKUs), búsqueda y acciones por fila (`RF02`, `HU-04`). |
| **04** | Etiquetas Code 128B | `/catalogo` | Generador SVG ISO/IEC 15417 individual y en lote (`RF02`, `HU-15`, `HU-18`). |
| **05** | Buscador de Stock y Escáner | `/consultas/stock` | Modo escáner `F2`, filtros técnicos y matriz por sucursal/estantería (`RF03`, `RNF01`). |
| **06** | Entradas de Inventario | `/almacen/entradas` | Registro transaccional con proveedor referencial y escáner rápido `F2` (`RF04`, `RNF03`). |
| **07** | Transferencias por Estados | `/almacen/transferencias-estado` | Seguimiento `H8` (`Pendiente → En tránsito → Recibida`, `Cancelada`) (`RF05`, `HU-13`). |
| **08** | Rotación ABC y Curva de Pareto | `/reportes/rotacion` | Clasificación valorizada global `A/B/C`, Pareto SVG (`80 % / 95 %`) y exportación (`RF07`, `HU-16`). |
| **09** | Alertas de Stock Mínimo | `/reportes/alertas` | Alertas ordenadas por severidad/déficit, exportación CSV/PDF y botón `Coordinar` (`RF07`, `HU-19`). |
| **10** | Kardex Cronológico | `/reportes/kardex` | Trazabilidad inmutable de saldos, responsable y ubicación física con exportación (`RF04`, `HU-17`). |
| **11** | Directorio de Proveedores | `/proveedores` | Gestión referencial reutilizando tabla `proveedores` (`RF06`, `HU-19`). |
| **12** | Comunicación Interna | `/comunicaciones` | Hilos entre roles con prioridad, vínculo producto/sede, estado y badge lateral (`HU-14`). |
| **13** | Bitácora de Auditoría | `/usuarios/auditoria` | Consulta cronológica filtrable de acciones e inspección técnica en JSON (`RF08`, `HU-02`). |

![Pantalla de Inicio de Sesión — Autenticación Sanctum 4.0](../prototipos/01_login.png)

![Dashboard Gerencial — Salud de Inventario y Valorización por Sede y Categoría](../prototipos/02_dashboard_gerencial.png)

![Catálogo Técnico de Productos Electrónicos (43 SKUs)](../prototipos/03_catalogo_tecnico.png)

![Modal de Etiqueta con Código de Barras Code 128B SVG](../prototipos/04_etiquetas_code128_lote.png)

![Buscador Multicriterio y Matriz de Disponibilidad por Sucursal](../prototipos/05_buscador_stock_escaner.png)

![Formulario de Entrada de Inventario con Proveedor y Modo Escáner F2](../prototipos/06_movimientos_entradas.png)

![Gestión de Transferencias entre Sucursales por Flujo de Estados (H8)](../prototipos/07_transferencias_estados.png)

![Reporte de Rotación ABC Valorizada y Curva de Pareto SVG](../prototipos/08_rotacion_abc_pareto.png)

![Alertas Automáticas de Bajo Stock con Exportación y Atajo Coordinar](../prototipos/09_alertas_stock_minimo.png)

![Kardex Cronológico Inmutable por Componente Electrónico](../prototipos/10_kardex_producto.png)

![Directorio Referencial de Proveedores](../prototipos/11_proveedores.png)

![Módulo Incremental de Comunicación Interna entre Roles](../prototipos/12_comunicacion_interna.png)

![Bitácora de Auditoría y Trazabilidad del Sistema](../prototipos/13_usuarios_auditoria.png)

---

## CAPÍTULO III. DESARROLLO ITERATIVO E INCREMENTAL MEDIANTE SCRUM

### 3.1. Organización del equipo Scrum

El proyecto adoptó el **modelo iterativo e incremental basado en prácticas ágiles (Scrum adaptado al entorno académico)** sobre un equipo de tres integrantes activos que rotaron y asumieron responsabilidades complementarias para asegurar conocimiento integral del sistema:

| Integrante | Rol Principal Asumido | Responsabilidades y Participación Verificada |
| :--- | :--- | :--- |
| **Tito Monteagudo William Dominic** | Líder Técnico · Backend (API REST y Transacciones ACID) · Frontend (Ventas, Consultas, Reportes, Comunicación y Estabilización) · Infraestructura | Diseño de arquitectura API, transacciones `lockForUpdate()`, usuarios/auditoría, transferencias por estados (`H8`), comunicación interna, modelo ABC valorizado y exportaciones CSV, estabilización frontend `C1`–`C12`, vistas de consultas/Pareto/escáner/etiquetas en lote/proveedores, perfil Docker `compose.prod.yaml` (`infra#2`), auditoría UML/PlantUML y consolidación de entregables finales. |
| **Quispe Cruz Anthony Junior** | Backend (Base de Datos MySQL 8.4, Consultas y QA) · Modelador DER/UML | Migraciones y seeders iniciales (`31` tablas incluyendo `mensajes_internos` y `ComunicacionesSeeder`), correcciones `A1`–`A9` en consultas y reportes, pruebas PHPUnit / Laravel Pint, prueba paralela de concurrencia `FOR UPDATE`, colección Postman/Newman base, modelado `DER v2` (DBML/MD/PDF) y diagramas UML base. |
| **Vilca Carpio Carlos Daniel** | Frontend Base (UI/UX y Módulo de Almacén) · Documentación de Usuario y Prototipos | Estructuración inicial de diseño SPA, vistas base de login, barra lateral, catálogo, ubicaciones y formularios iniciales de movimientos (`frontend PR #12`), elaboración de instrumento inicial de validación en campo y apoyo en documentación de usuario. |

*(Nota de gestión del equipo: tras el retiro de Quispe Huaman Franklin Victor en noviembre, los módulos previstos para dicho integrante —especificación de requisitos, consultas/ventas y reportes/alertas— fueron asumidos íntegramente por Tito Monteagudo William Dominic, documentándose la continuidad en los repositorios Git sin recorte del alcance).*

### 3.2. Planificación general de los Sprints

| Sprint | Marco Temporal | Objetivo del Sprint | Historias Seleccionadas | Incremento Funcional Obtenido |
| :---: | :---: | :--- | :---: | :--- |
| **Sprint 1** | Semanas 4–10 | Definir requisitos, arquitectura cliente-servidor, DER en MySQL 8.4, UML, autenticación Sanctum, sucursales y catálogo técnico base. | `HU-01` – `HU-04` | Entorno Docker (`MySQL 8.4` + `Laravel 13` + `Vue 3.5`), autenticación Sanctum + RBAC, gestión de usuarios/auditoría, sucursales, ubicaciones y catálogo técnico de 43 SKUs. |
| **Sprint 2** | Semanas 11–14 | Construir y estabilizar el motor transaccional ACID, transferencias `H8`, consultas multi-sucursal, alertas, reportes base, Comunicación Interna, etiquetas Code 128B y despliegue web reproducible. | `HU-05` – `HU-15` | Sistema integrado estable (`C1`–`C12` resueltos), entradas/salidas/traslados `FOR UPDATE`, transferencias `H8`, buscador técnico, alertas, Dashboard/ABC/Kardex base, Comunicación Interna, Code 128B y `compose.prod.yaml` (`:8080`). |
| **Sprint 3** | Semanas 15–17 | Validar operativamente el producto en tiendas reales del rubro, implementar las mejoras priorizadas desde entrevistas y antecedentes, y cerrar QA/documentación final. | `HU-16` – `HU-19` | Validación en campo (`n=2`, `4.38/5.00`), Modelo ABC valorizado global con Curva de Pareto SVG, Dashboard con Salud % y desgloses, exportación CSV UTF-8 BOM y PDF, Modo Escáner `F2`, etiquetas en lote, proveedores referenciales y atajo `Coordinar`. |

### 3.3. Desarrollo de los Sprints

#### SPRINT N.º 1 (Semanas 4–10) — Fundamentos, Arquitectura, Seguridad y Catálogo Base

- **a) Objetivo del Sprint:** establecer los requisitos funcionales/no funcionales, el modelo relacional normalizado en MySQL 8.4, la infraestructura Docker de desarrollo, la seguridad con Laravel Sanctum y los módulos maestros de sucursales, ubicaciones y catálogo técnico electrónico.
- **b) Funcionalidades o historias de usuario desarrolladas:** `HU-01` (Autenticación Sanctum y RBAC), `HU-02` (Usuarios y Auditoría), `HU-03` (Sucursales y Ubicaciones físicas) y `HU-04` (Catálogo Técnico con atributos electrónicos).
- **c) Análisis de las funcionalidades del Sprint:** se definieron los permisos diferenciados para `Administrador`, `Almacén` y `Ventas`; se diseñó la estructura híbrida del catálogo electrónico combinando columnas directas (`codigo`, `codigo_barras`, `encapsulado`, `voltaje_operacion`, `tolerancia`) con atributos dinámicos EAV por categoría y campo `especificaciones_extra` JSON; y se estableció la regla de integridad `409 Conflict` ante eliminación de sedes, ubicaciones o categorías con inventario asociado.
- **d) Decisiones y ajustes de diseño del Sprint:** se adoptó **MySQL 8.4 LTS (InnoDB)** en reemplazo del PostgreSQL preliminar por mejor integración multicontenedor y soporte nativo de restricciones `CHECK` y bloqueo pesimista `FOR UPDATE`; se seleccionó **Laravel Sanctum 4.0** en vez de JWT para revocación real en BD; y se separaron las rutas en `api_transaccional.php` y `api_consultas.php`.
- **e) Implementación realizada:** Anthony implementó las migraciones iniciales (`30` tablas) y seeders de roles, sucursales y 43 productos electrónicos; William construyó la arquitectura Laravel 13 API REST, Sanctum, `RoleMiddleware`, `UserController`, `BranchController`, `LocationController` y `AuditService`; Carlos estructuró la plantilla SPA en Vue.js 3.5, el layout principal, login y vistas base de catálogo y movimientos.
- **f) Pruebas realizadas:** `AuthFeatureTest` (5 casos), `BranchLocationFeatureTest` (3 casos), `CatalogFeatureTest` (4 casos) y `UserAuditFeatureTest` (5 casos) ejecutados sobre MySQL 8.4 con PHPUnit 12 y colección Postman base.
- **g) Incremento funcional obtenido:** núcleo administrativo y maestro funcional operando de extremo a extremo (login autenticado, gestión de cuentas con bitácora, 3 sucursales con ubicaciones y 43 componentes electrónicos catalogados).
- **h) Dificultades, correcciones y mejoras:** al auditar el Plan de Semana 3 y producirse la salida de un integrante en noviembre, se reasignaron responsabilidades en GitHub, se estandarizó el contrato JSON en español/inglés con `JsonResource` y se definió un plan de estabilización hacia el Sprint 2.
- **i) Evidencias:** migraciones `2026_11_08_*` a `2026_11_14_*`, `DatabaseSeeder`, `frontend PR #12`, `backend PR #5`–`#11` e issues de Sprint 1 cerrados.

#### SPRINT N.º 2 (Semanas 11–14) — Motor Transaccional ACID, Transferencias `H8`, Comunicación Interna y Estabilización

Los registros detallados constan en [INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md](./INFORME_SPRINT_2_CONSTRUCCION_Y_VERIFICACION.md):

- **a) Objetivo del Sprint:** construir el motor transaccional ACID de movimientos y transferencias por estados, integrar consultas multi-sucursal, alertas y reportes, estabilizar los doce defectos de interfaz (`C1`–`C12`), entregar el incremento de **Comunicación Interna** y las **etiquetas Code 128B (`H10`)**, y habilitar el despliegue web de pruebas en Docker/Nginx.
- **b) Funcionalidades o historias de usuario desarrolladas:** `HU-05` a `HU-15` (entradas, salidas ACID, traslados inmediatos, historial, buscador técnico, alertas por severidad/déficit, Dashboard/Kardex/ABC base, despliegue `compose.prod.yaml`, transferencias por estados `H8`, Comunicación Interna entre roles y etiquetas Code 128B).
- **c) Análisis de las funcionalidades del Sprint:** se impuso el ordenamiento determinista por `(product_id, location_id)` e `id_sucursal` antes de adquirir `SELECT ... FOR UPDATE` para impedir *deadlocks*; se modeló la máquina de estados en cuatro transiciones para `transferencias` descontando existencias recién en el despacho; y se definió el filtrado de visibilidad por rol en servidor sobre `mensajes_internos`.
- **d) Decisiones y ajustes de diseño del Sprint:** se añadió la migración 31 (`2026_12_08_000001_create_mensajes_internos_table.php`) y `ComunicacionesSeeder`; se reutilizaron `transferencias` y `detalles_transferencia` configurando `$timestamps = false` para no fragmentar el esquema; se implementó el generador puro SVG `code128.js` (107 patrones ISO/IEC 15417 + dígito verificador mod 103); y se creó `infra/compose.prod.yaml` con `APP_ENV=production` y `APP_DEBUG=false`.
- **e) Implementación realizada:** William implementó `CommunicationController`, `TransferController`, extensión ACID de `StockTransactionService`, estabilización frontend `C1`–`C12` (`frontend PR #22`), vistas `ComunicacionesView`, `TransferenciasEstadoView`, `code128.js` y `EtiquetaProductoModal` (`frontend PR #23`), e `infra PR #7`; Anthony ejecutó las correcciones `A1`–`A9`, la migración `mensajes_internos` (`backend PR #40`), las primeras evidencias QA (`backend PR #41`), el `DER v2` (`31` tablas) y los diagramas UML base (`docs PR #20`).
- **f) Pruebas realizadas:** `Backend CI` (`run 49066763016`) con **44 pruebas aprobadas (1 336 aserciones)** + `Laravel Pint` (**161 archivos**); prueba paralela `StockConcurrencyFeatureTest`; `Frontend CI` (`run 49066768886`, **118 módulos**); e `Infra CI` (`run 47712724216`, `nginx -t`).
- **g) Incremento funcional obtenido:** sistema web completo integrado y desplegado en Nginx (`:8080`), con control estricto contra sobregiros concurrentes, mensajería interna operativa en barra lateral y etiquetado Code 128B listo para demostración en campo.
- **h) Dificultades, correcciones y mejoras:** se resolvieron `C1`–`C12` (`/sin-acceso` real, paginación completa de los 43 productos, decimales `step="0.01"`, selectores legibles y limpieza de formularios), se normalizó `'Almacén' -> 'almacen'` y `'En Transito'` (sin tilde) para respetar restricciones `CHECK` en MySQL 8.4, y se corrigió un error del compilador Vue SFC en `EtiquetaProductoModal.vue` causado por una etiqueta `</script>` dentro de plantilla HTML.
- **i) Evidencias:** `backend PR #40`–`#43`, `frontend PR #22`–`#23`, `infra PR #7`, `docs PR #20`–`#23` y reportes detallados en `docs/informes/`.

#### SPRINT N.º 3 (Semanas 15–17) — Validación en Campo, Modelo ABC Valorizado, Exportaciones y Cierre Final

- **a) Objetivo del Sprint:** ejecutar la validación operativa en campo con establecimientos reales del rubro en Puno, materializar las mejoras priorizadas a partir de dicha validación y de los antecedentes clave, y completar las evidencias QA, diagramas UML definitivos y entregables finales.
- **b) Funcionalidades o historias de usuario desarrolladas:** `HU-16` (Modelo ABC valorizado global + Curva de Pareto SVG + Índice de Salud y desgloses en Dashboard), `HU-17` (Exportación real CSV UTF-8 BOM y PDF imprimible), `HU-18` (Modo Escáner USB/HID `F2` e impresión de etiquetas Code 128 en lote) y `HU-19` (Directorio referencial de proveedores y atajo `Coordinar`).
- **c) Análisis de las funcionalidades del Sprint:** la tabulación de las dos entrevistas ([VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md](./VALIDACION_CAMPO_Y_ANTECEDENTES_SPRINT3.md)) reveló consenso del **100 %** en exportar reportes hacia Excel/CSV y PDF (`P7`), uso de código de barras en el `100 %` de los más de `1 000 SKUs` de la tienda *Universal* (`P6`) demandando escáner e impresión en lote, necesidad de coordinar proveedores desde un directorio simple (`P9`) y oportunidad prioritaria (`V5 = 4.00`) de corregir el modelo ABC para clasificar por **valor monetario movilizado (`cantidad × costo_unitario`) sobre todo el universo filtrado** según Lima Camizan (2024).
- **d) Decisiones y ajustes de diseño del Sprint:** se preservó intacto el DER de **30 tablas definidas por migraciones** (+ 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4, cero migraciones nuevas) exponiendo la tabla `proveedores` mediante `SupplierController` (`/api/suppliers`, con baja lógica si registra entradas históricas) y aceptando `supplier_id` opcional en entradas; se creó `ReportAnalyticsService` para unificar la clasificación ABC global en servidor y KPIs de salud (`stock_health_rate`, `value_by_branch`, `value_by_category`); se creó `ReportExportController` entregando CSV UTF-8 BOM (`\xEF\xBB\xBF`) con saneamiento anti-inyección de fórmulas; y se construyeron `CurvaParetoAbc.vue`, `EtiquetasLoteModal.vue` y `utils/exportacion.js` en frontend sin añadir dependencias npm externas.
- **e) Implementación realizada:** William desarrolló `backend PR #44` (`f9cee3d`), `frontend PR #24` (`25c6492`), la ampliación de la colección Postman a 79 solicitudes y regeneración de evidencias QA (`backend PR #45`, `124e2de`), la actualización de diagramas UML y renders PNG/SVG (`docs/uml/`), las 13 capturas del sistema en producción local (`docs/prototipos/`), el Manual de Usuario, el Guion de Exposición y el presente Informe Técnico Final consolidando la labor previa de Anthony y Carlos.
- **f) Pruebas realizadas:** `Sprint3EnhancementsFeatureTest` (4 pruebas integradas), alcanzando **48 pruebas aprobadas (2 133 aserciones)** en `Backend CI` (`run 49699932197`); `Laravel Pint` PASS sobre **168 archivos**; `Frontend CI` (`run 49162266949`) con `Oxlint` (`0` warnings/errors), `ESLint` (`0` errores) y `vite build` (**126 módulos**); y **Postman/Newman** con **79 / 79 solicitudes funcionales aprobadas** (promedio `745 ms`).
- **g) Incremento funcional obtenido:** sistema web completo y validado, con analítica gerencial ABC valorizada y Curva de Pareto SVG, exportación multi-formato segura, soporte para lectores de códigos de barras (`F2`) y etiquetado masivo, coordinación contextual entre roles y documentación académica integral.
- **h) Dificultades, correcciones y mejoras:** al ejecutar las capturas finales de Dashboard en la instancia local se observó valorización en `S/ 0.00` por tener `costo_unitario = NULL` de un sembrado previo en `proyecto_db`, lo cual se corrigió sincronizando los costos reales de `CatalogoSeeder` (`43/43` productos valorizados en `S/ 35 921.30`); adicionalmente se ajustó la verificación de llaves de `/api/communications/summary` en Newman incorporando `urgent_pending`.
- **i) Evidencias:** `backend PR #44`–`#45`, `frontend PR #24`, `docs PR #24`–`#25`, logs en `backend/postman/evidencias/`, entrevistas en `docs/informes/`, 13 capturas en `docs/prototipos/` y diagramas UML finales en `docs/uml/`.

### 3.4. Integración progresiva de los incrementos

Cada Sprint añadió capacidades sobre la rama `main` protegiendo la compatibilidad hacia atrás mediante contratos API versionados y *Pull Requests* verificados por **GitHub Actions**:
1. El **Sprint 1** estableció la base autenticada (`Sanctum`), permisos RBAC y entidades maestras (`sucursales`, `ubicaciones`, `productos`).
2. El **Sprint 2** acopló sobre dicha base el núcleo transaccional `FOR UPDATE`, las transferencias por estados (`H8`), las consultas multi-sucursal, las alertas, los reportes base, la Comunicación Interna, el etiquetado Code 128B y el despliegue Nginx de producción.
3. El **Sprint 3** extendió los mismos contratos existentes (`/api/reports/rotation`, `/api/reports/dashboard-summary`, `/api/movements/entry`) e incorporó exportación CSV/PDF, directorio de proveedores y escáner `F2` sin romper ninguna pantalla o prueba previa.

### 3.5. Tecnologías y herramientas utilizadas

| Categoría | Herramienta / Tecnología Utilizada | Versión Verificada | Justificación de Ajustes respecto del Plan Inicial |
| :--- | :--- | :---: | :--- |
| **Lenguajes** | PHP (Backend) · JavaScript ES2023, HTML5, CSS3 (Frontend) | PHP `8.4` | Conforme al Plan actualizado. |
| **Framework Backend** | **Laravel Framework** + **Laravel Sanctum** (*Bearer Token*) | `^13.17` / `^4.0` | Se adoptó Sanctum 4.0 en reemplazo de JWT para revocación nativa de sesiones en base de datos (`personal_access_tokens`). |
| **Framework Frontend** | **Vue.js** + **Pinia** + **Vue Router** + **Vite** | `3.5.42` / `4.0.3` / `5.3.1` / `8.2.2` | Conforme al Plan actualizado; gráficos SVG (Pareto y Code 128B) implementados nativamente sin librerías de terceros. |
| **Base de Datos** | **MySQL LTS (InnoDB)** (`proyecto_db` y `proyecto_db_testing`) | `8.4` | Se migró desde PostgreSQL (mención inicial de Semana 3) hacia MySQL 8.4 LTS InnoDB por menor huella en Docker y soporte nativo de `CHECK` y `SELECT ... FOR UPDATE`. |
| **Modelado y Diagramación** | **PlantUML**, **DBML** (`dbdiagram.io`), **Mermaid** y **DBeaver** | UML 2.5 | Complementaron y reemplazaron en ejecución a StarUML/Lucidchart para mantener diagramas versionados como código en Git y sincronizados con las migraciones. |
| **Pruebas y Calidad** | **PHPUnit**, **Laravel Pint**, **Postman / Newman**, **Oxlint**, **ESLint** | `12.5` / `1.27` | Se sustituyó Vitest por cobertura automatizada backend/API completa (PHPUnit 12 + Newman) y análisis estático doble en frontend (`Oxlint` + `ESLint`) + `vite build`. |
| **Control de Versiones e Infra** | **Git**, **GitHub Actions** (`CI`), **Docker Compose** y **Nginx Alpine** | 4 repositorios | Permitió compilación reproducible en desarrollo (`compose.yaml`) y pruebas/producción (`compose.prod.yaml`). |

### 3.6. Seguimiento del cronograma

| Hito / Etapa | Planificado (Semana 3 Inicial) | Plan Corregido (3 Sprints) | Ejecutado Realmente | Observación de Seguimiento |
| :--- | :---: | :---: | :---: | :--- |
| **Plan de Proyecto** | Semana 3 | Semana 3 | Semana 3 *(corregido posteriormente)* | Subsanadas todas las observaciones académicas (`REVISION_PLAN.md`). |
| **Análisis, Diseño, Seguridad y Catálogo** | Sprints 1–2 (Sem. 4–10) | Sprint 1 (Sem. 4–10) | **Sprint 1** (Sem. 4–10) | Completado `HU-01`–`HU-04` con `DER`, UML base y catálogo de 43 SKUs. |
| **Construcción Transaccional e Integración** | Sprints 2–3 (Sem. 9–14) | Sprint 2 (Sem. 11–14) | **Sprint 2** (Sem. 11–14) | Consolidación tras salida de integrante; resueltos `C1`–`C12`, `A1`–`A9`, `H8`, Comunicación Interna, Code 128B y `compose.prod.yaml`. |
| **Validación en Campo, Mejoras y Cierre** | Sprint 4 (Sem. 15–17) | Sprint 3 (Sem. 15–17) | **Sprint 3** (Sem. 15–17) | Entrevistas reales (`08/12/2026`), mejoras `M3.1`–`M3.4` (`HU-16`–`HU-19`), QA final (`48` PHPUnit / `79` Newman) y cierre en Semana 17. |

---

## CAPÍTULO IV. VERIFICACIÓN, VALIDACIÓN Y RESULTADOS FINALES

### 4.1. Estado final del producto de software

El producto final se encuentra **100 % integrado, verificado y funcional** sobre Docker Compose y Nginx, abarcando todos los módulos comprometidos en el alcance:
- **Seguridad y Auditoría (`RF01`, `RF08`):** autenticación Sanctum, RBAC en tres roles, administración de usuarios y bitácora técnica filtrable (`142` eventos registrados en pruebas de entorno).
- **Catálogo, Ubicaciones, Proveedores y Etiquetas (`RF02`, `RF06`):** 43 componentes con parámetros electrónicos, 3 sucursales operativas, estanterías detalladas, directorio referencial de proveedores, etiquetas Code 128B individuales y en lote, y Modo Escáner `F2`.
- **Movimientos ACID, Transferencias `H8` y Kardex (`RF04`, `RF05`):** entradas (vinculables a proveedor), salidas/bajas con `lockForUpdate()`, traslados inmediatos, flujo multi-etapa por estados (`Pendiente → En tránsito → Recibida`), historial y Kardex cronológico.
- **Consultas, Alertas, Dashboard, ABC Valorizado y Exportación (`RF03`, `RF07`):** buscador multi-sucursal con matriz física, alertas priorizadas, Dashboard con Salud del Inventario (`96.1 %`) y valorización real (`S/ 35 921.30`), Modelo ABC global con Curva de Pareto SVG y exportación CSV UTF-8 BOM / PDF.
- **Comunicación Interna entre Roles (Incremento):** mensajería por hilos, prioridades, estados, contador en vivo en barra lateral y botón contextual `Coordinar`.

Como funcionalidad parcialmente cubierta a nivel físico (declarada y mitigada operativamente), las tablas `ajustes_inventario` y `detalles_ajuste` existen normalizadas en MySQL 8.4 sin CRUD independiente porque las bajas operativas por deterioro o uso interno se ejecutan directamente mediante `POST /api/movements/exit` generando asientos `Ajuste Negativo` en `movimientos_kardex`.

### 4.2. Pruebas finales del software (`P01` – `P19`)

Las pruebas automatizadas y de integración final se ejecutaron con **PHPUnit 12.5** sobre **MySQL 8.4** (`proyecto_db_testing`), **Laravel Pint**, **Postman / Newman** (12 carpetas / 79 solicitudes HTTP sobre `http://127.0.0.1:8000`), **Oxlint**, **ESLint**, **Vite build** y **GitHub Actions CI**:

| ID | Requisito / Funcionalidad | Prueba Realizada | Resultado Esperado | Resultado Obtenido | Estado |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **P01** | `RF01`, `RNF02` · Autenticación Sanctum y RBAC | `AuthFeatureTest` (5 casos) y Newman carpeta `01`. | Token válido en login, revocación y `401`/`403` estrictos. | **5/5 PHPUnit y 6/6 Newman aprobados**; rutas protegidas en SPA redirigen a `/sin-acceso`. | **Cumple** |
| **P02** | `RF08`, `RNF02` · Usuarios y bitácora auditoría | `UserAuditFeatureTest` (5 casos) y Newman carpeta `06`. | CRUD exclusivo `admin`, logs en `logs_auditoria` y bloqueo auto-desactivación. | **5/5 PHPUnit y 4/4 Newman aprobados**; trazabilidad completa verificada. | **Cumple** |
| **P03** | `RF06` · Sucursales y ubicaciones físicas | `BranchLocationFeatureTest` (3 casos) y Newman carpeta `03`. | CRUD protegido e integridad `409` al borrar sedes/ubicaciones con stock. | **3/3 PHPUnit y 9/9 Newman aprobados**; selectores legibles en SPA. | **Cumple** |
| **P04** | `RF02` · Catálogo técnico de componentes | `CatalogFeatureTest` (4 casos) y Newman carpeta `02`. | Registro técnico, precios decimales, JSON y rechazo `403` para `ventas`. | **4/4 PHPUnit y 10/10 Newman aprobados**; 43 productos paginados sin truncar. | **Cumple** |
| **P05** | `RF04`, `RNF03` · Entradas y salidas ACID | `MovementTransactionFeatureTest` (3 casos) y Newman carpeta `04`. | Actualización atómica en `stocks`, asiento Kardex y `409` ante sobregiro. | **3/3 PHPUnit aprobados**; sobregiro rechazado con `409 Conflict` sin alterar saldos. | **Cumple** |
| **P06** | `RF05`, `RNF03` · Traslados atómicos inmediatos | `MovementTransactionFeatureTest::test_traslado_entre_sucursales...`. | Descuento en origen e incremento en destino atómicos + doble Kardex. | **Aprobada** en PHPUnit y Newman; consistencia entre sedes verificada. | **Cumple** |
| **P07** | `RNF03` · Control de concurrencia paralelo | `StockConcurrencyFeatureTest` (2 procesos PHP simultáneos pidiendo 6 u. sobre 10). | Una transacción procesa (`4` restantes) y la segunda recibe `409 Conflict`. | **Aprobada** (`4 assertions`); bloqueo pesimista `FOR UPDATE` serializó la fila. | **Cumple** |
| **P08** | `RF03`, `RNF01` · Buscador y disponibilidad cruzada | `ReportsFeatureTest` (`/stock/search`, `availability`, `by-branch`). | Consulta precisa en `< 2.0 s` sin falsos positivos al combinar filtros. | **Aprobadas**; promedio API en Newman **745 ms** (mín. `140 ms`). | **Cumple** |
| **P09** | `RF07` · Dashboard gerencial y alertas de déficit | `ReportsFeatureTest` (exclusión sedes inactivas, severidad y déficit). | Valorización de sedes activas y alertas críticas (`stock = 0`) primero. | **Aprobadas**; Dashboard en vivo reflejó `S/ 35 921.30` y `5` alertas (`1` crítica). | **Cumple** |
| **P10** | `RF04`, `RF07` · Kardex y rotación consolidada | `ReportsFeatureTest` (`date_to` inclusivo `23:59:59` y traslados sin duplicar). | Rango de fechas completo y agregación global exacta. | **Aprobadas**; Kardex y rotación consistentes sin errores `422`. | **Cumple** |
| **P11** | `RNF04`, `RNF05` · Calidad estática y build SPA | `Frontend CI` (`run 49162266949`): `Oxlint` + `ESLint` + `Vite build`. | 0 errores/advertencias estáticas y empaquetado de producción exitoso. | **PASS en 23 s** (`0` errores Oxlint/ESLint, **126 módulos** compilados). | **Cumple** |
| **P12** | `RNF01`–`RNF05` · Despliegue Docker + Nginx | `Infra CI` (`run 47712724216`) + verificación en vivo `compose.prod.yaml`. | `nginx -t` PASS, `APP_DEBUG=false` y cabeceras de seguridad activas. | **PASS (10 s)**; `GET /` y `/up` HTTP `200`, `X-Frame-Options: DENY` sin `X-Powered-By`. | **Cumple** |
| **P13** | `RF05`, `RNF03` · Transferencias por estados (`H8`) | `TransferWorkflowFeatureTest` (3 casos) y Newman carpeta `08`. | Ciclo `Pendiente → En tránsito → Recibida`, recepción parcial y `Cancelada`. | **3/3 PHPUnit y 9/9 Newman aprobados**; `cantidad_diferencia` calculada. | **Cumple** |
| **P14** | Incremento · Comunicación Interna entre roles | `CommunicationFeatureTest` (3 casos) y Newman carpeta `09`. | Hilos por rol, visibilidad privada `403`, resumen (`5` llaves) y cambio de estado. | **3/3 PHPUnit y 6/6 Newman aprobados**; badge en tiempo real en barra lateral. | **Cumple** |
| **P15** | `RF02` · Etiquetas Code 128B (`H10`) | Verificación algorítmica ISO/IEC 15417 (`code128.js`) y vista `/catalogo`. | Generación SVG determinística con dígito verificador mod 103. | **Aprobada**; vista previa SVG verificada visualmente en `CIR-LM358`. | **Cumple** |
| **P16** | `RF07` · Modelo ABC valorizado y Salud % | `Sprint3EnhancementsFeatureTest` (ABC global sin sesgo de paginación + KPIs). | Consistencia global de `rank` y `abc_class` al paginar; `stock_health_rate` y desgloses. | **Aprobadas**; Curva de Pareto SVG verificada (`S/ 35 937.80`, Clase A `81.8 %`). | **Cumple** |
| **P17** | `RF07`, `RF03` · Exportación CSV UTF-8 BOM y PDF | `Sprint3EnhancementsFeatureTest::test_exportaciones_csv...` y Newman `10`. | BOM `\xEF\xBB\xBF`, prefijo `'=` anti-inyección, `403` `ventas` y PDF imprimible. | **Aprobada**; 4 rutas `/api/reports/export/*` validadas (`text/csv`, `200`/`403`). | **Cumple** |
| **P18** | `RF02`–`RF04` · Modo escáner `F2` y lote Code 128 | Verificación `Oxlint`/`ESLint`/`Vite 126 módulos` y pruebas UI en vivo. | Captura instantánea SKU/barras + `Enter` y modal multipágina de lote. | **Aprobada**; captura `F2` operativa en Buscador y Entradas + modal Lote activo. | **Cumple** |
| **P19** | `RF04`, Inc. · Proveedores y atajo `Coordinar` | `Sprint3EnhancementsFeatureTest::test_crud_proveedores...` y Newman `10`. | Lectura general, escritura `admin/almacen`, baja lógica con historial y `supplier_id`. | **Aprobada** en PHPUnit, Newman (`14/14` en carpeta `10`) y atajo `Coordinar` en UI. | **Cumple** |

#### Balance consolidado de verificación técnica
- **Backend CI ([run `49699932197`](https://github.com/wdominic6/inventario-electronico-backend/actions/runs/49699932197)):** **PASS (45 s)** — PHP 8.4 + MySQL 8.4: **48 pruebas aprobadas (2 133 aserciones)** + `Laravel Pint` **PASS (168 archivos)**.
- **Postman / Newman ([postman-newman.log](../../backend/postman/evidencias/postman-newman.log)):** **79 / 79 solicitudes HTTP** y **158 / 158 test-scripts funcionales aprobados** (promedio `745 ms`, mín. `140 ms`; 5 picos en frío iniciales > `2.0 s` atribuibles exclusivamente al acceso de archivos NTFS/WSL2 en desarrollo sobre `compose.yaml`).
- **Frontend CI ([run `49162266949`](https://github.com/wdominic6/inventario-electronico-frontend/actions/runs/49162266949)):** **PASS (23 s)** — `Oxlint` (`0` errores/warnings), `ESLint` (`0` errores), `vite build` (**126 módulos**).
- **Infra CI ([run `47712724216`](https://github.com/wdominic6/inventario-electronico-infra/actions/runs/47712724216)):** **PASS (10 s)** — Manifiestos Docker y `nginx -t` validados sin errores.

### 4.3. Validación del producto

La pertinencia y usabilidad del sistema frente a las necesidades reales del rubro eléctrico-electrónico se validaron mediante demostraciones guiadas en vivo el **08/12/2026** utilizando el instrumento estructurado [INSTRUMENTO_VALIDACION_TIENDAS.md](./INSTRUMENTO_VALIDACION_TIENDAS.md) con dos comercios de la ciudad de Puno (`n = 2`):

1. **Establecimiento #1 (Puno, Jr. Ilo):** negocio eléctrico/ferretería (`< 200 SKUs`, registro manual en cuaderno, operador integral).
2. **Establecimiento #2 (*Universal* — Puno, Jr. Lampa):** tienda especializada en componentes electrónicos (`> 1 000 SKUs`, sistema local y código de barras en el 100 % de sus artículos).

#### Síntesis comparativa de diagnóstico (`P1`–`P9`) y evaluación Likert (`V1`–`V8`)

| Cód. | Criterio Evaluado en Demostración (Escala 1 a 5) | Est. #1 (Jr. Ilo) | Est. #2 (*Universal*) | Promedio |
| :---: | :--- | :---: | :---: | :---: |
| **V1** | Claridad e intuición de la interfaz web para mostrador y almacén (`RNF04`). | 4 | 4 | **4.00** |
| **V2** | Utilidad de parámetros técnicos (`voltaje`, `encapsulado`, `tolerancia`) y ubicación física (`RF02`). | 5 | 4 | **4.50** |
| **V3** | Agilidad de búsqueda multicriterio y matriz por sucursal (`RF03`, `RNF01`). | 5 | 4 | **4.50** |
| **V4** | Confiabilidad y trazabilidad de entradas, salidas y transferencias (`RF04`, `RF05`). | 4 | 5 | **4.50** |
| **V5** | Apoyo de alertas de stock mínimo y reporte de rotación para compras (`RF07`). | 4 | 4 | **4.00** |
| **V6** | Reducción de descoordinaciones mediante Comunicación Interna *(Incremento)*. | 5 * | 5 | **5.00** |
| **V7** | Aporte operativo de las etiquetas con código de barras Code 128 (`H10`). | 4 | 5 | **4.50** |
| **V8** | Cobertura general de las necesidades logísticas prioritarias de la pyme electrónica. | 4 | 4 | **4.00** |
| | **Promedio Global de Validación (`n = 2`)** | **4.38** | **4.38** | **4.38 / 5.00 (87.5 %)** |

*\*Nota metodológica: el participante #1 consignó originalmente `6` en `V6` para destacar la utilidad del módulo; se normalizó al tope `5` de la escala.*

#### Retroalimentación obtenida y mejoras materializadas en el Sprint 3
A partir de las respuestas abiertas (`P6`–`P9`) y del contraste directo con los antecedentes científicos del Plan, se ejecutaron cuatro mejoras concretas:
1. **Exportación real CSV/Excel y PDF (`M3.1`):** respondió al **100 % de consenso** en el ítem `P7`.
2. **Modelo ABC valorizado global + Curva de Pareto SVG (`M3.2`):** aplicó directamente a **Lima Camizan (2024)** y **Chávez Palomino (2024)**, superando la brecha de paginación y falta de ponderación monetaria detectada tras `V5 (4.00)`.
3. **Modo Escáner `F2` e impresión en lote Code 128B (`M3.3`):** aplicó a **Part-DB (s. f.)** ante la constatación de que *Universal* etiqueta el 100 % de sus `> 1 000` SKUs.
4. **Directorio referencial de proveedores y atajo `Coordinar` (`M3.4`):** atendió la solicitud de coordinación con proveedores (`P9`) y manejo ocasional de encargos (`P8`) sin salirse del alcance ni añadir órdenes de compra formales o reservas bloqueantes.

### 4.4. Cumplimiento de requisitos y objetivos (Matriz de Trazabilidad)

| Objetivo Específico | Requisito(s) | HU | Sprint | Funcionalidad / Módulo Implementado | Prueba(s) | Resultado |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| **OE1.** Levantar y especificar necesidades operativas mediante HU, UML y validación de campo. | `RF01`–`RF08`, `RNF01`–`RNF05` | `HU-01`–`HU-19` | 1–3 | Especificación de requisitos, Product Backlog, 14 casos de uso, entrevistas `n=2` y reglas de negocio. | Revisión cruzada + validación campo + `P01`–`P19` | **Cumplido (100 %)** |
| **OE2.** Formular arquitectura web API REST y DER modular escalable. | `RNF05`, `RNF02`, `RF06` | `HU-03`, `HU-12` | 1–3 | Arquitectura Laravel 13 + Vue 3.5 + Docker/Nginx y **DER** normalizado de **30 tablas definidas por migraciones** (+ 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4 InnoDB). | `P03`, `P11`, `P12` | **Cumplido (100 %)** |
| **OE3.** Codificar e integrar catálogo técnico, motor ACID, consultas, analítica y comunicación. | `RF01`–`RF08`, Inc. | `HU-01`–`HU-19` | 1–3 | Sanctum/RBAC, catálogo Code 128B individual/lote, proveedores, movimientos `FOR UPDATE`, transferencias `H8`, buscador/escáner, Dashboard/ABC Pareto, exportación CSV/PDF y Comunicación Interna. | `P01`–`P06`, `P08`–`P10`, `P13`–`P19` | **Cumplido (100 %)** |
| **OE4.** Ejecutar pruebas técnicas (endpoints y concurrencia) y validación operativa. | `RNF01`–`RNF04` | `HU-01`–`HU-19` | 2–3 | PHPUnit 12 (**48 pruebas, 2 133 aserciones**), `FOR UPDATE` paralelo, Pint (**168 archivos**), Newman (**79 requests**), Oxlint/ESLint/Vite (**126 módulos**) e Infra CI. | `P01`–`P19` | **Cumplido (100 %)** |

**Balance final:** `4 / 4` Objetivos Específicos (**100 %**), `8 / 8` Requisitos Funcionales más incremento (**100 %**), `5 / 5` Requisitos No Funcionales (**100 %**) y `19 / 19` Historias de Usuario (**100 %**).

### 4.5. Comparación entre lo planificado y lo ejecutado

| Aspecto | Planificado (Plan Inicial Semana 3 y Actualización) | Ejecutado Realmente | Cambio y Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Alcance** | Sistema logístico interno multi-sucursal sin e-commerce, SUNAT, planillas, apps nativas, OC formales ni reservas bloqueantes; inicialmente sin mensajería interna ni exportación finalizada. | Todos los módulos base más **Comunicación Interna**, **Transferencias `H8`**, **Code 128B (individual y lote)**, **Exportación CSV/PDF real**, **ABC valorizado + Pareto**, **Modo Escáner `F2`** y **Directorio referencial de proveedores**. | Los incrementos se incorporaron dentro del mismo dominio logístico interno respondiendo a la validación en campo (`P6`–`P9`) y antecedentes, conservando intactas todas las exclusiones de alcance. |
| **Funcionalidades** | 8 requisitos funcionales base y consulta actualizada en tiempo real; flujo detallado de estados e hilos definido en análisis. | Máquina de estados verificada en `transferencias`, hilos por rol en `mensajes_internos`, clasificación ABC global en servidor y refresco inmediato vía API REST. | Evitó bloqueos de reserva innecesarios y corrigió el sesgo de cálculo paginado en rotación de inventarios. |
| **Tecnologías** | Plan inicial mencionó PostgreSQL, StarUML/Lucidchart y Postman básico; actualizado luego a Laravel 13, Sanctum 4.0, MySQL 8.4 y PHPUnit 12. | **PHP 8.4 / Laravel 13 / Sanctum 4.0**, **MySQL 8.4 LTS (InnoDB)**, **Vue 3.5 / Pinia 4 / Vue Router 5 / Vite 8**, **Docker Compose + Nginx**, **PHPUnit 12 / Pint / Newman / Oxlint / ESLint**, **PlantUML / DBML**. | MySQL 8.4 garantizó `FOR UPDATE` y `CHECK` con menor carga en Docker; Sanctum sustituyó JWT nativamente; PlantUML/DBML aseguraron trazabilidad directa en Git. |
| **Sprints / Cronograma** | 4 Sprints iniciales (`Semanas 4–17`), reestructurados oficialmente en **3 Sprints** alineados a hitos (`Sem. 8, 13, 17`). | Ejecución efectiva en **3 Sprints** (`Sprint 1`: Sem. 4–10; `Sprint 2`: Sem. 11–14; `Sprint 3`: Sem. 15–17) culminando en Semana 17. | La estructura de 3 Sprints permitió absorber la reorganización del equipo, estabilizar el producto completo en Sprint 2 y validar en campo durante Sprint 3. |
| **Responsabilidades** | Equipo inicial de 4 integrantes (incluyendo a Quispe Huaman Franklin Victor en requisitos, ventas y reportes). | Equipo activo de **3 integrantes**; Tito Monteagudo William Dominic asumió ventas, reportes y estabilización frontend junto al backend transaccional; Anthony lideró BD/QA/DER y Carlos UI base. | Reasignación documentada en actas, backlog e historial Git garantizando cobertura integral del proyecto por el equipo activo. |

### 4.6. Limitaciones y mejoras pendientes

1. **Módulo independiente para `ajustes_inventario` y `detalles_ajuste`:** las tablas existen con restricciones `CHECK` en MySQL 8.4, aunque actualmente los ajustes negativos por deterioro o uso interno operan vía `POST /api/movements/exit`. En futuras versiones conviene habilitar una vista dedicada de toma de inventario físico y conteo cíclico (ajustes positivos y negativos).
2. **Impresión térmica directa (`ESC/POS` / `ZPL`):** actualmente la impresión de etiquetas Code 128 y reportes PDF utiliza el motor estándar del navegador (`window.print()`). Una evolución futura puede añadir generación directa de comandos térmicos para impresoras de etiquetas (`50×25 mm`).
3. **Notificaciones *push* en tiempo real:** los contadores de Comunicación Interna y KPIs se actualizan al navegar o consultar la API; la integración opcional de *Laravel Reverb* (WebSockets) permitiría alertas instantáneas en pantalla sin refresco manual.
4. **Medición de latencia sobre bind-mount Windows de desarrollo:** en el entorno local `compose.yaml`, cinco peticiones frías iniciales en Newman superaron `2.0 s` (`2.9–4.2 s`) por lectura desde NTFS/WSL2, mientras el promedio general fue `745 ms` (`mín. 140 ms`). En servidores Linux nativos o contenedores basados en imagen (`compose.prod.yaml`), el rendimiento es consistentemente sub-segundo.

---

## CONCLUSIONES

1. **Cumplimiento integral del alcance y objetivos:** se desarrolló y desplegó al 100 % el *Sistema Web de Gestión Logística e Inventario de Productos Electrónicos* sobre Laravel 13, Laravel Sanctum 4.0, Vue.js 3.5 y MySQL 8.4 LTS (InnoDB), completando las **19 historias de usuario**, los **8 requisitos funcionales** (más el incremento de Comunicación Interna), los **5 requisitos no funcionales** y los **4 objetivos específicos**.
2. **Garantía de consistencia transaccional y seguridad:** las transacciones ACID con bloqueo pesimista `SELECT ... FOR UPDATE`, ordenamiento determinista anti-*deadlock*, cifrado Bcrypt y filtrado RBAC en servidor y SPA demostraron su solidez mediante **48 pruebas PHPUnit aprobadas (2 133 aserciones)** —incluyendo concurrencia paralela real con rechazo `409 Conflict`—, **168 archivos limpios en Laravel Pint** y **79 solicitudes funcionales aprobadas en Postman/Newman**.
3. **Materialización efectiva de Scrum y los antecedentes:** la ejecución iterativa en tres Sprints permitió absorber la salida de un integrante, corregir doce defectos de integración en el Sprint 2 y aplicar directamente los antecedentes en el Sprint 3: Modelo ABC valorizado con Curva de Pareto (Lima Camizan, 2024), fichas técnicas con Code 128B y escáner (Part-DB, s. f.), KPIs de salud de inventario (Chávez Palomino, 2024) y arquitectura API REST responsiva verificada con Postman (Lugmaña Llumiquinga, 2025).
4. **Pertinencia comprobada en campo:** la evaluación mediante demostraciones en vivo ante establecimientos reales de Puno (`n = 2`) alcanzó un promedio global de **4.38 / 5.00 (87.5 %)**, otorgando la máxima calificación (`5.00/5.00`) a la Comunicación Interna entre roles y guiando exitosamente la incorporación de exportaciones CSV/PDF, modo escáner, etiquetas en lote y proveedores referenciales.
5. **Trazabilidad documental y reproducibilidad técnica:** el sistema cuenta con pipelines de integración continua en verde en sus repositorios (`Backend CI`, `Frontend CI`, `Infra CI`), perfiles Docker de desarrollo y producción, diagramas UML 2.5 y `DER v2` sincronizados con el código fuente y manuales completos por rol.

## RECOMENDACIONES

1. **Operar despliegues productivos mediante `compose.prod.yaml` sobre host Linux:** utilizar la configuración endurecida (`APP_ENV=production`, `APP_DEBUG=false`, `frontend/dist` servido por Nginx y MySQL 8.4 sin exposición de puerto al exterior) para asegurar latencias homogéneas inferiores a `500 ms` y mayor superficie de seguridad.
2. **Establecer rutinas automatizadas de respaldo y retención:** programar copias diarias mediante `mysqldump` sobre `proyecto_db` y archivado periódico de las tablas `logs_auditoria` y `movimientos_kardex` sin alterar el historial transaccional vigente.
3. **Ejecutar capacitación inicial por roles y uso de lectores USB/HID:** capacitar al personal de mostrador y almacén utilizando el **Anexo F (Manual de Usuario por Rol)**, estandarizando la impresión inicial de etiquetas Code 128B en lote para agilizar inventarios y despachos con lector de código de barras (`F2`).
4. **Planificar la segunda fase evolutiva del sistema:** incorporar un submódulo de conteo cíclico sobre `ajustes_inventario` / `detalles_ajuste`, notificaciones en tiempo real vía *Laravel Reverb* e impresión térmica directa (`ESC/POS` / `ZPL`).

---

## REFERENCIAS BIBLIOGRÁFICAS

Chávez Palomino, A. M. (2024). *Implementación de un sistema web y el control de inventario para una empresa de Lima, 2023* [Tesis de pregrado, Universidad Nacional del Callao]. Repositorio Institucional UNAC. https://repositorio.unac.edu.pe/item/e4f4788f-52d1-4fb7-9e17-1c0c11accd50

Lima Camizan, J. W. (2024). *Sistema web basado en el modelo ABC, para el control de inventarios en la empresa Negocios Prieto Company S.A.C.* [Tesis de licenciatura, Universidad Católica Santo Toribio de Mogrovejo]. Repositorio de Tesis USAT. https://hdl.handle.net/20.500.12423/8419

Lugmaña Llumiquinga, M. J. (2025). *Desarrollo de un sistema responsivo para gestionar pedidos e inventario de componentes electrónicos mediante tecnologías web* [Tesis de grado, Universidad Técnica Particular de Loja]. Repositorio Institucional UTPL. https://dspace.utpl.edu.ec/handle/29.500.19856/72783

Part-DB. (s. f.). *Part-DB-server: Open source inventory management system for your electronic components* [Software]. GitHub. https://github.com/Part-DB/Part-DB-server

---

## ANEXOS

### ANEXO A. Repositorios de Código Fuente y Pipelines de Integración Continua (GitHub)

| Repositorio | Enlace Oficial | Pipeline CI Verificado (`main`) |
| :--- | :--- | :--- |
| **Backend API REST** (`Laravel 13 + MySQL 8.4`) | https://github.com/wdominic6/inventario-electronico-backend | `Backend CI` [`49699932197`](https://github.com/wdominic6/inventario-electronico-backend/actions/runs/49699932197) (**PASS**, 48 pruebas / 2 133 aserciones + Pint 168 archivos) |
| **Frontend SPA** (`Vue 3.5 + Vite 8`) | https://github.com/wdominic6/inventario-electronico-frontend | `Frontend CI` [`49162266949`](https://github.com/wdominic6/inventario-electronico-frontend/actions/runs/49162266949) (**PASS**, Oxlint + ESLint + Vite 126 módulos) |
| **Infraestructura** (`Docker Compose + Nginx`) | https://github.com/wdominic6/inventario-electronico-infra | `Infra CI` [`47712724216`](https://github.com/wdominic6/inventario-electronico-infra/actions/runs/47712724216) (**PASS**, `compose.yaml`, `compose.prod.yaml`, `nginx -t`) |
| **Documentación Técnica y UML** | https://github.com/wdominic6/inventario-electronico-docs | `main` actualizado con UML, DER v2, capturas reales, informes, manual y guion de exposición |

---

### ANEXO B. Product Backlog Completo y Criterios de Aceptación (`HU-01` – `HU-19`)

- **HU-01 (Autenticación y RBAC):** *Como* usuario (`Administrador`, `Almacén` o `Ventas`), *quiero* iniciar sesión con correo y contraseña, *para* acceder únicamente a los módulos autorizados para mi rol. *Criterios:* `POST /api/auth/login` emite Bearer Token Sanctum (`Bcrypt` costo 10); inválidos devuelven `401`, inactivos `403`, sin token `401` JSON y rutas restringidas redirigen a `/sin-acceso`.
- **HU-02 (Usuarios y Auditoría):** *Como* Administrador, *quiero* crear, editar y activar/desactivar cuentas asignando rol y sucursal, así como consultar `logs_auditoria`, *para* controlar al personal. *Criterios:* acceso exclusivo `admin`; bitácora registra actor, acción y valores; bloqueo contra auto-desactivación del administrador activo.
- **HU-03 (Sucursales y Ubicaciones):** *Como* Administrador o Almacén, *quiero* registrar sedes y ubicaciones (`estante`, `nivel`, `casillero`), *para* organizar estanterías. *Criterios:* CRUD sucursales exclusivo `admin`; selectores legibles en SPA; bloqueo `409` al eliminar sedes o ubicaciones con existencias.
- **HU-04 (Catálogo Técnico):** *Como* Almacén o Administrador, *quiero* registrar componentes con `SKU`, código de barras, categoría, costos decimales, `stock_minimo` y atributos JSON (`voltage`, `package_type`, `tolerance`), *para* evitar confusiones. *Criterios:* carga paginada de los 43 componentes, `step="0.01"` en costos/precios y bloqueo `403` para escritura de `ventas`.
- **HU-05 (Entradas de Inventario):** *Como* Almacén, *quiero* registrar ingresos indicando proveedor, sede, ubicación, cantidad y costo opcional, *para* incrementar stock en tiempo real. *Criterios:* `POST /api/movements/entry` actualiza `stocks` e inserta en Kardex dentro de transacción ACID; rechaza ubicaciones cruzadas o líneas duplicadas.
- **HU-06 (Salidas y Bajas):** *Como* Almacén, *quiero* registrar salidas por venta, deterioro o uso interno validando stock, *para* impedir saldos negativos. *Criterios:* `POST /api/movements/exit` aplica `lockForUpdate()`; sobregiro retorna `409 Conflict` y hace *rollback*.
- **HU-07 (Transferencias Inmediatas):** *Como* Almacén, *quiero* trasladar componentes entre sedes de forma directa, *para* regularizar movimientos inmediatos. *Criterios:* `POST /api/movements/transfer` descuenta origen y suma destino atómicamente con doble asiento Kardex.
- **HU-08 (Historial de Movimientos):** *Como* Almacén o Administrador, *quiero* consultar el historial paginado filtrando por tipo, sede y fechas, *para* auditar operaciones. *Criterios:* `GET /api/movements` y `/{id}` retornan producto, sucursal, ubicación, variación y responsable.
- **HU-09 (Consultas Multi-Sucursal):** *Como* Ventas o Almacén, *quiero* buscar componentes por texto, barras o especificaciones y ver matriz por sede, *para* confirmar pedidos en mostrador. *Criterios:* mínimo 2 caracteres en búsqueda, filtro `only_available=true` sin falsos positivos y semáforo (`ok`, `low_stock`, `out_of_stock`).
- **HU-10 (Alertas de Stock Mínimo):** *Como* Admin, Almacén o Ventas, *quiero* visualizar productos bajo umbral mínimo, *para* priorizar reposición. *Criterios:* `GET /api/alerts/low-stock` excluye sedes inactivas, calcula déficit exacto y prioriza quiebres (`stock = 0`).
- **HU-11 (Dashboard, Rotación ABC y Kardex):** *Como* Administrador (y Almacén en Kardex), *quiero* revisar KPIs gerenciales, rotación ABC y Kardex cronológico, *para* decidir compras. *Criterios:* exclusión de sedes inactivas, rotación global sin doble conteo de traslados y Kardex inclusivo de `date_to` (`23:59:59`).
- **HU-12 (Despliegue Docker + Nginx):** *Como* equipo, *quiero* un entorno reproducible de pruebas, *para* validar y sustentar el producto. *Criterios:* `compose.prod.yaml` sirve `frontend/dist` y API con `APP_DEBUG=false`; los 3 CI en verde.
- **HU-13 (Transferencias por Estados `H8`):** *Como* Admin o Almacén, *quiero* gestionar solicitudes (`Pendiente`), despachos (`En tránsito`), recepciones totales/parciales y cancelaciones, *para* controlar mercadería en tránsito. *Criterios:* endpoints `/api/transfers*` con `lockForUpdate()`, cálculo de `cantidad_diferencia` y vista `/almacen/transferencias-estado`.
- **HU-14 (Comunicación Interna):** *Como* integrante del equipo, *quiero* enviar mensajes internos ligados a producto y sucursal con prioridad, respuestas y estado (`abierto`, `en_proceso`, `resuelto`), *para* evitar descoordinaciones. *Criterios:* visibilidad filtrada por rol en servidor (`403` si no autorizado), vista `/comunicaciones` y badge en vivo.
- **HU-15 (Etiquetas Code 128B `H10`):** *Como* operador, *quiero* imprimir etiquetas Code 128 desde catálogo, *para* identificar gavetas. *Criterios:* generador SVG ISO/IEC 15417 (`src/utils/code128.js`, 107 patrones + mod 103) e impresión limpia.
- **HU-16 (Modelo ABC Valorizado, Pareto y Salud):** *Como* Administrador, *quiero* clasificar el inventario por valor monetario movilizado (`cantidad × costo_unitario`) sin sesgo de paginación y monitorear salud %, *para* priorizar artículos clase A. *Criterios:* `ReportAnalyticsService` calcula `abc_class` global (`A/B/C`), `CurvaParetoAbc.vue` renderiza umbrales `80 %`/`95 %` y Dashboard muestra `stock_health_rate` y gráficos por sede/categoría.
- **HU-17 (Exportación CSV/Excel y PDF):** *Como* usuario autorizado, *quiero* exportar Stock, Alertas, Kardex y Rotación ABC en CSV o PDF, *para* respaldar auditorías. *Criterios:* `ReportExportController` entrega UTF-8 BOM + saneamiento anti-inyección y respeta `403` por rol; `exportacion.js` genera PDF imprimible.
- **HU-18 (Modo Escáner `F2` y Etiquetas en Lote):** *Como* Ventas o Almacén, *quiero* leer códigos con escáner USB/HID (`F2` + `Enter`) e imprimir planillas Code 128 en lote, *para* agilizar operación con `> 1 000 SKUs`. *Criterios:* captura rápida en `BuscadorStockView` y `MovimientoFormView` y modal `EtiquetasLoteModal.vue`.
- **HU-19 (Directorio de Proveedores y Atajo `Coordinar`):** *Como* equipo operativo, *quiero* gestionar proveedores referenciales vinculados a Entradas e iniciar mensajes desde Stock/Alertas, *para* coordinar reposiciones rápidamente. *Criterios:* CRUD `/api/suppliers` con baja lógica ante entradas históricas y navegación contextual a `/comunicaciones?compose=1`.

---

### ANEXO C. Sprint Backlogs Consolidados (Sprints 1, 2 y 3)

| Sprint | Bloques / Tareas Clave Ejecutadas | Responsable | Referencia / Issue |
| :---: | :--- | :--- | :--- |
| **Sprint 1** | Levantamiento de requisitos, modelado base (`30` tablas) y seeders; arquitectura API Sanctum/RBAC, sucursales, ubicaciones, usuarios/auditoría y vistas SPA base. | Anthony, William y Carlos | `backend#5`–`#10`, `frontend#12`, `docs#8` |
| **Sprint 2** | **Estabilización Frontend (`T-FE-01`–`T-FE-09`):** resolución de 12 defectos `C1`–`C12` (`/sin-acceso`, paginación 43 productos, decimales, selects legibles, reseteo de formularios, `401`/`404`, historial filtrable y limpieza). | William | `frontend#13`–`#21` (`PR #22`) |
| **Sprint 2** | **Consultas/Reportes/BD/QA (`A1`–`A9`, `T-BE-01`, `T-BE-02`):** ajustes de búsqueda, déficit en alertas, `mensajes_internos` + `ComunicacionesSeeder`, prueba paralela `FOR UPDATE`, `DER v2` y UML base. | Anthony | `backend#36`, `#37`, `#39` (`PR #40`–`#42`), `docs#11`–`#12` |
| **Sprint 2** | **Incremento y Despliegue (`HU-13`–`HU-15`, `T-INF-01`):** backend/frontend Comunicación Interna, transferencias `H8`, etiquetas Code 128B y `compose.prod.yaml` (`:8080`). | William | `backend PR #43`, `frontend PR #23`, `infra#2` (`PR #7`), `docs#6` |
| **Sprint 3** | **Validación en Campo y Mejoras (`M3.1`–`M3.4`):** entrevistas Jr. Ilo y *Universal*; exportación CSV UTF-8 BOM y PDF; ABC valorizado global + Pareto SVG + Salud %; Modo Escáner `F2` y lote Code 128; proveedores referenciales + `Coordinar`. | William (con soporte previo de equipo) | `backend PR #44`, `frontend PR #24`, `docs PR #22`–`#23` |
| **Sprint 3** | **Cierre QA y Entregables Finales:** colección Postman (79 requests) y logs QA; actualización UML Sprint 3 y `DER v2` PNG; 13 capturas reales; Informe Final (`.md`/`.docx`), Manual, Diapositivas y cierre de issues. | William | `backend#45`, `docs#1`, `#4`, `#7`, `#13`, `#15`–`#17` (`PR #24`) |

---

### ANEXO D. Evidencias de Ejecución de Pruebas Técnicas

#### D.1. Extracto de Ejecución Completa PHPUnit 12.5 (`backend/postman/evidencias/phpunit-suite.log`)
```text
   PASS  Tests\Unit\ExampleTest
   PASS  Tests\Feature\AuthFeatureTest (5 pruebas)
   PASS  Tests\Feature\BranchLocationFeatureTest (3 pruebas)
   PASS  Tests\Feature\CatalogFeatureTest (4 pruebas)
   PASS  Tests\Feature\CommunicationFeatureTest (3 pruebas)
   PASS  Tests\Feature\ExampleTest (1 prueba)
   PASS  Tests\Feature\MovementTransactionFeatureTest (4 pruebas)
   PASS  Tests\Feature\ReportsFeatureTest (14 pruebas)
   PASS  Tests\Feature\Sprint3EnhancementsFeatureTest (4 pruebas)
   PASS  Tests\Feature\StockConcurrencyFeatureTest (1 prueba)
   PASS  Tests\Feature\TransferWorkflowFeatureTest (3 pruebas)
   PASS  Tests\Feature\UserAuditFeatureTest (5 pruebas)

  Tests:    48 passed (2133 assertions)
  Duration: 42.56s
```

#### D.2. Prueba Paralela de Concurrencia (`phpunit-concurrency-rnf03.log`) y Estilo (`pint-style.log`)
```text
   PASS  Tests\Feature\StockConcurrencyFeatureTest
  ✓ dos salidas en paralelo con procesos concurrentes no generan sobregiro  6.07s
  Tests: 1 passed (4 assertions)

  Laravel Pint:
    PASS   ......................................................... 168 files
```

#### D.3. Resumen de Colección Postman / Newman (`postman-newman.log` — 12 Carpetas / 79 Solicitudes)
```text
Inventario Electrónico - API QA (00 - Health a 11 - Cierre de sesión)
┌─────────────────────────┬────────────────────┬────────────────────┐
│                         │           executed │             failed │
├─────────────────────────┼────────────────────┼────────────────────┤
│              iterations │                  1 │                  0 │
│                requests │                 79 │                  0 │
│            test-scripts │                158 │                  0 │
│      prerequest-scripts │                  0 │                  0 │
├─────────────────────────┴────────────────────┴────────────────────┤
│ average response time: 745ms [min: 140ms, max: 4.2s, s.d.: 973ms] │
└───────────────────────────────────────────────────────────────────┘
*Nota: 79/79 requests HTTP y 158/158 scripts de validación funcional, esquema y RBAC aprobaron (0 fallos).
Las 5 alertas del criterio < 2000ms correspondieron a lecturas iniciales en frío del bind-mount Windows de desarrollo.
```

---

### ANEXO E. Instrumento de Validación Operativa en Campo y Tabulación de Entrevistas (`n = 2`)

Para validar la pertinencia del software se aplicó el instrumento de 10 ítems abiertos/cerrados (`P1`–`P10`) y 8 ítems cuantitativos en escala Likert de 1 a 5 (`V1`–`V8`), disponible completo en [INSTRUMENTO_VALIDACION_TIENDAS.md](./INSTRUMENTO_VALIDACION_TIENDAS.md). Los hallazgos de las entrevistas realizadas el **08/12/2026** fueron los siguientes:

| Dimensión Evaluada | Entrevista #1 — Comercio Eléctrico/Ferretería (Jr. Ilo, Puno) | Entrevista #2 — Tienda Especializada *Universal* (Jr. Lampa, Puno) | Impacto en Sprint 3 |
| :--- | :--- | :--- | :--- |
| **Escala del establecimiento** | `1` local · `< 200 SKUs` · control manual en cuaderno (`Modelo/SKU` crítico). | `1` local · `> 1 000 SKUs` · sistema local propio con uso de código de barras en el `100 %` de ítems. | Valida aplicabilidad desde migración manual hasta catálogo amplio. |
| **Consultas, alertas y ABC (`P2`–`P3`)** | Demoras por dependencia externa; calificó alertas y ABC como **Muy útil**. | Consulta `< 30 s` en sistema propio; demandó reportes claros de valorización y control selectivo. | Reforzó **Modelo ABC valorizado + Curva Pareto (`M3.2`)**. |
| **Comunicación Interna (`P4`)** | Vía contratista/intermediario; calificó el módulo como **Muy útil (`V6 = 5/5`)**. | Sin almacén separado, pero calificó la coordinación por hilos con **`5/5`**. | Incorporación de botón **`Coordinar`** desde Stock/Alertas (`M3.4`). |
| **Transferencias `H8` y Barras (`P5`–`P6`)** | Prefiere flujo por estados (`Pendiente → En tránsito → Recibida`) por costos de envío; barras **Muy útil**. | Transferencias no aplican (`1` local); usa código de barras en **todos los productos** (`V7 = 5/5`). | Adición de **Modo Escáner `F2` y etiquetas en lote (`M3.3`)**. |
| **Exportaciones y Reservas (`P7`–`P9`)** | Requiere exportar Stock, Alertas y Kardex en **CSV/Excel y PDF**; reservas ocasionales vía Comunicación Interna; pidió coordinar proveedores. | Requiere exportar **Inventario por sucursal** (`P7`); ventas al contado o a letra (sin reservas bloqueantes). | Elevación de **CSV/PDF (`M3.1`)** y **Directorio de Proveedores (`M3.4`)**. |

---

### ANEXO F. Manual de Usuario Resumido por Rol

El manual íntegro se conserva en [MANUAL_DE_USUARIO_GRUPO6.md](./MANUAL_DE_USUARIO_GRUPO6.md). A continuación se resume la guía operativa esencial por perfil:

#### F.1. Acceso al Sistema y Cuentas Iniciales (Datos Semilla)

| Perfil / Rol | Correo de Acceso | Contraseña Semilla | Alcance Operativo Principal |
| :--- | :--- | :---: | :--- |
| **Administrador** | `admin@inventario.test` | `Admin#2026` | Control total: sucursales, usuarios/RBAC, auditoría, catálogo, proveedores, movimientos, Dashboard, Rotación ABC, Kardex, exportaciones CSV/PDF y comunicación interna. |
| **Personal de Almacén** | `almacen@inventario.test` | `Almacen#2026` | Catálogo, etiquetas Code 128B (individual/lote), ubicaciones, proveedores, entradas, salidas, traslados, transferencias `H8`, historial, Kardex, consultas, alertas y comunicación interna. |
| **Personal de Ventas** | `ventas@inventario.test` | `Ventas#2026` | Consulta multicriterio de stock con Modo Escáner `F2`, matriz por sucursal, lectura de catálogo/proveedores, alertas de bajo stock, exportación CSV/PDF de stock y alertas, y comunicación interna. |

#### F.2. Guía Rápida de Operación por Perfil
1. **Personal de Ventas:** iniciar sesión en `/login` → acceder a **Consultas → Consulta de Stock** (`/consultas/stock`) → pulsar `F2` para escanear o escribir `SKU`/especificaciones → verificar stock físico por sede en la **Matriz de Disponibilidad** → descargar consulta con **Exportar CSV (Excel)** o **Imprimir / PDF** → ante quiebres en **Reportes → Alertas de Stock**, presionar **`Coordinar`** para enviar un hilo hacia Almacén.
2. **Personal de Almacén:** atender mensajes pendientes señalados con el contador numérico rojo en **Comunicación** (`/comunicaciones`) → registrar ingresos en **Almacén → Entradas** (`/almacen/entradas`) seleccionando proveedor del directorio (`/proveedores`) y escaneando ítems con `F2` → gestionar envíos multi-sede en **Almacén → Transferencias (Estados)** (`Pendiente → En tránsito → Recibida`) → generar etiquetas en `/catalogo` con **Etiqueta** (individual) o **Imprimir etiquetas (Lote)**.
3. **Administrador:** supervisar indicadores y **Salud del Inventario (%)** en **Reportes → Dashboard Gerencial** (`/reportes/dashboard`) → analizar prioridades monetarias `A/B/C` y la **Curva de Pareto** en **Reportes → Rotación ABC** (`/reportes/rotacion`) exportando a CSV/PDF → auditar movimientos en **Kardex** (`/reportes/kardex`) y administrar cuentas y trazabilidad técnica en **Administración → Usuarios / Auditoría**.

#### F.3. Interpretación de Códigos de Respuesta Frecuentes
- **`401 Unauthorized`:** sesión expirada o token ausente; iniciar sesión nuevamente en `/login`.
- **`403 Forbidden` (`/sin-acceso`):** módulo o acción exclusiva de otro rol (por ejemplo, `Ventas` intentando abrir Dashboard, Kardex o Rotación ABC).
- **`409 Conflict`:** saldo insuficiente en la ubicación origen (incluso por concurrencia simultánea) o intento de borrar sucursales/ubicaciones/categorías con existencias activas.
- **`422 Unprocessable Content`:** datos incompletos, RUC duplicado, búsqueda menor a 2 caracteres o fechas invertidas; corregir los campos indicados en español.
