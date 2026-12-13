# Diagrama Entidad-Relación (DER v2) — Sistema de Gestión Logística e Inventario

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos (Grupo 6 – UNA Puno, Ingeniería de Software 2026-II)  
**Motor de Base de Datos:** MySQL 8.4 LTS (motor transaccional **InnoDB** con soporte ACID y bloqueo pesimista `SELECT ... FOR UPDATE`)  
**Autenticación:** Laravel Sanctum 4.0 (tokens Bearer en `personal_access_tokens`)  
**Total de tablas en `proyecto_db`:** **31 tablas** (28 tablas de dominio + `personal_access_tokens` + `sessions` + `migrations`).

---

## 1. Diagrama Entidad-Relación Completo (Mermaid `erDiagram`)

> **Nota:** El gráfico Mermaid resume las **28 tablas de dominio** y los atributos de las 10 entidades núcleo. El esquema íntegro de las **31 tablas** (incluyendo `personal_access_tokens`, `sessions` y `migrations`) con todos sus índices y restricciones `CHECK` se encuentra en `DER_v2_Logistica_Inventario.dbml` y `DER_v2_Logistica_Inventario.pdf`.

```mermaid
erDiagram
    roles ||--o{ rol_permisos : "tiene"
    permisos ||--o{ rol_permisos : "asignado_a"
    roles ||--o{ usuarios : "define_rol"
    sucursales ||--o{ usuarios : "asigna_sede"
    usuarios ||--o{ logs_auditoria : "genera"

    sucursales ||--o{ ubicaciones : "contiene"
    sucursales ||--o{ stocks : "almacena"
    sucursales ||--o{ stock_minimos : "configura"
    ubicaciones ||--o{ stocks : "ubica"

    categorias ||--o{ productos : "clasifica"
    fabricantes ||--o{ productos : "fabrica"
    unidades_medida ||--o{ productos : "mide"
    categorias ||--o{ categoria_atributos : "define"
    atributos ||--o{ categoria_atributos : "pertenece_a"
    productos ||--o{ producto_atributo_valores : "posee"
    atributos ||--o{ producto_atributo_valores : "especifica"
    productos ||--o{ stocks : "tiene_stock"
    productos ||--o{ stock_minimos : "tiene_umbral"

    proveedores ||--o{ entradas_inventario : "abastece"
    sucursales ||--o{ entradas_inventario : "recibe"
    usuarios ||--o{ entradas_inventario : "registra"
    entradas_inventario ||--o{ detalles_entrada : "detalla"
    productos ||--o{ detalles_entrada : "ingresa"
    ubicaciones ||--o{ detalles_entrada : "destina"

    sucursales ||--o{ salidas_inventario : "despacha"
    usuarios ||--o{ salidas_inventario : "registra"
    salidas_inventario ||--o{ detalles_salida : "detalla"
    productos ||--o{ detalles_salida : "egresa"
    ubicaciones ||--o{ detalles_salida : "retira_de"

    sucursales ||--o{ ajustes_inventario : "ajusta"
    usuarios ||--o{ ajustes_inventario : "registra"
    ajustes_inventario ||--o{ detalles_ajuste : "detalla"
    productos ||--o{ detalles_ajuste : "corrige"
    ubicaciones ||--o{ detalles_ajuste : "en_ubicacion"

    sucursales ||--o{ transferencias : "origen_destino"
    usuarios ||--o{ transferencias : "solicita_aprueba_recibe"
    transferencias ||--o{ detalles_transferencia : "detalla"
    productos ||--o{ detalles_transferencia : "traslada"
    ubicaciones ||--o{ detalles_transferencia : "ubicacion_origen_destino"

    tipos_movimiento ||--o{ movimientos_kardex : "tipifica"
    productos ||--o{ movimientos_kardex : "traza"
    sucursales ||--o{ movimientos_kardex : "en_sede"
    ubicaciones ||--o{ movimientos_kardex : "en_estante"
    usuarios ||--o{ movimientos_kardex : "ejecuta"
    entradas_inventario ||--o{ movimientos_kardex : "origina_entrada"
    salidas_inventario ||--o{ movimientos_kardex : "origina_salida"
    ajustes_inventario ||--o{ movimientos_kardex : "origina_ajuste"
    transferencias ||--o{ movimientos_kardex : "origina_transferencia"

    usuarios ||--o{ mensajes_internos : "remite_o_recibe"
    sucursales ||--o{ mensajes_internos : "contextualiza_sede"
    productos ||--o{ mensajes_internos : "referencia_producto"
    mensajes_internos ||--o{ mensajes_internos : "responde_hilo"

    usuarios {
        bigint id_usuario PK
        bigint id_rol FK
        bigint id_sucursal FK
        varchar nombre
        varchar apellido
        varchar email UK
        varchar password_hash
        varchar estado
        timestamp ultimo_acceso
    }

    sucursales {
        bigint id_sucursal PK
        varchar codigo UK
        varchar nombre_sucursal
        varchar direccion
        varchar telefono
        varchar estado
    }

    ubicaciones {
        bigint id_ubicacion PK
        varchar codigo UK
        bigint id_sucursal FK
        varchar estante
        varchar nivel
        varchar casillero
        varchar estado
    }

    categorias {
        bigint id_categoria PK
        varchar nombre_categoria UK
        varchar prefijo_codigo UK
        text descripcion
    }

    productos {
        bigint id_producto PK
        bigint id_categoria FK
        bigint id_fabricante FK
        bigint id_unidad FK
        varchar codigo UK
        varchar codigo_barras UK
        varchar nombre
        varchar marca
        int stock_minimo
        decimal costo_unitario
        decimal precio_unitario
        varchar encapsulado
        varchar voltaje_operacion
        varchar tolerancia
        json especificaciones_extra
        varchar estado
    }

    stocks {
        bigint id_stock PK
        bigint id_producto FK
        bigint id_sucursal FK
        bigint id_ubicacion FK
        int cantidad
    }

    stock_minimos {
        bigint id_stock_minimo PK
        bigint id_producto FK
        bigint id_sucursal FK
        int stock_minimo
    }

    transferencias {
        bigint id_transferencia PK
        varchar codigo_transferencia UK
        bigint id_sucursal_origen FK
        bigint id_sucursal_destino FK
        bigint id_usuario_solicitante FK
        bigint id_usuario_aprobador FK
        bigint id_usuario_receptor FK
        varchar estado
        varchar estado_logistico
        timestamp fecha_solicitud
        timestamp fecha_despacho
        timestamp fecha_recepcion
    }

    movimientos_kardex {
        bigint id_movimiento_kardex PK
        bigint id_producto FK
        bigint id_sucursal FK
        bigint id_ubicacion FK
        bigint id_usuario FK
        bigint id_tipo_movimiento FK
        int cantidad
        int stock_anterior
        int stock_resultante
        timestamp fecha_hora
    }

    mensajes_internos {
        bigint id_mensaje PK
        bigint id_usuario_remitente FK
        varchar rol_destino
        bigint id_usuario_destino FK
        bigint id_sucursal FK
        bigint id_producto FK
        varchar categoria
        varchar prioridad
        varchar asunto
        text contenido
        varchar estado
        bigint id_mensaje_padre FK
        timestamp created_at
    }
```

