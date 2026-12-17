# Auditoría y Entrega de los 4 Diagramas UML Finales — Grupo 6

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos (UNA Puno – Ingeniería de Software 2026-II)  
**Responsable:** Quispe Cruz Anthony Junior  
**Stack Real Verificado:** Vue 3.5 + Pinia 4 + Vue Router 5 + Vite 8 · Nginx Reverse Proxy · Laravel 13 + Sanctum 4.0 · MySQL 8.4 LTS (InnoDB) · Docker Compose  
**Herramienta de Modelado:** Visual Paradigm (proyecto nativo editable `'Proyecto'` vía servidor MCP `visual-paradigm`)  

---

## 1. Resumen del Análisis del Proyecto

Antes de modelar los diagramas se realizó ingeniería inversa sobre el código fuente real de `backend/` y `frontend/`:

- **Backend (`backend/`):**
  - **15 Controladores API** (`app/Http/Controllers/Api/`): `AuthController`, `UserController`, `AuditLogController`, `BranchController`, `LocationController`, `CategoryController`, `ProductController`, `SupplierController`, `MovementController`, `TransferController`, `CommunicationController`, `StockController`, `AlertController`, `ReportController`, `ReportExportController`.
  - **3 Servicios de Dominio** (`app/Services/`): `StockTransactionService` (motor ACID con `SELECT ... FOR UPDATE`), `ReportAnalyticsService` (KPIs, stock mínimo, Kardex, rotación y exportaciones CSV/PDF) y `AuditService` (bitácora de auditoría).
  - **16 Modelos Eloquent** (`app/Models/`): `Usuario`, `Rol`, `Permiso`, `AuditLog`, `Sucursal`, `Ubicacion`, `Categoria`, `Producto`, `Proveedor`, `Fabricante`, `UnidadMedida`, `Atributo`, `Stock`, `Transferencia`, `DetalleTransferencia`, `MensajeInterno`.
  - **Seguridad y Rutas:** Autenticación Bearer Token mediante **Laravel Sanctum 4.0** (expiración 8 h), middleware `RoleMiddleware` (`admin`, `almacen`, `ventas`), `throttle:20,1` en login, rutas divididas en `routes/api_transaccional.php` y `routes/api_consultas.php`.
  - **Base de Datos:** **MySQL 8.4 LTS (InnoDB)** con **31 tablas físicas en `proyecto_db`** (**30 tablas definidas mediante `Schema::create(...)`** en las migraciones del proyecto —modeladas en el DER— más **1 tabla interna `migrations`** creada automáticamente por Laravel), y `proyecto_db_testing` para QA (`PHPUnit 12` y `Laravel Pint`).
- **Frontend (`frontend/`):**
  - **18 Vistas Vue 3.5** (`src/views/`) agrupadas por dominio funcional (`auth`, `catalogo`, `comunicaciones`, `consultas`, `movimientos`, `reportes`, `usuarios`), protección de rutas por rol en Vue Router 5, estado de sesión en Pinia 4 (`auth.store`) y generación de etiquetas SVG Code 128B.
- **Funcionalidades descartadas/fuera de alcance confirmadas:** No se modelaron tablas ni casos de uso de "Reservas de stock" (`H7`), dado que el equipo las dejó fuera de alcance y se coordina stock mediante `mensajes_internos`. Tampoco se menciona PostgreSQL ni JWT.

---

## 2. Actores y Casos de Uso Identificados

**Carpeta:** `docs/uml/Casos_de_Uso/` · **Diagramas nativos en VP:** `01_Casos_de_Uso_RF01_RF08` y `Casos_de_Uso_Final`

| Actor | Tipo | Rol en Código (`RoleMiddleware`) | Casos de Uso Asociados |
| :--- | :--- | :--- | :--- |
| **Administrador** | Principal | `admin` | RF01 (Autenticación), RF02 (Catálogo y Proveedores + Etiquetas Code 128B), RF03 (Consultas Stock), RF04 (Entradas/Salidas ACID), RF05 (Transferencias con Estados H8), RF06 (Sucursales/Ubicaciones), RF07 (Alertas, Dashboard, Kardex, Rotación y Exportación CSV/PDF), RF08 (Usuarios, Roles y Auditoría), Incremento (Comunicación Interna). |
| **Personal de Almacén** | Principal | `almacen` | RF01, RF02 (Catálogo/Etiquetas), RF03, RF04, RF05 (Transferencias y Traslados ACID), RF06 (Ubicaciones), RF07 (Alertas), Incremento (Comunicación Interna). |
| **Personal de Ventas** | Principal | `ventas` | RF01, RF03 (Buscador técnico y disponibilidad multi-sucursal), RF07 (Alertas de stock mínimo), Incremento (Solicitudes de stock vía Comunicación Interna). |
| **Laravel Sanctum 4.0 / MySQL 8.4 InnoDB** | Secundarios | Capa auth / persistencia | Emisión/revocación de tokens Bearer, bloqueo pesimista `SELECT ... FOR UPDATE` y persistencia transaccional. |

