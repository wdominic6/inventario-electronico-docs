# Auditoría Técnica del Diagrama Entidad-Relación (DER)

**Fecha de auditoría:** 16 de diciembre de 2026  
**Repositorio auditado:** `Proyecto_ingenieria-software` (`backend/database/migrations/`, `backend/app/Models/`, `docs/`)  
**Motor:** MySQL 8.4 LTS (InnoDB) · **Backend:** Laravel 13 + Sanctum 4.0

---

## 1. Resolución de Conteo Real de Tablas (¿30 o 31?)

La auditoría programática sobre los **32 archivos de migración** en `backend/database/migrations/` confirma de forma inequívoca:

1. **30 tablas definidas por el proyecto** mediante `Schema::create(...)`:
   - **28 tablas de dominio** (incluyendo 3 tablas pivote M:N: `rol_permisos`, `categoria_atributos`, `producto_atributo_valores`, y la tabla incremental `mensajes_internos`).
   - **2 tablas de infraestructura de Laravel/Sanctum** con migración explícita (`sessions` y `personal_access_tokens`).
2. **2 migraciones `Schema::table(...)`** que no crean tablas nuevas sino columnas de contrato (`2026_11_14_180000_add_contract_fields_to_products_and_users.php` y `2026_11_14_180001_add_catalog_contract_codes.php`).
3. **1 tabla interna creada automáticamente por Laravel (`migrations`)** al ejecutar `php artisan migrate`.

**Conclusión exacta:** En el código fuente existen **30 tablas definidas por migraciones** (todas representadas en el DER), y al ejecutarse en MySQL `proyecto_db` muestra **31 tablas físicas** al sumar la tabla interna `migrations`.

---

## 2. Discrepancias e Inconsistencias Detectadas

| Hallazgo | Detalle | Impacto / Tratamiento |
| :--- | :--- | :--- |
| **Tablas sin modelo Eloquent dedicado (14 de 30)** | Existen 16 modelos en `backend/app/Models/`, mientras que 14 tablas (`rol_permisos`, `categoria_atributos`, `producto_atributo_valores`, `stock_minimos`, `entradas_inventario`, `detalles_entrada`, `salidas_inventario`, `detalles_salida`, `ajustes_inventario`, `detalles_ajuste`, `tipos_movimiento`, `movimientos_kardex`, `sessions`, `personal_access_tokens`) se manipulan mediante relaciones `belongsToMany`, `DB::table(...)` en `StockTransactionService`/`ReportController`/`AlertController`, o internamente por Laravel/Sanctum. | Normal y válido en arquitectura Laravel; todas las 30 tablas se incluyeron en el DER respetando las migraciones como fuente de verdad. |
| **Tablas `ajustes_inventario` y `detalles_ajuste` sin CRUD propio** | Existen en las migraciones y en MySQL 8.4, pero las bajas operativas se registran vía `POST /api/movements/exit` (`reason: damaged/internal_use`) generando `Ajuste Negativo` en `movimientos_kardex`. | Documentado e incluido en el DER porque las tablas existen físicamente en el esquema. |
| **FKs compuestas redundantes para visualización** | `stocks` y `movimientos_kardex` tienen tanto FKs individuales (`id_sucursal`, `id_ubicacion`) como una FK compuesta `(id_ubicacion, id_sucursal)` → `ubicaciones` para integridad referencial. | En el DER visual se representó el enlace limpio `ubicaciones → stocks` y `ubicaciones → movimientos_kardex` sin duplicar líneas paralelas redundantes. |
| **Relaciones múltiples entre el mismo par de tablas** | `transferencias` referencia 2 veces a `sucursales` (origen/destino) y 3 veces a `usuarios` (solicitante/aprobador/receptor); `mensajes_internos` referencia 2 veces a `usuarios` (remitente/destino). | Todas las columnas FK se muestran explícitamente dentro de cada entidad, consolidando un conector Crow's Foot etiquetado por par de entidades para evitar cruces redundantes. |

---

## 3. Limitaciones Transparentes del Servidor MCP `visual-paradigm` y Alternativas Aplicadas

Durante la exportación mediante el servidor MCP `visual-paradigm`:
1. **Archivo `.vpp`:** La herramienta MCP `export_diagram` admite únicamente los formatos `live`, `xmi` y `png` (no expone un comando de guardado directo a `.vpp`).
   - **Alternativa aplicada:** El diagrama `DER_v2_Proyecto_Inventario_MySQL84` quedó creado como **modelo nativo editable** dentro de la sesión viva de Visual Paradigm (`Proyecto`) y además se exportó el modelo editable estándar **`DER_Proyecto.xmi`** (XMI 2.1 nativo de Visual Paradigm). Para guardar el archivo `.vpp` binario en esta misma carpeta, basta presionar `Ctrl+S` en Visual Paradigm apuntando a `docs/uml/DER/DER_Proyecto.vpp`.
2. **Archivo `.svg`:** `export_diagram` no dispone de formato `svg`.
   - **Alternativa aplicada:** Se generó **`DER_Proyecto.svg`** en formato **SVG vectorial puro** (sin rasterización ni imágenes incrustadas), con notación Crow's Foot, 6 módulos diferenciados por color, las 30 tablas y las 50 relaciones verificadas, manteniendo nitidez total al hacer zoom.

---

## 4. Validación Final

| Verificación | Resultado |
| :--- | :---: |
| Total de tablas del DER coincide con migraciones (`30/30` tablas `Schema::create`) | ✅ Cumple |
| Tablas pivote incluidas (`rol_permisos`, `categoria_atributos`, `producto_atributo_valores`) | ✅ Cumple |
| PKs, FKs, `UNIQUE` y cardinalidades Crow's Foot verificadas | ✅ Cumple |
| Geometry Audit en Visual Paradigm (`DER_v2_Proyecto_Inventario_MySQL84`) | ✅ `overlaps=0`, `out_of_parent=0` (`4281×2291`) |
| Exportación `DER_Proyecto.png` desde Visual Paradigm | ✅ Verificado visualmente |
| Exportación `DER_Proyecto.xmi` (modelo editable XMI 2.1) desde Visual Paradigm | ✅ Generado y verificado |
| Exportación `DER_Proyecto.svg` (vectorial puro, sin rasterizar) | ✅ Generado y verificado |
| Limpieza de archivos DER antiguos en `docs/uml/` sin afectar otros UML ni código fuente | ✅ Cumple |
