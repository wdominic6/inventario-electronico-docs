# Plan Técnico de Base de Datos, DER v2 y QA – Sprint 2 e Incremento

**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos (Grupo 6 – UNA Puno)  
**Para:** Quispe Cruz Anthony Junior (Encargado de Base de Datos, Consultas y QA)  
**De:** Tito Monteagudo William Dominic  
**Motor:** MySQL 8.4 LTS (InnoDB) · **Backend:** Laravel 13 + Sanctum 4.0 · **Pruebas:** PHPUnit 12 + Pint + Postman  

---

## 1. Resumen Ejecutivo: Qué Cambia y Qué No Cambia en Base de Datos

Para el cierre del **Sprint 2** y el **Incremento** (Sistema de Comunicación Interna entre roles), la base de datos `proyecto_db` pasa de **30 a 31 tablas** mediante **una sola migración nueva** (`mensajes_internos`). El resto de mejoras aprobadas reutiliza por completo el esquema ya existente en MySQL 8.4:

| Mejora / Módulo | Impacto en Base de Datos | Tablas Afectadas | Acción Requerida en BD |
| :--- | :---: | :--- | :--- |
| **Sistema de Comunicación Interna (Incremento)** | **+1 tabla nueva** | `mensajes_internos` (FK a `usuarios`, `sucursales`, `productos` y autorreferencia) | Crear migración `2026_12_08_000001_create_mensajes_internos_table.php` y seeder `ComunicacionesSeeder`. |
| **Flujo de Estados en Transferencias (`H8`)** | **0 migraciones** | `transferencias` y `detalles_transferencia` | Ninguna: las tablas ya cuentan con `estado`, `estado_logistico`, `CHECK` constraints, fechas y usuarios aprobador/receptor. |
| **Etiquetado de Código de Barras (`H10`)** | **0 cambios** | `productos` | Ninguna: se generan etiquetas SVG Code 128B en el frontend usando `productos.codigo_barras` y `productos.codigo`. |
| **Reservas de Stock (`H7`)** | **Fuera de alcance** | — | No se crea tabla; el rol Ventas consulta stock en tiempo real y coordina despachos con Almacén mediante `mensajes_internos`. |
| **Exportaciones (CSV / PDF)** | **0 cambios** | — | Solo se incorpora en la planificación del proyecto (sin cambios en esquema). |

---

## 2. Diseño Exacto de la Nueva Tabla `mensajes_internos`

Permite la comunicación operativa entre **Ventas**, **Almacén** y **Administrador** (solicitudes de stock, consultas de venta, coordinación de traslados y avisos generales), con soporte para hilos de respuestas y trazabilidad por sucursal o componente electrónico.

### 2.1 Estructura de Columnas y Restricciones

| Columna | Tipo MySQL 8.4 | Nulo | Default | Relación / Restricción |
| :--- | :--- | :---: | :---: | :--- |
| `id_mensaje` | `BIGINT UNSIGNED` | No | Auto-increment | `PRIMARY KEY` |
| `id_usuario_remitente` | `BIGINT UNSIGNED` | No | — | `FOREIGN KEY` → `usuarios(id_usuario)` |
| `rol_destino` | `VARCHAR(30)` | No | `'todos'` | `CHECK (rol_destino IN ('todos', 'admin', 'almacen', 'ventas'))` |
| `id_usuario_destino` | `BIGINT UNSIGNED` | Sí | `NULL` | `FOREIGN KEY` → `usuarios(id_usuario)` *(opcional para mensajes directos)* |
| `id_sucursal` | `BIGINT UNSIGNED` | Sí | `NULL` | `FOREIGN KEY` → `sucursales(id_sucursal)` *(contexto opcional de sede)* |
| `id_producto` | `BIGINT UNSIGNED` | Sí | `NULL` | `FOREIGN KEY` → `productos(id_producto)` *(componente electrónico opcional)* |
| `categoria` | `VARCHAR(40)` | No | `'aviso_general'` | `CHECK (categoria IN ('solicitud_stock', 'consulta_venta', 'coordinacion_traslado', 'aviso_general'))` |
| `prioridad` | `VARCHAR(20)` | No | `'normal'` | `CHECK (prioridad IN ('normal', 'alta', 'urgente'))` |
| `asunto` | `VARCHAR(150)` | No | — | Asunto breve del hilo |
| `contenido` | `TEXT` | No | — | Cuerpo del mensaje o respuesta |
| `estado` | `VARCHAR(20)` | No | `'abierto'` | `CHECK (estado IN ('abierto', 'en_proceso', 'resuelto'))` |
| `id_mensaje_padre` | `BIGINT UNSIGNED` | Sí | `NULL` | `FOREIGN KEY` → `mensajes_internos(id_mensaje)` `ON DELETE CASCADE` *(respuestas en hilo)* |
| `created_at`, `updated_at` | `TIMESTAMP` | Sí | `NULL` | Timestamps estándar de Laravel |