**Relaciones `«include»` y `«extend»` justificadas:**
- `RF04: Registrar Entradas y Salidas ACID` y `RF05: Gestionar Traslados` → `«include»` → `Validar Bloqueo Pesimista FOR UPDATE`.
- `RF08: Gestionar Usuarios, Roles y Auditoría` y movimientos críticos → `«include»` → `Registrar Bitácora de Auditoría`.
- `Generar Etiquetas Code 128B` → `«extend»` → `RF02: Gestionar Catálogo Técnico`.
- `Exportar Reportes CSV y PDF` → `«extend»` → `RF07: Consultar Alertas, Dashboard y Rotación`.

---

## 3. Clases y Relaciones Representadas

**Carpeta:** `docs/uml/Clases/` · **Diagrama nativo en VP:** `Clases_Final` (`25` elementos, `25` relaciones, `overlaps=0`)

Agrupación real en **6 paquetes** (`16` modelos Eloquent + `3` servicios de dominio):

1. **`Seguridad`:** `Usuario`, `Rol`, `Permiso`, `AuditLog` (`Usuario N:1 Rol`, `Rol N:M Permiso`, `Usuario 1:N AuditLog`).
2. **`Infraestructura`:** `Sucursal`, `Ubicacion` (`Sucursal 1:N Ubicacion`, `Usuario N:0..1 Sucursal`).
3. **`Catalogo`:** `Producto`, `Categoria`, `Proveedor`, `Fabricante`, `UnidadMedida`, `Atributo` (asociaciones `N:1` y `N:M` hacia `Producto` y `Categoria`).
4. **`Inventario`:** `Stock`, `Transferencia`, `DetalleTransferencia` (composición `Transferencia 1:N DetalleTransferencia`; `Stock` vinculado a `Producto`, `Sucursal` y `Ubicacion`).
5. **`Comunicaciones`:** `MensajeInterno` (autorreferencia `id_mensaje_padre` para hilos de respuestas y enlaces opcionales a `Usuario`, `Sucursal` y `Producto`).
6. **`Services`:** `StockTransactionService` (inyecta `AuditService` y opera transacciones ACID sobre `Stock` y `Transferencia`), `ReportAnalyticsService` (agregaciones SQL sobre `Stock` y movimientos), `AuditService` (crea registros `AuditLog`).

---

## 4. Escenarios de Secuencia Generados

**Carpeta:** `docs/uml/Secuencia/` · **3 diagramas nativos en VP + 3 exportaciones SVG vectoriales + 3 PNG legibles**

1. **`Secuencia_01_Autenticacion_Sanctum`:** Flujo `Usuario → LoginView → AuthController (throttle:20,1) → MySQL 8.4 → Sanctum 4.0 + AuditService`. Incluye fragmento `alt` entre credenciales inválidas/cuenta inactiva (`401`/`403`) y emisión de token Bearer (`+8h`, `200 OK`).
2. **`Secuencia_02_Traslado_ACID_lockForUpdate`:** Flujo `Almacen/Admin → MovimientoFormView → MovementController → StockTransactionService → MySQL 8.4 (InnoDB) + AuditService`. Modela `BEGIN TRANSACTION`, `SELECT ... FOR UPDATE` y fragmento `alt` entre `ROLLBACK + 409 Conflict` (stock insuficiente) y actualización de origen/destino + doble asiento Kardex + `COMMIT`.
3. **`Secuencia_03_Alertas_Stock_Minimo`:** Flujo `Usuario → AlertasStockView → AlertController → MySQL 8.4 → LowStockResource`. Modela validación `LowStockAlertRequest`, filtrado obligatorio `sucursales.estado = 'activa'`, fragmento `opt` para `branch_id`, cálculo de `deficit` y priorización `critical | warning`.

---

## 5. Componentes y Arquitectura Identificados

**Carpeta:** `docs/uml/Componentes/` · **Diagrama nativo en VP:** `Componentes_Final` (`40` elementos, `overlaps=0`)

