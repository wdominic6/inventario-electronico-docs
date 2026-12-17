# Inventario Completo de Tablas Verificadas — Base de Datos `proyecto_db`

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos (Grupo 6 – UNA Puno)  
**Motor:** MySQL 8.4 LTS (InnoDB) · **Framework:** Laravel 13 + Sanctum 4.0  
**Fuente auditada:** 32 archivos de migración en `backend/database/migrations/` y 16 modelos Eloquent en `backend/app/Models/`.

## Conteo Oficial Verificado
- **Tablas definidas por migraciones del proyecto (`Schema::create`):** **30 tablas** (28 tablas de dominio + `sessions` + `personal_access_tokens`).
- **Tabla interna generada automáticamente por Laravel:** `migrations` (**+1 tabla**).
- **Total físico en MySQL (`SHOW TABLES`):** **31 tablas**.
- **Tablas pivote / intermedias (M:N) identificadas (3):** `rol_permisos`, `categoria_atributos`, `producto_atributo_valores`.

---

## 1. Inventario Detallado de las 30 Tablas de Migraciones

### Módulo 1 — Seguridad, RBAC, Auditoría y Sanctum (7 tablas)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | `roles` | `id_rol` | — | `nombre_rol` (`varchar(50) UNIQUE`), `descripcion` (`text`) | `Rol` |
| 2 | `permisos` | `id_permiso` | — | `nombre_permiso` (`varchar(100) UNIQUE`), `descripcion` (`text`) | `Permiso` |
| 3 | `rol_permisos` *(pivote)* | `(id_rol, id_permiso)` | `id_rol` → `roles` (`CASCADE`), `id_permiso` → `permisos` (`CASCADE`) | Relación M:N roles–permisos | *(pivote en `Rol`)* |
| 4 | `usuarios` | `id_usuario` | `id_rol` → `roles`, `id_sucursal` → `sucursales` (`SET NULL`) | `nombre`, `apellido`, `email` (`UNIQUE`), `password_hash`, `estado` (`CHECK: activo/inactivo/bloqueado`), `ultimo_acceso`, `timestamps` | `Usuario` |
| 5 | `logs_auditoria` | `id_log` | `id_usuario` → `usuarios` | `accion`, `tabla_afectada`, `registro_id`, `valores_anteriores` (`json`), `valores_nuevos` (`json`), `ip_address`, `user_agent`, `fecha_hora` | `AuditLog` |
| 6 | `sessions` | `id` (`varchar(255)`) | — | `user_id`, `ip_address`, `user_agent`, `payload` (`longtext`), `last_activity` | *(Laravel interno)* |
| 7 | `personal_access_tokens` | `id` | — *(polimórfica `tokenable`)* | `tokenable_type`, `tokenable_id`, `name`, `token` (`varchar(64) UNIQUE`), `abilities`, `last_used_at`, `expires_at`, `timestamps` | *(Sanctum interno)* |

### Módulo 2 — Infraestructura Física y Proveedores (3 tablas)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 8 | `sucursales` | `id_sucursal` | — | `codigo` (`varchar(30) UNIQUE`), `nombre_sucursal`, `direccion`, `telefono`, `estado` (`CHECK: activa/inactiva/mantenimiento`) | `Sucursal` |
| 9 | `ubicaciones` | `id_ubicacion` | `id_sucursal` → `sucursales` (`CASCADE`) | `codigo` (`varchar(50) UNIQUE`), `estante`, `nivel`, `casillero`, `estado` (`CHECK`), `UQ(id_sucursal, estante, nivel, casillero)`, `UQ(id_ubicacion, id_sucursal)` | `Ubicacion` |
| 10 | `proveedores` | `id_proveedor` | — | `razon_social`, `ruc` (`UNIQUE`), `contacto`, `telefono`, `email`, `direccion`, `estado` (`CHECK: activo/inactivo`), `created_at` | `Proveedor` |

