# Diagrama de Casos de Uso — Sistema de Gestión Logística e Inventario (Grupo 6)

El siguiente diagrama representa las funcionalidades implementadas en el sistema web (Laravel 13 + Sanctum 4.0 + Vue 3.5 + MySQL 8.4), incorporando el ciclo de estados de transferencias (`H8`) y el módulo incremental de **Comunicación Interna** entre roles.

```mermaid
flowchart LR
    Admin(["Administrador"])
    Almacen(["Personal de Almacén"])
    Ventas(["Personal de Ventas"])

    subgraph Sistema["Sistema Web de Gestión Logística e Inventario (Grupo 6)"]
        UC1["UC01: Autenticarse y gestionar sesión (Sanctum)"]
        UC2["UC02: Gestionar usuarios, roles y auditoría"]
        UC3["UC03: Gestionar sucursales"]
        UC4["UC04: Gestionar catálogo técnico, categorías y ubicaciones"]
        UC5["UC05: Generar etiquetas de código de barras (Code 128B)"]
        UC6["UC06: Registrar entradas y salidas ACID (lockForUpdate)"]
        UC7["UC07: Gestionar transferencias con estados (Solicitar / Despachar / Recibir / Cancelar)"]
        UC8["UC08: Consultar stock y disponibilidad multi-sucursal en tiempo real"]
        UC9["UC09: Consultar alertas de stock mínimo con déficit prioritario"]
        UC10["UC10: Consultar Dashboard gerencial y rotación de inventario (ABC)"]
        UC11["UC11: Consultar Kardex e historial de movimientos"]
        UC12["UC12: Coordinar comunicación interna por hilos y roles"]
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12

    Almacen --> UC1
    Almacen --> UC4
    Almacen --> UC5
    Almacen --> UC6
    Almacen --> UC7
    Almacen --> UC8
    Almacen --> UC9
    Almacen --> UC11
    Almacen --> UC12

    Ventas --> UC1
    Ventas --> UC8
    Ventas --> UC9
    Ventas --> UC12
```

## Matriz de Actores y Alcance
- **Administrador:** Acceso integral a seguridad (`UC02`), sucursales (`UC03`), reportes gerenciales y rotación ABC (`UC10`), Kardex (`UC11`), operación logística y comunicación interna (`UC12`).
- **Personal de Almacén:** Gestión del catálogo técnico y ubicaciones (`UC04`, `UC05`), registro de movimientos ACID (`UC06`), ciclo de transferencias con estados (`UC07`), consulta de Kardex/historial (`UC11`), alertas (`UC09`) y coordinación con Ventas/Admin (`UC12`). *(Dashboard gerencial y Rotación ABC son exclusivos del Administrador).*
- **Personal de Ventas:** Consulta de catálogo y disponibilidad cruzada en tiempo real (`UC08`), alertas de bajo stock (`UC09`) y comunicación interna con Almacén (`UC12`) para coordinar despachos sin requerir tabla de reservas.

## Versión UML Formal (PlantUML / Render)
- Fuente PlantUML: `puml/01_casos_de_uso.puml`
- Imágenes listas para el informe: `render/01_casos_de_uso.png` y `render/01_casos_de_uso.svg`
