# Prototipos y Capturas del Sistema Integrado (`docs/prototipos`)

Evidencia visual real de las vistas implementadas en **Vue.js 3.5 + Pinia 4 + Vue Router 5** conectadas a la API REST **Laravel 13 + Sanctum 4.0 + MySQL 8.4** sobre el entorno integrado (resolución de escritorio `1440×900`, cierre del **Sprint 3**).

| N.º | Archivo | Módulo / Vista | Ruta SPA | Roles con Acceso | Requisito(s) |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **01** | [01_login.png](./01_login.png) | Autenticación y control de sesión | `/login` | Público | `RF01`, `RNF02` |
| **02** | [02_dashboard_gerencial.png](./02_dashboard_gerencial.png) | Dashboard gerencial, Salud (%) y valorización por sede/categoría | `/reportes/dashboard` | `admin` | `RF07`, `HU-16` |
| **03** | [03_catalogo_tecnico.png](./03_catalogo_tecnico.png) | Catálogo técnico electrónico (43 SKUs) | `/catalogo` | `todos` (edición `admin`, `almacen`) | `RF02`, `HU-04` |
| **04** | [04_etiquetas_code128_lote.png](./04_etiquetas_code128_lote.png) | Generador e impresión de etiquetas Code 128B SVG | `/catalogo` | `todos` | `RF02`, `HU-15`, `HU-18` |
| **05** | [05_buscador_stock_escaner.png](./05_buscador_stock_escaner.png) | Consulta multicriterio y matriz de disponibilidad por sucursal | `/consultas/stock` | `todos` | `RF03`, `RNF01`, `HU-09` |
| **06** | [06_movimientos_entradas.png](./06_movimientos_entradas.png) | Registro transaccional de entradas, proveedor y modo escáner `F2` | `/almacen/entradas` | `admin`, `almacen` | `RF04`, `RNF03`, `HU-05` |
| **07** | [07_transferencias_estados.png](./07_transferencias_estados.png) | Transferencias multi-etapa por estados (`H8`) | `/almacen/transferencias-estado` | `admin`, `almacen` | `RF05`, `RNF03`, `HU-13` |
| **08** | [08_rotacion_abc_pareto.png](./08_rotacion_abc_pareto.png) | Rotación ABC valorizada, Curva de Pareto SVG y exportación CSV/PDF | `/reportes/rotacion` | `admin` | `RF07`, `HU-16`, `HU-17` |
| **09** | [09_alertas_stock_minimo.png](./09_alertas_stock_minimo.png) | Alertas de stock mínimo por severidad/déficit y atajo `Coordinar` | `/reportes/alertas` | `todos` | `RF07`, `HU-10`, `HU-19` |
| **10** | [10_kardex_producto.png](./10_kardex_producto.png) | Kardex cronológico auditable por componente y exportación | `/reportes/kardex` | `admin`, `almacen` | `RF04`, `HU-11`, `HU-17` |
| **11** | [11_proveedores.png](./11_proveedores.png) | Directorio referencial de proveedores (`proveedores`) | `/proveedores` | `todos` (edición `admin`, `almacen`) | `RF06`, `HU-19` |
| **12** | [12_comunicacion_interna.png](./12_comunicacion_interna.png) | Comunicación interna entre roles por hilos, prioridad y estado | `/comunicaciones` | `todos` | Incremento, `HU-14` |
| **13** | [13_usuarios_auditoria.png](./13_usuarios_auditoria.png) | Bitácora de auditoría del sistema y trazabilidad RBAC | `/usuarios/auditoria` | `admin` | `RF08`, `RNF02`, `HU-02` |