### Módulo 3 — Catálogo Técnico de Componentes Electrónicos y EAV (7 tablas)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 11 | `fabricantes` | `id_fabricante` | — | `nombre` (`varchar(100) UNIQUE`), `pais_origen` | `Fabricante` |
| 12 | `unidades_medida` | `id_unidad` | — | `nombre` (`UNIQUE`), `abreviatura` (`UNIQUE`) | `UnidadMedida` |
| 13 | `categorias` | `id_categoria` | — | `nombre_categoria` (`UNIQUE`), `prefijo_codigo` (`UNIQUE`), `descripcion` | `Categoria` |
| 14 | `atributos` | `id_atributo` | — | `nombre_atributo` (`UNIQUE`), `tipo_dato` (`CHECK: texto/numero/booleano/lista`), `unidad_medida` | `Atributo` |
| 15 | `categoria_atributos` *(pivote)* | `(id_categoria, id_atributo)` | `id_categoria` → `categorias` (`CASCADE`), `id_atributo` → `atributos` (`CASCADE`) | `es_obligatorio` (`boolean DEFAULT false`) | *(pivote en `Categoria`)* |
| 16 | `productos` | `id_producto` | `id_categoria` → `categorias`, `id_fabricante` → `fabricantes`, `id_unidad` → `unidades_medida` | `codigo` (`UNIQUE`), `codigo_barras` (`UNIQUE`), `nombre`, `marca`, `stock_minimo`, `costo_unitario`, `precio_unitario` (`decimal(12,2)`), `modelo`, `encapsulado`, `voltaje_operacion`, `tolerancia`, `especificaciones_extra` (`json`), `estado` (`CHECK`), `FULLTEXT(nombre, modelo)` | `Producto` |
| 17 | `producto_atributo_valores` *(pivote EAV)* | `(id_producto, id_atributo)` | `id_producto` → `productos` (`CASCADE`), `id_atributo` → `atributos` (`CASCADE`) | `valor_texto`, `valor_numero` (`decimal(12,4)`), `valor_booleano`; `CHECK` exactamente 1 columna de valor no nula | *(pivote en `Producto`)* |

### Módulo 4 — Existencias en Tiempo Real y Alertas (2 tablas)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 18 | `stocks` | `id_stock` | `id_producto` → `productos` (`CASCADE`), `id_sucursal` → `sucursales`, `id_ubicacion` → `ubicaciones`, FK compuesta `(id_ubicacion, id_sucursal)` → `ubicaciones` (`CASCADE`) | `cantidad` (`int CHECK >= 0`, bloqueo `FOR UPDATE`), `UQ(id_producto, id_sucursal, id_ubicacion)`, `timestamps` | `Stock` |
| 19 | `stock_minimos` | `id_stock_minimo` | `id_producto` → `productos` (`CASCADE`), `id_sucursal` → `sucursales` (`CASCADE`) | `stock_minimo` (`int CHECK >= 0`), `UQ(id_producto, id_sucursal)`, `timestamps` | *(vía `DB::table`)* |