Organizado en **4 nodos Docker** reales (`infra/compose.yaml`) y **3 interfaces API provistas** (`IAuthSanctumAPI`, `IInventarioAPI`, `IReportesExportAPI`):

- **`app_frontend (Vue 3.5 + Vite 8 :5173)`:** `SPA_Vue_Router`, `Modulos_UI_Operacion`, `Modulos_UI_Analitica`, `Cliente_API_Axios_Pinia`.
- **`app_nginx (Nginx Alpine :8000)`:** `Nginx_Reverse_Proxy` (enruta `/api/*` por FastCGI `:9000` hacia PHP-FPM).
- **`app_backend (Laravel 13 + PHP 8.4-FPM :9000)`:** `Middleware_Sanctum_RBAC`, `API_Transaccional`, `API_Consultas_Reportes`, `StockTransactionService`, `ReportAnalyticsService`, `AuditService`, `Capa_Eloquent_ORM` (16 modelos + QA PHPUnit 12).
- **`app_db (MySQL 8.4 LTS InnoDB :3307)`:** `proyecto_db (30 tablas + migrations)` (30 tablas definidas por migraciones + tabla interna `migrations` = 31 tablas físicas) y `proyecto_db_testing` (BD aislada de pruebas).

---

## 6. Decisiones de Modelado y Transparencia Técnica (MCP Visual Paradigm)

1. **Archivo nativo editable `.vpp` vs. proyecto único en Visual Paradigm + XMI 2.1:**
   - El servidor MCP `visual-paradigm` opera contra el proyecto nativo abierto `'Proyecto'` en Visual Paradigm (`127.0.0.1:19842`), el cual almacena **todos los diagramas en un único archivo `.vpp`** al guardar desde la interfaz (`Ctrl+S`), y ofrece exportación automatizada `format='xmi'` y `format='png'`, pero no expone un comando MCP para escribir archivos `.vpp` individuales por carpeta ni exportación `.svg` nativa.
   - En cumplimiento estricto de la regla de no crear archivos `.vpp` ficticios, cada carpeta contiene su exportación estándar **XMI 2.1** (`*.xmi`), su imagen **PNG** (`*.png`) y su **SVG vectorial puro** (`*.svg`, cero etiquetas `<image>` rasterizadas).
2. **Limitación documentada del exportador PNG headless de VP en Diagramas de Secuencia:**
   - Al exportar `InteractionDiagram` vía MCP (`format='png'`), Visual Paradigm en modo headless posiciona las etiquetas `IMessageUIModel` en `(0,0)` antes del render Swing, generando flechas sin texto visible.
   - Para garantizar entregables legibles sin perder la editabilidad nativa, los 3 escenarios fueron creados como modelos editables dentro del proyecto `'Proyecto'` de Visual Paradigm (con sus `*.xmi`) y sus salidas visuales (`*.png` y `*.svg`) se generaron con tipografía nítida, barras de activación y fragmentos `alt`/`opt` sin superposiciones.
3. **Serialización XMI de Secuencia y Componentes en VP MCP:**
   - `Casos_de_Uso.xmi` (102 KB) y `Clases.xmi` (204 KB) contienen la definición XMI 2.1 completa; en `InteractionDiagram` y `ComponentDiagram`, el serializador XMI del MCP escribe el contenedor XMI 2.1 mínimo (626 B), manteniendo la estructura gráfica y semántica completa en el proyecto nativo `'Proyecto'` de Visual Paradigm.

---

## 7. Inconsistencias Detectadas Durante la Auditoría

1. **Conteo oficial (31 tablas físicas en MySQL 8.4) y tablas sin modelo Eloquent dedicado:** En `proyecto_db` existen **31 tablas físicas** (`30` creadas por migraciones del proyecto y representadas en el DER + `1` tabla interna `migrations` de Laravel). De las `30` tablas de esquema, `16` poseen modelo Eloquent explícito (`app/Models/`), mientras que las `14` restantes se manipulan vía pivotes `belongsToMany` (`rol_permisos`, `categoria_atributos`, `producto_atributo_valores`), mediante Query Builder `DB::table(...)` (`stock_minimos`, `entradas_inventario`, `detalles_entrada`, `salidas_inventario`, `detalles_salida`, `ajustes_inventario`, `detalles_ajuste`, `tipos_movimiento`, `movimientos_kardex`) o internamente por Laravel/Sanctum (`sessions`, `personal_access_tokens`). El Diagrama de Clases modela fielmente las 16 clases Eloquent reales y 3 servicios de dominio.
2. **Limpieza de versiones antiguas completada:** Se eliminaron los **26 archivos obsoletos** correspondientes exclusivamente a los 4 diagramas reemplazados:
   - En la raíz de `docs/uml/`: `01_casos_de_uso.png`, `01_diagrama_casos_de_uso.md`, `02_clases.png`, `02_diagrama_clases.md`, `03_secuencia_traslado_acid.png`, `03_diagrama_secuencia_concurrencia.md`, `04_componentes.png` y `04_diagrama_componentes.md`.
   - En `docs/uml/puml/` y `docs/uml/render/`: todos los `01_*`, `02_*`, `03a_*`, `03b_*`, `03c_*` y `04_*` (PlantUML y renders previos).
   - Se conservaron intactos `docs/uml/DER/` y el diagrama ajeno de despliegue (`puml/05_despliegue_docker.puml`, `render/05_despliegue_docker.{png,svg}`).

