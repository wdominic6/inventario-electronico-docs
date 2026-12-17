# Diagrama de Casos de Uso — Sistema de Gestión Logística e Inventario (Grupo 6)

![Diagrama de Casos de Uso (Visual Paradigm)](./01_casos_de_uso.png)

El siguiente diagrama representa las funcionalidades implementadas en el sistema web (Laravel 13 + Sanctum 4.0 + Vue 3.5 + MySQL 8.4), incorporando el ciclo de estados de transferencias (`H8`), el módulo incremental de **Comunicación Interna** entre roles y las mejoras del **Sprint 3** (exportación CSV/PDF, modelo ABC valorizado con Curva de Pareto, modo escáner, etiquetas en lote y directorio de proveedores).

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
        UC5["UC05: Etiquetado Code 128B (individual/lote) y Modo Escáner"]
        UC6["UC06: Registrar entradas y salidas ACID (lockForUpdate)"]
        UC7["UC07: Gestionar transferencias con estados (Solicitar / Despachar / Recibir / Cancelar)"]
        UC8["UC08: Consultar stock y disponibilidad multi-sucursal en tiempo real"]
        UC9["UC09: Consultar alertas de stock mínimo con déficit prioritario"]
        UC10["UC10: Dashboard analítico (Salud %) y Modelo ABC valorizado (Pareto)"]
        UC11["UC11: Consultar Kardex e historial de movimientos"]
        UC12["UC12: Coordinar comunicación interna por hilos y roles"]
        UC13["UC13: Gestionar directorio referencial de proveedores"]
        UC14["UC14: Exportar reportes e inventario en CSV/Excel y PDF"]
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
    Admin --> UC13
    Admin --> UC14

    Almacen --> UC1
    Almacen --> UC4
    Almacen --> UC5
    Almacen --> UC6
    Almacen --> UC7
    Almacen --> UC8
    Almacen --> UC9
    Almacen --> UC11
    Almacen --> UC12
    Almacen --> UC13
    Almacen --> UC14

    Ventas --> UC1
    Ventas --> UC8
    Ventas --> UC9
    Ventas --> UC12
    Ventas --> UC13
    Ventas --> UC14
```

## Matriz de Actores y Alcance
- **Administrador:** Acceso integral a seguridad (`UC02`), sucursales (`UC03`), directorio de proveedores (`UC13`), reportes gerenciales con Salud de Inventario y modelo ABC valorizado con Pareto (`UC10`), Kardex (`UC11`), operación logística, exportación CSV/PDF total (`UC14`) y comunicación interna (`UC12`).
- **Personal de Almacén:** Gestión del catálogo técnico, ubicaciones y etiquetas en lote/escáner (`UC04`, `UC05`), proveedores (`UC13`), movimientos ACID (`UC06`), ciclo de transferencias con estados (`UC07`), consulta de Kardex/historial (`UC11`), alertas (`UC09`), exportación de stock/alertas/Kardex (`UC14`) y coordinación con Ventas/Admin (`UC12`). *(Dashboard gerencial y Rotación ABC son exclusivos del Administrador).*
- **Personal de Ventas:** Consulta de catálogo, proveedores (solo lectura, `UC13`) y disponibilidad cruzada con modo escáner en tiempo real (`UC08`), alertas de bajo stock (`UC09`), exportación de stock y alertas (`UC14`) y comunicación interna con Almacén (`UC12`) para coordinar despachos y reservas ocasionales.

## Versión UML Formal (PlantUML / Render)
- Fuente PlantUML: `puml/01_casos_de_uso.puml`
- Imágenes listas para el informe: `render/01_casos_de_uso.png` y `render/01_casos_de_uso.svg`