### Módulo 5 — Movimientos Logísticos, Transferencias y Kardex (10 tablas)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 20 | `entradas_inventario` | `id_entrada` | `id_sucursal` → `sucursales`, `id_proveedor` → `proveedores`, `id_usuario` → `usuarios` | `codigo_entrada` (`UNIQUE`), `fecha_entrada`, `estado` (`CHECK: Pendiente/Completado/Anulado`), `observacion` | *(vía `DB::table`)* |
| 21 | `detalles_entrada` | `id_detalle` | `id_entrada` → `entradas_inventario` (`CASCADE`), `id_producto` → `productos`, `id_ubicacion` → `ubicaciones` | `cantidad` (`CHECK > 0`), `costo_unitario` (`CHECK >= 0`), `UQ(id_entrada, id_producto, id_ubicacion)` | *(vía `DB::table`)* |
| 22 | `salidas_inventario` | `id_salida` | `id_sucursal` → `sucursales`, `id_usuario` → `usuarios` | `codigo_salida` (`UNIQUE`), `cliente_referencia`, `fecha_salida`, `estado` (`CHECK: Completado/Anulado`), `observacion` | *(vía `DB::table`)* |
| 23 | `detalles_salida` | `id_detalle` | `id_salida` → `salidas_inventario` (`CASCADE`), `id_producto` → `productos`, `id_ubicacion` → `ubicaciones` | `cantidad` (`CHECK > 0`), `UQ(id_salida, id_producto, id_ubicacion)` | *(vía `DB::table`)* |
| 24 | `ajustes_inventario` | `id_ajuste` | `id_sucursal` → `sucursales`, `id_usuario` → `usuarios` | `codigo_ajuste` (`UNIQUE`), `motivo`, `fecha_ajuste`, `estado` (`CHECK: Pendiente/Aplicado/Rechazado`) | *(vía `DB::table`)* |
| 25 | `detalles_ajuste` | `id_detalle` | `id_ajuste` → `ajustes_inventario` (`CASCADE`), `id_producto` → `productos`, `id_ubicacion` → `ubicaciones` | `cantidad_ajustada` (`CHECK > 0`), `tipo_ajuste` (`CHECK: Positivo/Negativo`), `UQ(id_ajuste, id_producto, id_ubicacion)` | *(vía `DB::table`)* |
| 26 | `transferencias` | `id_transferencia` | `id_sucursal_origen/destino` → `sucursales`, `id_usuario_solicitante/aprobador/receptor` → `usuarios` | `codigo_transferencia` (`UNIQUE`), `estado` (`CHECK`), `estado_logistico` (`CHECK`), `fecha_solicitud/despacho/recepcion`, `CHECK(origen <> destino)` | `Transferencia` |
| 27 | `detalles_transferencia` | `id_detalle` | `id_transferencia` → `transferencias` (`CASCADE`), `id_producto` → `productos`, `id_ubicacion_origen/destino` → `ubicaciones` | `cantidad_solicitada/enviada/recibida/diferencia` (`CHECK`), `motivo_diferencia`, `UQ(id_transferencia, id_producto, id_ubicacion_origen)` | `DetalleTransferencia` |
| 28 | `tipos_movimiento` | `id_tipo_movimiento` | — | `nombre_tipo` (`UNIQUE`), `factor` (`CHECK IN (-1, 1)`) | *(vía `DB::table`)* |
| 29 | `movimientos_kardex` | `id_movimiento_kardex` | `id_producto`, `id_sucursal`, `id_ubicacion`, `id_usuario`, `id_tipo_movimiento`, `id_entrada`, `id_salida`, `id_ajuste`, `id_transferencia`, FK compuesta `(id_ubicacion, id_sucursal)` | `cantidad` (`> 0`), `stock_anterior` (`>= 0`), `stock_resultante` (`>= 0`), `CHECK` exactamente 1 FK de documento origen no nula | *(vía `DB::table`)* |

### Módulo 6 — Comunicación Interna entre Roles — Incremento (1 tabla)

| # | Tabla | PK | FKs | Columnas clave y restricciones | Modelo Eloquent |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 30 | `mensajes_internos` | `id_mensaje` | `id_usuario_remitente/destino` → `usuarios`, `id_sucursal` → `sucursales`, `id_producto` → `productos`, `id_mensaje_padre` → `mensajes_internos` (`CASCADE`) | `rol_destino` (`CHECK`), `categoria` (`CHECK`), `prioridad` (`CHECK`), `asunto`, `contenido`, `estado` (`CHECK`), `timestamps` | `MensajeInterno` |

> **Tabla #31 en MySQL (sistema Laravel):** `migrations` (`id`, `migration`, `batch`) — creada automáticamente por el framework al ejecutar `php artisan migrate`; no corresponde a una entidad de dominio del DER.

---

## 2. Resumen de Relaciones Verificadas (50 relaciones no redundantes en el DER)
- **Seguridad (5):** `roles→rol_permisos`, `permisos→rol_permisos`, `roles→usuarios`, `sucursales→usuarios`, `usuarios→logs_auditoria`.
- **Sedes (1):** `sucursales→ubicaciones`.
- **Catálogo EAV (7):** `categorias→categoria_atributos`, `atributos→categoria_atributos`, `categorias→productos`, `fabricantes→productos`, `unidades_medida→productos`, `productos→producto_atributo_valores`, `atributos→producto_atributo_valores`.
- **Existencias y Alertas (4):** `productos→stocks`, `ubicaciones→stocks`, `productos→stock_minimos`, `sucursales→stock_minimos`.
- **Movimientos y Transferencias (21):** Entradas (`sucursales`, `proveedores`, `usuarios`, `detalles_entrada` con `productos` y `ubicaciones`), Salidas (`sucursales`, `usuarios`, `detalles_salida`), Ajustes (`sucursales`, `usuarios`, `detalles_ajuste`) y Transferencias (`sucursales`, `usuarios`, `detalles_transferencia`).
- **Kardex (8):** `productos`, `ubicaciones`, `usuarios`, `tipos_movimiento`, `entradas_inventario`, `salidas_inventario`, `ajustes_inventario`, `transferencias` → `movimientos_kardex`.
- **Comunicación Interna (4):** `usuarios`, `sucursales`, `productos` y autorreferencia `mensajes_internos→mensajes_internos`.
