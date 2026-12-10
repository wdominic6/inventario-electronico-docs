# Diagrama de Componentes y Despliegue — Arquitectura Docker (Grupo 6)

Describe la arquitectura real orquestada desde `inventario-electronico-infra/compose.yaml` y la partición modular del backend y frontend.

```mermaid
flowchart TB
    Usuario["Navegador Web (Admin / Almacén / Ventas)"]

    subgraph Docker["Entorno Docker Compose (inventario-electronico-infra)"]
        subgraph FE["Contenedor app_frontend (Node 26 Alpine · :5173)"]
            Vue["SPA Vue 3.5 + Pinia 4 + Vue Router 5 + Vite 8"]
            Barcode["Generador Etiquetas SVG Code 128B (H10)"]
            ComUI["Vista Comunicación Interna (/comunicaciones)"]
            TransUI["Vista Transferencias con Estados (/almacen/transferencias-estado)"]
        end

        subgraph Proxy["Contenedor app_nginx (Nginx Alpine · :8000 -> :80)"]
            Nginx["Reverse Proxy FastCGI (/api/*)"]
        end

        subgraph BE["Contenedor app_backend (PHP 8.4-FPM · :9000)"]
            Sanctum["Laravel 13 + Sanctum 4.0 + RoleMiddleware"]
            Trans["api_transaccional.php\nAuth, Catálogo, Movimientos ACID,\nTransferencias (H8), Comunicaciones"]
            Cons["api_consultas.php\nStock Multi-Sucursal, Alertas (déficit),\nDashboard, Rotación, Kardex"]
            QA["PHPUnit 12 + Laravel Pint + Seeders"]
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
    Cons -->|"Consultas optimizadas"| MySQL
    QA -.->|"Pruebas automatizadas"| MySQL
```

## Resumen de Componentes Técnicos
- **Frontend (`app_frontend`):** Vue 3.5, Pinia 4, Vue Router 5, Vite 8; incluye proxy hacia `/api` y generación local de etiquetas Code 128B sin impacto en base de datos.
- **Servidor HTTP (`app_nginx`):** Nginx Alpine exponiendo la API REST en `http://localhost:8000` con cabeceras endurecidas (`fastcgi_hide_header X-Powered-By`).
- **Backend (`app_backend`):** Laravel 13 sobre PHP 8.4-FPM con autenticación Bearer **Laravel Sanctum 4.0** y partición estricta entre `routes/api_transaccional.php` y `routes/api_consultas.php`.
- **Base de Datos (`app_db`):** **MySQL 8.4 LTS (InnoDB)** con 31 tablas en `proyecto_db` (incluyendo `mensajes_internos`) y base aislada `proyecto_db_testing` para PHPUnit 12.