### 2.2 Índices Recomendados
- `(rol_destino, estado)` — bandeja filtrada por rol destinatario y estado del hilo.
- `(id_usuario_destino, estado)` — bandeja de mensajes dirigidos a un usuario específico.
- `(id_mensaje_padre)` — carga rápida de respuestas dentro de un hilo.
- `(id_sucursal)`, `(id_producto)` y `(created_at)` — filtros operativos por sede, componente y orden cronológico.

### 2.3 Código de Migración Listo para Laravel 13
Archivo: `backend/database/migrations/2026_12_08_000001_create_mensajes_internos_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('mensajes_internos', function (Blueprint $table) {
            $table->id('id_mensaje');
            $table->foreignId('id_usuario_remitente')->constrained('usuarios', 'id_usuario');
            $table->string('rol_destino', 30)->default('todos');
            $table->foreignId('id_usuario_destino')->nullable()->constrained('usuarios', 'id_usuario');
            $table->foreignId('id_sucursal')->nullable()->constrained('sucursales', 'id_sucursal');
            $table->foreignId('id_producto')->nullable()->constrained('productos', 'id_producto');
            $table->string('categoria', 40)->default('aviso_general');
            $table->string('prioridad', 20)->default('normal');
            $table->string('asunto', 150);
            $table->text('contenido');
            $table->string('estado', 20)->default('abierto');
            $table->foreignId('id_mensaje_padre')->nullable()
                ->constrained('mensajes_internos', 'id_mensaje')
                ->onDelete('cascade');
            $table->timestamps();

            $table->index(['rol_destino', 'estado']);
            $table->index(['id_usuario_destino', 'estado']);
            $table->index('id_mensaje_padre');
            $table->index('id_sucursal');
            $table->index('id_producto');
            $table->index('created_at');
        });

        DB::statement("ALTER TABLE mensajes_internos ADD CONSTRAINT chk_msg_rol_destino CHECK (rol_destino IN ('todos', 'admin', 'almacen', 'ventas'))");
        DB::statement("ALTER TABLE mensajes_internos ADD CONSTRAINT chk_msg_categoria CHECK (categoria IN ('solicitud_stock', 'consulta_venta', 'coordinacion_traslado', 'aviso_general'))");
        DB::statement("ALTER TABLE mensajes_internos ADD CONSTRAINT chk_msg_prioridad CHECK (prioridad IN ('normal', 'alta', 'urgente'))");
        DB::statement("ALTER TABLE mensajes_internos ADD CONSTRAINT chk_msg_estado CHECK (estado IN ('abierto', 'en_proceso', 'resuelto'))");
    }

    public function down(): void
    {
        Schema::dropIfExists('mensajes_internos');
    }
};
```

### 2.4 Datos Semilla Sugeridos (`ComunicacionesSeeder`)
Crear `backend/database/seeders/ComunicacionesSeeder.php` (y llamarlo al final de `DatabaseSeeder.php`) con **3 hilos iniciales realistas** para la demostración en vivo:
1. **Hilo 1 (`solicitud_stock`, prioridad `alta`, estado `abierto`):** `ventas@inventario.test` → `almacen` (sucursal `SUC-PUN`, producto `MOD-RELE-5V-1CH` u otro con stock crítico) solicitando reposición o confirmación física en estantería.
2. **Hilo 2 (`coordinacion_traslado`, prioridad `normal`, estado `en_proceso`):** `almacen@inventario.test` → `admin` (sucursal `SUC-JUL`) coordinando el despacho de traslado entre Juliaca y Puno, con 1 respuesta registrada (`id_mensaje_padre` apuntando al hilo).
3. **Hilo 3 (`aviso_general`, prioridad `normal`, estado `resuelto`):** `admin@inventario.test` → `todos` anunciando actualización semanal de inventario mínimo y revisión de estanterías, con respuesta de confirmación.

---

## 3. Esquema Confirmado para Estados de Transferencias (`H8` — 0 Migraciones)

Las migraciones `2026_11_08_060706_create_transferencias_table.php` y `2026_11_08_060707_create_detalles_transferencia_table.php` ya contienen todas las columnas y restricciones `CHECK` necesarias para gestionar el ciclo completo sin tocar el esquema:

- **`transferencias.estado`:** `'Pendiente'`, `'Aprobada'`, `'Rechazada'`, `'Cancelada'`
- **`transferencias.estado_logistico`:** `'Sin Despachar'`, `'En Transito'`, `'Recibida Parcial'`, `'Recibida Completa'`
- **Trazabilidad:** `id_usuario_solicitante`, `id_usuario_aprobador`, `id_usuario_receptor`, `fecha_solicitud`, `fecha_despacho`, `fecha_recepcion`
- **Cantidades en `detalles_transferencia`:** `cantidad_solicitada`, `cantidad_enviada`, `cantidad_recibida`, `cantidad_diferencia`, `motivo_diferencia`

### Transiciones de Estado y Afectación a `stocks` / `movimientos_kardex`

