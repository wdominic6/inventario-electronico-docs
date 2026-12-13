# Estándares Académicos y Coherencia Técnica (`docs`)

Al redactar o revisar documentos en `informes/`, `uml/`, `prototipos/` o en la planificación del Grupo 6, aplica estrictamente las siguientes reglas:

## 1. Coherencia con el Producto Real (Prohibido Contradecir el Código)
- **Motor de Base de Datos**: El sistema utiliza **MySQL 8.4 (LTS)** con motor **InnoDB** (transacciones ACID y bloqueo a nivel de fila `FOR UPDATE`). **No menciones PostgreSQL**, salvo para justificar técnicamente la migración a MySQL 8.4.
- **Stack Backend y Frontend**: Especifica siempre las versiones reales: **Laravel 13 (PHP 8.4)** con **Laravel Sanctum** en el backend, **Vue.js 3.5 (Pinia 4, Vue Router 5, Vite 8)** en el frontend y **Docker Compose + Nginx** en infraestructura.
- **Herramientas de Prueba**: Menciona **PHPUnit 12** (pruebas automatizadas de endpoints y concurrencia en Laravel), **Postman** (pruebas de colecciones API) y **Oxlint / ESLint** en frontend.
- **Límites de Alcance (Sección 10)**:
  - El sistema es de **uso logístico interno multi-sucursal** para pymes de componentes electrónicos.
  - **Excluidos del alcance**: Comercio electrónico (tienda virtual para clientes finales / pasarelas de pago), facturación electrónica SUNAT, contabilidad/planillas, apps móviles nativas, ciclo formal de órdenes de compra a proveedores y reservas previas bloqueantes de mercadería.
  - **Incluidos en el alcance**:
    1. Seguridad, Roles (`Administrador`, `Almacén`, `Ventas`) y Auditoría.
    2. Catálogo Técnico (con especificaciones electrónicas: voltaje, resistencia, tolerancia, encapsulado) + etiquetado con código de barras (Code 128 individual y en lote, con soporte de lectura por escáner inspirado en `Part-DB, s. f.`) + Sucursales, Ubicaciones físicas (estante, nivel, casillero) y Directorio referencial de proveedores (`proveedores`).
    3. Movimientos Logísticos Transaccionales (Entradas por compras, Salidas por ventas/bajas y Traslados entre sucursales con flujo de estados: `Pendiente`, `En tránsito`, `Recibida`).
    4. Consultas en Tiempo Real de disponibilidad cruzada entre sucursales.
    5. Reportes Estratégicos (Dashboard gerencial con indicadores de salud de inventario, modelo ABC valorizado con curva de Pareto aplicado de `Lima Camizan, 2024`, y Kardex cronológico), Alertas de Bajo Stock (`min_stock`) y exportación real en formatos **CSV/Excel y PDF**.
    6. Módulo de Comunicación Interna entre Roles (`Abierto`, `En proceso`, `Resuelto`) para coordinar consultas de stock, reposiciones, reservas ocasionales de mostrador y traslados.

## 2. Redacción Académica y Formato APA 7
- **Voz gramatical**: Redacta siempre en **tercera persona impersonal** (ejemplo: *"Este antecedente proporcionará al proyecto..."*). Está prohibido usar primera persona (*"me proporciona"*, *"nosotros hicimos"*).
- **Limpieza de plantillas**: Nunca dejes párrafos de instrucciones de la docente (como *"El grupo deberá explicar..."* o *"INDICACIONES FINALES"*) dentro de los entregables finales.
- **Citas y Referencias (APA 7)**:
  - Todos los antecedentes deben llevar cita en el texto: `(Part-DB, s. f.)`, `(Chávez Palomino, 2024)`, `(Lugmaña Llumiquinga, 2025)`, `(Lima Camizan, 2024)`.
  - La lista de referencias final debe incluir las 4 fuentes completas ordenadas alfabéticamente.

## 3. Modelo de Proceso: Iterativo e Incremental (3 Sprints)
- Se trata de **un solo modelo** (*el modelo iterativo e incremental basado en prácticas ágiles / Scrum adaptado*, en singular).
- Se estructura en **3 Sprints** alineados con las semanas e hitos del sílabo (sin consignar fechas recientes de diciembre en la planificación):
  - **Sprint 1 (Semanas 4–10)**: Ingeniería de requisitos, arquitectura cliente-servidor, DER en MySQL 8.4, diagramas UML, prototipos validados (Hito Semana 8), seguridad basada en roles con Sanctum 4.0, sucursales/ubicaciones y catálogo técnico.
  - **Sprint 2 (Semanas 11–14)**: Motor transaccional ACID (entradas, salidas, bajas, Kardex y transferencias con flujo de estados), consultas multi-sucursal, alertas de stock mínimo, reportes (Dashboard, Kardex, rotación ABC), estabilización integral (Hito Semana 13), módulo de comunicación interna entre roles, etiquetado Code 128, pruebas de concurrencia y despliegue en entorno web de pruebas (Docker + Nginx).
  - **Sprint 3 (Semanas 15–17)**: Validación operativa en campo mediante entrevistas a establecimientos del rubro, implementación de mejoras y ajustes priorizados a partir de los hallazgos obtenidos y de los antecedentes clave (**Lima Camizan, 2024**; **Part-DB, s. f.**; **Chávez Palomino, 2024**): exportación en formatos CSV/Excel y PDF, clasificación ABC valorizada con curva de Pareto e indicadores de salud de inventario, modo escáner e impresión de etiquetas en lote, directorio referencial de proveedores, pruebas de aceptación y entrega final (Hito Semana 17).
