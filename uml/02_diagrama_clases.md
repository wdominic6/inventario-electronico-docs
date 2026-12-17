# Diagrama de Clases de Dominio — Backend Laravel 13

![Diagrama de Clases de Dominio y Servicios (Visual Paradigm)](./02_clases.png)

El modelo de dominio implementado en `backend/app/Models/` y los servicios de negocio reflejan la arquitectura real sobre **MySQL 8.4 (InnoDB)**, incluyendo las entidades del **Sprint 2** (`Transferencia` con estados logísticos), del **Incremento** (`MensajeInterno`) y del **Sprint 3** (`Proveedor` referencial y `ReportAnalyticsService` para modelo ABC valorizado).

```mermaid
classDiagram
    class Rol {
        +int id_rol
        +string nombre_rol
        +string descripcion
        +permisos()
        +usuarios()
    }

    class Usuario {
        +int id_usuario
        +int id_rol
        +int id_sucursal
        +string nombre
        +string apellido
        +string email
        +string estado
        +rol()
        +sucursal()
        +nombreRol()
    }

    class Sucursal {
        +int id_sucursal
        +string codigo
        +string nombre_sucursal
        +string direccion
        +string estado
        +ubicaciones()
        +stocks()
    }

    class Ubicacion {
        +int id_ubicacion
        +string codigo
        +int id_sucursal
        +string estante
        +string nivel
        +string casillero
        +string estado
        +sucursal()
        +stocks()
    }

    class Categoria {
        +int id_categoria
        +string nombre_categoria
        +string prefijo_codigo
        +atributos()
        +productos()
    }

    class Producto {
        +int id_producto
        +string codigo
        +string codigo_barras
        +string nombre
        +string marca
        +int stock_minimo
        +decimal costo_unitario
        +decimal precio_unitario
        +string encapsulado
        +string voltaje_operacion
        +array especificaciones_extra
        +string estado
        +categoria()
        +stocks()
        +atributos()
    }

    class Stock {
        +int id_stock
        +int id_producto
        +int id_sucursal
        +int id_ubicacion
        +int cantidad
    }

    class Transferencia {
        +int id_transferencia
        +string codigo_transferencia
        +string estado
        +string estado_logistico
        +datetime fecha_solicitud
        +datetime fecha_despacho
        +datetime fecha_recepcion
        +solicitar()
        +despachar()
        +recibir()
        +cancelar()
    }

    class MensajeInterno {
        +int id_mensaje
        +int id_usuario_remitente
        +string rol_destino
        +int id_usuario_destino
        +int id_sucursal
        +int id_producto
        +string categoria
        +string prioridad
        +string asunto
        +string contenido
        +string estado
        +int id_mensaje_padre
        +remitente()
        +destinatario()
        +sucursal()
        +producto()
        +respuestas()
    }

    class StockTransactionService {
        +registerEntry(array payload, int userId)
        +registerExit(array payload, int userId)
        +registerTransfer(array payload, int userId)
        +dispatchTransfer(int transferId, int userId)
        +receiveTransfer(int transferId, int userId)
    }

    class Proveedor {
        +int id_proveedor
        +string razon_social
        +string ruc
        +string contacto
        +string telefono
        +string email
        +string estado
    }

    class ReportAnalyticsService {
        +computeRotationDataset(array filters)
        +lowStockQuery(int branchId, string severity)
        +kardexQuery(int productId, array filters)
    }

    Rol "1" --> "*" Usuario : clasifica
    Sucursal "0..1" --> "*" Usuario : asigna
    Sucursal "1" *-- "*" Ubicacion : organiza
    Categoria "1" --> "*" Producto : agrupa
    Producto "1" --> "*" Stock : registra
    Sucursal "1" --> "*" Stock : mantiene
    Ubicacion "1" --> "*" Stock : ubica
    Sucursal "1" --> "*" Transferencia : origen_destino
    Usuario "1" --> "*" Transferencia : gestiona
    Usuario "1" --> "*" MensajeInterno : envia_o_recibe
    Sucursal "0..1" --> "*" MensajeInterno : contexto_sede
    Producto "0..1" --> "*" MensajeInterno : contexto_sku
    MensajeInterno "0..1" --> "*" MensajeInterno : hilo_respuestas
    StockTransactionService ..> Stock : bloquea_FOR_UPDATE
    StockTransactionService ..> Transferencia : gestiona_estados
    ReportAnalyticsService ..> Stock : alertas_salud
    ReportAnalyticsService ..> Producto : abc_valorizado
```

## Versión UML Formal Completa (PlantUML / Render)
Incluye también `Permiso`, `AuditLog`, `Atributo`, `Fabricante`, `UnidadMedida`, `DetalleTransferencia`, `MovimientoKardex`, `Proveedor` y `AuditService`:
- Fuente PlantUML: `puml/02_clases_dominio.puml`
- Imágenes listas para el informe: `render/02_clases_dominio.png` y `render/02_clases_dominio.svg`