| Endpoint / Acción | Cambio en `transferencias` | Impacto en `stocks` y `movimientos_kardex` |
| :--- | :--- | :--- |
| **`POST /api/transfers`** *(Solicitar)* | `estado = 'Pendiente'`, `estado_logistico = 'Sin Despachar'`, `id_usuario_solicitante`, `fecha_solicitud`. | **No mueve stock.** Solo registra solicitud y líneas (`cantidad_solicitada`). |
| **`POST /api/transfers/{transfer}/dispatch`** *(Despachar)* | `estado = 'Aprobada'`, `estado_logistico = 'En Transito'`, `id_usuario_aprobador`, `fecha_despacho`. | Bloquea stock origen con `lockForUpdate()`, valida disponibilidad (`409 Conflict` si falta), **descuenta en origen** y registra `Traslado Saliente` en `movimientos_kardex`. |
| **`POST /api/transfers/{transfer}/receive`** *(Recibir)* | `estado_logistico = 'Recibida Completa'` *(o `'Recibida Parcial'` si hay diferencia)*, `id_usuario_receptor`, `fecha_recepcion`. | Bloquea stock destino con `lockForUpdate()`, **incrementa en destino** y registra `Traslado Entrante` en `movimientos_kardex`. |
| **`POST /api/transfers/{transfer}/cancel`** *(Cancelar/Rechazar)* | Si estaba `Pendiente`/`Sin Despachar`, pasa a `Cancelada` *(o `Rechazada`)*. | **No mueve stock.** Cierra la solicitud sin alterar inventarios. |

> **Nota de compatibilidad:** El endpoint actual `POST /api/movements/transfer` (traslado atómico inmediato) se mantiene intacto para preservar retrocompatibilidad con las pruebas existentes.

---

## 4. Actualización del DER v2 (`docs#11` / `PR #9`) y Diagramas UML (`docs#12`)

1. **DER completo (30 tablas definidas por migraciones + 1 tabla interna `migrations` = 31 tablas físicas en MySQL 8.4 InnoDB):**
   - Actualizar el diagrama del `PR #9` (actualmente desactualizado desde el 09/11) para reflejar las **30 tablas existentes** (incluyendo `codigo`, `costo_unitario`, `precio_unitario`, `stock_minimos`, `usuarios.id_sucursal`, `logs_auditoria`) más la nueva tabla **`mensajes_internos`** con sus 3 FKs (`usuarios`, `sucursales`, `productos`) y su relación autorreferencial (`id_mensaje_padre`).
2. **Verificación visual en DBeaver:**
   - Conectarse desde DBeaver a `127.0.0.1:3307`, base de datos `proyecto_db`, usuario `equipo_user` (`allowPublicKeyRetrieval=true`, `useSSL=false`), desplegar **Tables** y abrir la pestaña **ER Diagram** para contrastar visualmente las 31 tablas y todas las llaves foráneas.
3. **Diagramas UML (`docs/uml/`):**
   - Incluir el actor/caso de uso de **Comunicación Interna** y las transiciones de **Transferencias con Estados** en Casos de Uso y Clases; mantener en el Diagrama de Secuencia el bloqueo `SELECT ... FOR UPDATE` en MySQL 8.4 InnoDB.
4. **Reglas obligatorias de coherencia:**
   - Especificar siempre **MySQL 8.4 LTS (InnoDB)** (nunca PostgreSQL) y **Laravel Sanctum 4.0** (nunca JWT).

---

## 5. Coordinación de Archivos y Checklist de QA (`backend#36`, `backend#37`)

### Reparto para evitar conflictos en Git
- **Anthony (`anthojunior0909`):**
  - Migración `2026_12_08_000001_create_mensajes_internos_table.php` y seeder `ComunicacionesSeeder.php` (actualizando `DatabaseSeeder.php`).
  - Refrescar `proyecto_db_testing` y validar **PHPUnit 12**, **Laravel Pint** y colección **Postman** (`backend#36`, `backend#37`).
  - Subir **DER v2** (cerrando `docs#11` / `PR #9`) y los **4 diagramas UML** (`docs#12`).
- **William (`wdominic6`):**
  - Modelo `MensajeInterno`, `CommunicationController`, `TransferController`, actualización de `StockTransactionService`, `contrato-endpoints.md` y tests de feature (`CommunicationFeatureTest` y `TransferWorkflowFeatureTest`).
  - Vistas Vue 3.5 (`/comunicaciones`, `/almacen/transferencias-estado` y modal de etiqueta Code 128B en `/catalogo`).

### Comandos de Verificación en Docker
> ⚠️ **Importante:** No ejecutar `docker compose down -v` ni `php artisan migrate:fresh` sobre `proyecto_db` para no borrar los datos de desarrollo.

```powershell
# 1. Aplicar la nueva migración en la BD principal (sin borrar datos existentes)
docker compose -f infra/compose.yaml exec backend php artisan migrate

# 2. Refrescar únicamente la BD de pruebas local (proyecto_db_testing) con los seeders vigentes
docker compose -f infra/compose.yaml exec backend php artisan migrate:fresh --seed --env=testing

# 3. Ejecutar la suite completa de PHPUnit 12 (incluye prueba paralela FOR UPDATE)
docker compose -f infra/compose.yaml exec backend php artisan test --compact

# 4. Verificar estilo de código PSR-12 / Laravel Pint
docker compose -f infra/compose.yaml exec backend ./vendor/bin/pint --test
```