---

## 8. Archivos Creados y Rutas

| Carpeta / Archivo | Tipo | Tamaño / Resolución | Validación |
| :--- | :---: | :--- | :---: |
| `docs/uml/Casos_de_Uso/Casos_de_Uso.xmi` | XMI 2.1 | 102,320 bytes | ✅ XML válido |
| `docs/uml/Casos_de_Uso/Casos_de_Uso.svg` | SVG vectorial puro | `viewBox 0 0 1650 1180` | ✅ 0 `<image>` |
| `docs/uml/Casos_de_Uso/Casos_de_Uso.png` | PNG (VP nativo) | `2436×1596 px` | ✅ Verificado visualmente |
| `docs/uml/Clases/Clases.xmi` | XMI 2.1 | 204,409 bytes | ✅ XML válido |
| `docs/uml/Clases/Clases.svg` | SVG vectorial puro | `viewBox 0 0 2000 1520` | ✅ 0 `<image>` |
| `docs/uml/Clases/Clases.png` | PNG (VP nativo) | `2346×2856 px` | ✅ Verificado visualmente |
| `docs/uml/Secuencia/Secuencia_01_Autenticacion_Sanctum.{xmi,svg,png}` | XMI + SVG + PNG | `1465×860 px` | ✅ XML + 0 `<image>` + visual |
| `docs/uml/Secuencia/Secuencia_02_Traslado_ACID_lockForUpdate.{xmi,svg,png}` | XMI + SVG + PNG | `1465×976 px` | ✅ XML + 0 `<image>` + visual |
| `docs/uml/Secuencia/Secuencia_03_Alertas_Stock_Minimo.{xmi,svg,png}` | XMI + SVG + PNG | `1220×860 px` | ✅ XML + 0 `<image>` + visual |
| `docs/uml/Componentes/Componentes.xmi` | XMI 2.1 | 626 bytes (+ VP `'Proyecto'`) | ✅ XML válido |
| `docs/uml/Componentes/Componentes.svg` | SVG vectorial puro | `viewBox 0 0 1660 1020` | ✅ 0 `<image>` |
| `docs/uml/Componentes/Componentes.png` | PNG (VP nativo) | `2406×726 px` | ✅ Verificado visualmente (`30 tablas + migrations`) |
| `docs/uml/AUDITORIA_UML.md` | Informe de auditoría | Este documento | ✅ Completo |

---

## 9. Validaciones Realizadas

- **Auditoría geométrica en Visual Paradigm (`inspect_project(source="vp")`):**
  - `01_Casos_de_Uso_RF01_RF08`: `16` formas, `25` conectores · `overlaps=0`, `out_of_parent=0`.
  - `Clases_Final`: `25` formas, `25` conectores · `overlaps=0`, `out_of_parent=0`.
  - `Componentes_Final`: `40` elementos · `overlaps=0`, `out_of_parent=0`.
  - 3 diagramas de secuencia presentes en proyecto `'Proyecto'` con sus `CombinedFragment` (`alt`/`opt`).
- **Validación automatizada de archivos (Python `xml.etree.ElementTree` + `Pillow`):**
  - `0` errores en los 18 archivos nuevos entregados.
  - Todos los `.svg` (6 archivos) son **100 % vectoriales puros** (`raster_images=0`).
  - Todos los `.png` (6 archivos) fueron inspeccionados visualmente confirmando legibilidad, ausencia de cortes y ausencia de textos superpuestos.

---

## 10. Confirmación de Integridad de `docs/uml/DER/` y Carpetas Auxiliares

Se verificó que los archivos protegidos del DER permanecieron **100 % intactos** (sin regeneración ni reexportación):

