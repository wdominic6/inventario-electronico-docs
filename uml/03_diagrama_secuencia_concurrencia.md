# Diagrama de Secuencia — Concurrencia `SELECT ... FOR UPDATE` y Flujo de Transferencias

![Diagrama de Secuencia — Traslado ACID con lockForUpdate (Visual Paradigm)](./03_secuencia_traslado_acid.png)

## 1. Control de Concurrencia Pesimista en Salidas Simultáneas (MySQL 8.4 InnoDB)
Refleja el comportamiento validado mediante `StockConcurrencyFeatureTest` (dos procesos PHP paralelos compitiendo por el mismo registro de `stocks`):

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Proceso/Cliente A (Almacén)
    participant C2 as Proceso/Cliente B (Almacén)
    participant API as Laravel 13 (StockTransactionService)
    participant DB as MySQL 8.4 (InnoDB)

    par Solicitudes concurrentes sobre stock = 10 (cada una pide 6)
        C1->>API: POST /api/movements/exit (quantity: 6)
        C2->>API: POST /api/movements/exit (quantity: 6)
    end

    API->>DB: BEGIN TRANSACTION (A)
    API->>DB: SELECT * FROM stocks WHERE ... FOR UPDATE (A)
    DB-->>API: Fila bloqueada exclusivamente para A (cantidad = 10)

    API->>DB: BEGIN TRANSACTION (B)
    API->>DB: SELECT * FROM stocks WHERE ... FOR UPDATE (B)
    Note right of DB: Transacción B espera liberación del bloqueo de fila InnoDB

    API->>DB: UPDATE stocks SET cantidad = 4 (A)
    API->>DB: INSERT salidas_inventario, detalles_salida, movimientos_kardex, logs_auditoria (A)
    API->>DB: COMMIT (A)
    API-->>C1: HTTP 201 Created (new_stock = 4)

    DB-->>API: Fila liberada y leída por B (cantidad = 4)
    API->>API: Valida 4 < 6 (stock insuficiente)
    API->>DB: ROLLBACK (B)
    API-->>C2: HTTP 409 Conflict ("Stock insuficiente")
```

---

## 2. Flujo de Estados en Transferencias entre Sucursales (`H8`)

```mermaid
sequenceDiagram
    autonumber
    participant Sol as Almacén / Solicitante
    participant Apr as Admin / Aprobador
    participant Rec as Almacén Destino / Receptor
    participant API as TransferController + StockTransactionService
    participant DB as MySQL 8.4 (InnoDB)

    Sol->>API: POST /api/transfers (solicitar traslado)
    API->>DB: INSERT transferencias (estado='Pendiente', estado_logistico='Sin Despachar')
    Note over DB: No modifica stocks ni movimientos_kardex
    API-->>Sol: HTTP 201 Created

    Apr->>API: POST /api/transfers/{id}/dispatch (despachar)
    API->>DB: BEGIN + SELECT stocks origen FOR UPDATE
    API->>DB: UPDATE stocks origen (-cantidad) + INSERT Kardex ('Traslado Saliente')
    API->>DB: UPDATE transferencias (estado='Aprobada', estado_logistico='En Transito')
    API->>DB: COMMIT
    API-->>Apr: HTTP 200 OK

    Rec->>API: POST /api/transfers/{id}/receive (recibir)
    API->>DB: BEGIN + SELECT stocks destino FOR UPDATE
    API->>DB: UPDATE/INSERT stocks destino (+cantidad) + INSERT Kardex ('Traslado Entrante')
    API->>DB: UPDATE transferencias (estado_logistico='Recibida Completa' / 'Recibida Parcial')
    API->>DB: COMMIT
    API-->>Rec: HTTP 200 OK
```

## Versiones UML Formales (PlantUML / Render)
- Concurrencia `FOR UPDATE`: `puml/03a_secuencia_concurrencia.puml` → `render/03a_secuencia_concurrencia.{png,svg}`
- Transferencias con estados (`H8`): `puml/03b_secuencia_transferencias.puml` → `render/03b_secuencia_transferencias.{png,svg}`
- Autenticación Sanctum y RBAC (`RF01`/`RNF02`): `puml/03c_secuencia_autenticacion.puml` → `render/03c_secuencia_autenticacion.{png,svg}`