---

## 2. Inventario de las 31 Tablas Reales en MySQL 8.4 (`proyecto_db`)

| # | Dominio | Tabla | Propósito y claves principales |
| :---: | :--- | :--- | :--- |
| 1 | Seguridad y Acceso | `roles` | Catálogo de roles (`Administrador`, `Almacén`, `Ventas`). |
| 2 | Seguridad y Acceso | `permisos` | Catálogo de permisos granulares del sistema. |
| 3 | Seguridad y Acceso | `rol_permisos` | Relación M:N entre `roles` y `permisos`. |
| 4 | Seguridad y Acceso | `usuarios` | Cuentas autenticadas con `id_rol` y `id_sucursal` (FK). |
| 5 | Seguridad y Acceso | `logs_auditoria` | Bitácora inmutable de acciones críticas (`valores_anteriores`/`valores_nuevos` JSON). |
| 6 | Seguridad y Acceso | `personal_access_tokens` | Tokens Bearer emitidos por **Laravel Sanctum 4.0**. |
| 7 | Seguridad y Acceso | `sessions` | Sesiones administrativas del framework Laravel 13. |
| 8 | Infraestructura Física | `sucursales` | Sedes/almacenes con `codigo` único (`SUC-PUN`, `SUC-JUL`, `SUC-AQP`). |
| 9 | Infraestructura Física | `ubicaciones` | Posiciones físicas (`codigo` único, `estante`, `nivel`, `casillero`) por sucursal. |
| 10 | Catálogo Técnico | `proveedores` | Proveedores de componentes electrónicos para entradas de compra. |
| 11 | Catálogo Técnico | `fabricantes` | Marcas/fabricantes de componentes (Yageo, Espressif, STMicroelectronics, etc.). |
| 12 | Catálogo Técnico | `unidades_medida` | Unidades de control (`Unidad`, `Paquete`). |
| 13 | Catálogo Técnico | `categorias` | Clasificación técnica con `prefijo_codigo` único (`RES`, `MCU`, `SEN`, etc.). |
| 14 | Catálogo Técnico | `atributos` | Definición de parámetros técnicos dinámicos (modelo EAV). |
| 15 | Catálogo Técnico | `categoria_atributos` | Atributos obligatorios u opcionales asociados a cada categoría. |
| 16 | Catálogo Técnico | `productos` | SKU, `codigo_barras`, `marca`, `costo_unitario`, `precio_unitario`, `stock_minimo`, `especificaciones_extra` JSON. |
| 17 | Catálogo Técnico | `producto_atributo_valores` | Valores tipados (`valor_texto`, `valor_numero`, `valor_booleano`) con `CHECK` de exclusividad. |
| 18 | Existencias y Alertas | `stocks` | Stock vigente por `(id_producto, id_sucursal, id_ubicacion)` con bloqueo `FOR UPDATE`. |
| 19 | Existencias y Alertas | `stock_minimos` | Umbral mínimo de reposición configurado por producto y sucursal (RF07). |
| 20 | Movimientos Logísticos | `entradas_inventario` | Cabecera de recepciones de compra o abastecimiento. |
| 21 | Movimientos Logísticos | `detalles_entrada` | Líneas de ingreso con `cantidad` y `costo_unitario`. |
| 22 | Movimientos Logísticos | `salidas_inventario` | Cabecera de salidas por venta, merma o uso interno. |
| 23 | Movimientos Logísticos | `detalles_salida` | Líneas de despacho por producto y ubicación física. |
| 24 | Movimientos Logísticos | `ajustes_inventario` | Cabecera de ajustes positivos/negativos por conteo físico. |
| 25 | Movimientos Logísticos | `detalles_ajuste` | Registro de `cantidad_ajustada` y `tipo_ajuste` (`Positivo` / `Negativo`). |
| 26 | Movimientos Logísticos | `transferencias` | Ciclo completo de estados (`estado`, `estado_logistico`, aprobador, receptor y fechas). |
| 27 | Movimientos Logísticos | `detalles_transferencia` | Cantidades `solicitada`, `enviada`, `recibida`, `diferencia` y `motivo_diferencia`. |
| 28 | Trazabilidad Kardex | `tipos_movimiento` | Catálogo de tipos con `factor` (`+1` / `-1`). |
| 29 | Trazabilidad Kardex | `movimientos_kardex` | Historial cronológico inmutable con `stock_anterior` y `stock_resultante`. |
| 30 | Comunicación Interna | `mensajes_internos` | **(Incremento)** Hilos de comunicación entre roles con FKs a `usuarios`, `sucursales`, `productos` y autorreferencia `id_mensaje_padre`. |
| 31 | Control de Esquema | `migrations` | Registro interno de migraciones aplicadas por Laravel 13. |

---

## 3. Verificación Visual en DBeaver
Para contrastar el DER v2 directamente contra la instancia MySQL 8.4 en Docker:
1. Conectar en DBeaver a `127.0.0.1:3307`, base de datos `proyecto_db`, usuario `equipo_user` (propiedades del driver: `allowPublicKeyRetrieval=true`, `useSSL=false`).
2. Desplegar `proyecto_db → Tables` y abrir la pestaña **ER Diagram** para verificar visualmente las 31 tablas y todas las llaves foráneas.
