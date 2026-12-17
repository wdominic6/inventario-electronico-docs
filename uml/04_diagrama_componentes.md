# Diagrama de Componentes y Despliegue — Arquitectura Docker (Grupo 6)

![Diagrama de Componentes y Arquitectura (Visual Paradigm)](./04_componentes.png)

Describe la arquitectura real orquestada desde `inventario-electronico-infra/compose.yaml` y la partición modular del backend y frontend.

```mermaid
flowchart TB
    Usuario["Navegador Web (Admin / Almacén / Ventas)"]

    subgraph Docker["Entorno Docker Compose (inventario-electronico-infra)"]
        subgraph FE["Contenedor app_frontend (Node 26 Alpine · :5173)"]
            Vue["SPA Vue 3.5 + Pinia 4 + Vue Router 5 + Vite 8"]
            Barcode["Code 128B Individual/Lote + Modo Escáner"]
            Pareto["Curva de Pareto ABC SVG + Exportación CSV/PDF"]
            ComUI["Vista Comunicación Interna (/comunicaciones)"]
            TransUI["Vista Transferencias con Estados (/almacen/transferencias-estado)"]
        end

        subgraph Proxy["Contenedor app_nginx (Nginx Alpine · :8000 -> :80)"]
            Nginx["Reverse Proxy FastCGI (/api/*)"]
        end

        subgraph BE["Contenedor app_backend (PHP 8.4-FPM · :9000)"]
            Sanctum["Laravel 13 + Sanctum 4.0 + RoleMiddleware"]
            Trans["api_transaccional.php\nAuth, Catálogo, Proveedores, Movimientos ACID,\nTransferencias (H8), Comunicaciones"]
            Cons["api_consultas.php\nStock Multi-Sucursal, Alertas, Dashboard,\nReportAnalyticsService (ABC), ReportExportController (CSV)"]
            QA["PHPUnit 12 + Laravel Pint + Postman/Newman"]
        end

        subgraph DB["Contenedor app_db (MySQL 8.4 LTS · 127.0.0.1:3307 -> :3306)"]
            MySQL["Base de Datos proyecto_db (31 tablas InnoDB)\n+ proyecto_db_testing"]
        end
    end

    Usuario -->|"HTTP :5173"| Vue
    Vue -->|"Proxy /api/*"| Nginx
    Nginx -->|"FastCGI :9000"| Sanctum
    Sanctum --> Trans
    Sanctum --> Cons
    Trans -->|"PDO / ACID FOR UPDATE"| MySQL
    Cons -->|"Consultas y analítica ABC"| MySQL
    QA -.->|"Pruebas aisladas (proyecto_db_testing)"| MySQL
```

## Resumen de Componentes Técnicos
- **Frontend (`app_frontend`):** Vue 3.5, Pinia 4, Vue Router 5, Vite 8; en desarrollo (`compose.yaml`), el dev-server de Vite hace proxy de `/api/*` hacia `http://nginx` dentro de `app_network`. Incluye generación local de etiquetas Code 128B (individual y en lote), modo escáner rápido USB/HID, Curva de Pareto SVG y exportación CSV/PDF.
- **Servidor HTTP (`app_nginx` / `app_nginx_prod`):** Nginx Alpine exponiendo la API REST en `http://localhost:8000` (desarrollo) con cabeceras endurecidas (`fastcgi_hide_header X-Powered-By`). En producción/staging (`compose.prod.yaml`), un único Nginx (`:8080`) sirve el build estático `/dist` de Vue y reenvía `/api/*` por FastCGI al backend, sin exponer MySQL al host.
- **Backend (`app_backend`):** Laravel 13 sobre PHP 8.4-FPM con autenticación Bearer **Laravel Sanctum 4.0** y partición estricta entre `routes/api_transaccional.php` (incluyendo `SupplierController`) y `routes/api_consultas.php` (incluyendo `ReportAnalyticsService` para ABC valorizado/KPIs y `ReportExportController` para descargas CSV UTF-8 BOM).
- **Base de Datos (`app_db`):** **MySQL 8.4 LTS (InnoDB)** con 31 tablas en `proyecto_db` (incluyendo `mensajes_internos`) y base aislada `proyecto_db_testing` exclusivamente para PHPUnit 12.

## Versiones UML Formales Separadas (PlantUML / Render)
- Diagrama de Componentes (con interfaces provistas/requeridas): `puml/04_componentes.puml` → `render/04_componentes.{png,svg}`
- Diagrama de Despliegue Docker (Dev + Prod/Staging): `puml/05_despliegue_docker.puml` → `render/05_despliegue_docker.{png,svg}`