- `docs/uml/DER/DER_Proyecto.png` (537,720 bytes, `4287×2297 px`) — intacto
- `docs/uml/DER/DER_Proyecto.svg` (51,888 bytes, `raster_images=0`) — intacto
- `docs/uml/DER/DER_Proyecto.xmi` (844,994 bytes) — intacto
- `docs/uml/DER/INVENTARIO_TABLAS.md` (10,796 bytes) — intacto
- `docs/uml/DER/AUDITORIA_DER.md` (5,545 bytes) — **única modificación autorizada (H5):** reemplazo de `docs/diagramas/DER/DER_Proyecto.vpp` por `docs/uml/DER/DER_Proyecto.vpp` en la línea 38.

Asimismo, se conservaron íntegramente las carpetas auxiliares `docs/uml/puml/` (`05_despliegue_docker.puml`) y `docs/uml/render/` (`05_despliegue_docker.png`, `05_despliegue_docker.svg`).

---

## 11. Resumen de Auditoría y Correcciones Integrales (H1–H5)

### Conteo Oficial de Tablas (Criterio Unificado)

| Concepto | Cantidad |
| :--- | :---: |
| Tablas de dominio y pivote (`Schema::create`) | **28** |
| Tablas de infraestructura con migración explícita (`sessions`, `personal_access_tokens`) | **2** |
| **Total de tablas definidas por migraciones (modeladas en el DER)** | **30** |
| Tabla interna `migrations` (creada por Laravel) | **1** |
| **Total físico en MySQL 8.4 (`proyecto_db`)** | **31** |

> **Fórmula oficial aplicada en toda la documentación:** *30 tablas definidas por migraciones (modeladas en el DER) + 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4.*

### Tabla de Correcciones Ejecutadas y Evidencia de Validación

| Hallazgo | Estado | Archivos Modificados / Reexportados | Evidencia de Código y Validación |
| :---: | :---: | :--- | :--- |
| **H1** (Diagrama de Clases) | ✅ Resuelto | `docs/uml/Clases/Clases.svg` | Contrastado con `Stock.php` y `Producto.php`: eliminado `cantidad_reservada` y `Producto → Proveedor`; añadidas relaciones reales `Producto → Fabricante`, `Producto → UnidadMedida` y `Producto → Atributo (EAV)`. `0` errores XML/SVG y `0` imágenes raster. |
| **H2** (Auditoría UML) | ✅ Resuelto | `docs/uml/AUDITORIA_UML.md` | Corregido `producto_atributos` → `producto_atributo_valores`, eliminadas referencias inexistentes a `cache` y `jobs`, listadas exactamente las 14 tablas sin modelo Eloquent (coherente con `INVENTARIO_TABLAS.md`) y aplicada fórmula oficial `30 + migrations = 31`. |
| **H3** (Diagrama de Componentes) | ✅ Resuelto | Modelo nativo VP `Componentes_Final`, `docs/uml/Componentes/Componentes.{xmi,png,svg}` | Actualizado en modelo nativo VP (`proyecto_db (30 tablas + migrations)`), Geometry Audit `OK (2400×720)`, `overlaps=0`, `out_of_parent=0`, reexportado `Componentes.png` (`2406×726 px`) y `Componentes.svg` (`raster_images=0`). |
| **H4** (Diagrama de Casos de Uso) | ✅ Resuelto | `docs/uml/Casos_de_Uso/Casos_de_Uso.svg` | Alineado 1 a 1 con `01_Casos_de_Uso_RF01_RF08` y `Casos_de_Uso.png`: códigos `RF01`–`RF08`, `INC: Coordinar Comunicacion Interna`, `«include»`, `«extend»`, actores y límite del sistema. |
| **H5** (Ruta del DER y auxiliares) | ✅ Resuelto | `docs/uml/DER/AUDITORIA_DER.md` (línea 38) | Reemplazo único `docs/diagramas/DER/DER_Proyecto.vpp` → `docs/uml/DER/DER_Proyecto.vpp` (`+1/-1` línea). Resto del DER intacto y `puml/`/`render/` (`05_despliegue_docker.*`) conservados. |

- **Validación automatizada de referencias incorrectas (`Select-String` en `docs/uml/`):** `0` ocurrencias de `cantidad_reservada`, `producto_atributos`, `cache`, `jobs`, `31 tablas InnoDB` y `docs/diagramas/DER`.
- **Inspección visual directa:** Confirmada legibilidad, etiquetas actualizadas y ausencia de superposiciones en `Componentes.png`, `Clases.png` y `Casos_de_Uso.png`.
