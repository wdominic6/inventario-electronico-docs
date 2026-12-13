# Validación Operativa en Campo y Aplicación de Antecedentes — Sprint 3 (Semanas 15–17)

**Institución:** Universidad Nacional del Altiplano (UNA Puno) · Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas · Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · **Semestre:** 2026-II · **Grupo:** 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  
**Integrantes activos:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  

> **Propósito académico:** El presente documento consolida la tabulación empírica de las dos entrevistas de campo ejecutadas con establecimientos del rubro eléctrico-electrónico en la ciudad de Puno y establece la trazabilidad técnica entre los hallazgos operativos, los antecedentes científicos/tecnológicos de la Sección 8 del Plan de Proyecto y las mejoras priorizadas para el **Sprint 3 (Semanas 15–17)**, sirviendo como base directa para los Capítulos III y IV (Secciones 4.3 y 4.5) del Informe Técnico Final.

---

## 1. Metodología e Instrumento de Validación

Para comprobar la pertinencia funcional y la usabilidad del incremento entregado al término del Sprint 2, el equipo aplicó el instrumento estructurado [INSTRUMENTO_VALIDACION_TIENDAS.md](file:///F:/Proyecto_ingenieria-software/docs/informes/INSTRUMENTO_VALIDACION_TIENDAS.md) mediante demostraciones guiadas en vivo del sistema web desplegado. La muestra estuvo conformada por dos comercios representativos de segmentos complementarios del sector en Puno (evaluados el 08/12/2026):

1. **Establecimiento #1 (Puno, Jr. Ilo):** comercio de rubro eléctrico y ferretería con un local, menos de 200 SKUs, gestión íntegramente manual en cuaderno y un operador integral que asume ventas, almacén y administración.
2. **Establecimiento #2 (*Universal* — Puno, Jr. Lampa):** tienda especializada en componentes electrónicos con más de 1 000 SKUs, un local administrado por su propietario y operación actual soportada en sistema local con etiquetado integral por código de barras.

---

## 2. Tabulación Comparativa de las Entrevistas (`n = 2`)

### 2.1 Comparación de Diagnóstico Operativo y Alcance (`P1`–`P9`)

| Ítem / Dimensión | Entrevista #1 (Jr. Ilo) | Entrevista #2 (*Universal*, Jr. Lampa) | Síntesis Analítica para Sprint 3 |
| :--- | :--- | :--- | :--- |
| **Rubro y escala** | Eléctrico/Ferretería · 1 local · `< 200 SKUs` | Componentes electrónicos · 1 local · `> 1 000 SKUs` | Se valida aplicabilidad tanto en negocios que migran desde cuaderno como en tiendas de catálogo amplio. |
| **P1 · Control actual** | Cuaderno manual (mayor error: Modelo / SKU) | Sistema local de ventas e inventario | Se confirma la criticidad de búsqueda precisa por SKU y especificaciones técnicas. |
| **P2 · Tiempo de consulta** | `< 30 s` (dependencia de contratista para marcas externas) | `< 30 s` (mediante sistema local) | Exige mantener tiempos de respuesta inmediatos (`RNF01`) mediante filtros y lectura por escáner. |
| **P3 · Alertas y rotación ABC** | Revisión manual periódica · Alertas/ABC: **Muy útil** | Sistema local de inventario | Demanda una clasificación ABC útil y valorizada para respaldar reposiciones. |
| **P4 · Comunicación Interna** | Vía contratista/intermediario (demoras) · **Muy útil** | 1 local sin almacén separado (`V6 = 5/5`) | Incremento mejor valorado; conviene enlazarlo contextualmente desde Stock y Alertas. |
| **P5 · Transferencias por estados (`H8`)** | Prefiere **Flujo por estados** (`Pendiente → En tránsito → Recibida`) por sobreprecios de transporte | No aplica (1 local) | Valida el diseño implementado en Sprint 2 para entornos multi-sucursal. |
| **P6 · Código de barras Code 128 (`H10`)** | No utilizan aún · Generación desde sistema: **Muy útil** | **Utilizan en el 100 % de los productos** | Evidencia la necesidad de soportar lectura por **escáner USB/HID** e **impresión de etiquetas en lote**. |
| **P7 · Exportación de reportes** | **Inventario por sucursal**, Alertas de reposición, Kardex · **Excel/CSV y PDF** | **Inventario por sucursal** | **Consenso del 100 %:** justifica elevar la exportación CSV/Excel y PDF de planificada a implementada en Sprint 3. |
| **P8 · Reservas de mercadería (`H7`)** | Ocasional → **Coordinarlo vía Comunicación Interna** | Venta al contado o a letra (sin reservas formales) | Confirma mantener las reservas bloqueantes fuera de alcance y habilitar atajo de coordinación en Comunicación Interna. |
| **P9 · Retroalimentación abierta** | Controlar stock y **coordinar con proveedores** para evitar demoras y sobrecostos | Posee sistema propio; destacó trazabilidad (`5`), comunicación (`5`) y barras (`5`) | Motiva exponer un **Directorio referencial de proveedores** sobre la tabla `proveedores` ya existente (sin Órdenes de Compra formales). |

### 2.2 Tabulación Estadística en Escala de Likert (`1` a `5`)

**Escala:** `1 = Muy en desacuerdo` · `2 = En desacuerdo` · `3 = Neutral` · `4 = De acuerdo` · `5 = Muy de acuerdo`.

| Cód. | Criterio Evaluado | Entrevista #1 | Entrevista #2 | Promedio | Lectura Operativa |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **V1** | La interfaz web es clara, intuitiva y adecuada para mostrador o almacén (`RNF04`). | 4 | 4 | **4.00** | Aceptación positiva; oportunidad de mejora en agilidad con atajos y modo escáner. |
| **V2** | Registrar parámetros técnicos (voltaje, encapsulado, tolerancia) y ubicación reduce errores (`RF02`). | 5 | 4 | **4.50** | Fortaleza alta del catálogo técnico electrónico. |
| **V3** | La búsqueda multicriterio y la matriz por sucursal agilizan la atención al cliente (`RF03`, `RNF01`). | 5 | 4 | **4.50** | Fortaleza alta; potenciable con captura instantánea de código de barras. |
| **V4** | El registro de entradas, salidas y transferencias mejora la trazabilidad (`RF04`, `RF05`). | 4 | 5 | **4.50** | Respaldo directo al motor transaccional ACID y al flujo `H8`. |
| **V5** | Las alertas de stock mínimo y el reporte de rotación apoyan la planificación de compras (`RF07`). | 4 | 4 | **4.00** | Oportunidad prioritaria: evolucionar de conteo físico paginado a **Modelo ABC valorizado global con Curva de Pareto**. |
| **V6** | La comunicación interna entre roles evita descoordinaciones *(Incremento Sprint 2)*. | 5 * | 5 | **5.00** | **Criterio mejor evaluado (100 % de conformidad)**. |
| **V7** | La generación de etiquetas con código de barras aporta orden en almacén (`H10`). | 4 | 5 | **4.50** | Alta valoración; requiere escalamiento a lectura en vivo y planillas en lote. |
| **V8** | En general, la solución cubre las necesidades logísticas prioritarias de una pyme electrónica. | 4 | 4 | **4.00** | Cerrar brecha de exportaciones CSV/PDF (`P7`) y gestión referencial de proveedores (`P9`). |
| | **Promedio Global de Validación (`n = 2`)** | **4.38** | **4.38** | **4.38 / 5.00** | **87.5 % de aceptación operativa global.** |

*\*Nota metodológica: En la Entrevista #1 el participante calificó originalmente V6 con `6` para enfatizar la utilidad del módulo; conforme al rango de la escala (1–5), el dato fue normalizado al valor máximo `5`.*

---

## 3. Análisis y Aplicación Directa de los Antecedentes (Sección 8 del Plan)

A fin de asegurar coherencia rigurosa entre el marco referencial de `PlanificacionProyecto_Grupo6_corregido.docx` y la implementación verificable del producto, se analizó el grado de materialización de cada antecedente citado y se definió su aplicación explícita en el Sprint 3:

| Referencia (APA 7) | Aporte Clave en el Plan | Materialización en Sprints 1–2 | Brecha Detectada | Aplicación Explícita en Sprint 3 |
| :--- | :--- | :--- | :--- | :--- |
| **Lima Camizan, J. W. (2024)** | **Modelo ABC (Pareto)** para control selectivo de inventarios, normalización DER y pruebas de concurrencia. | DER de 31 tablas normalizado y pruebas `FOR UPDATE`; cálculo ABC preliminar solo por volumen físico y limitado a la página visible en frontend (`reportes.store.js`). | El cálculo en frontend por página genera sesgo al paginar y no pondera el **valor monetario (`cantidad × costo_unitario`)**, distorsionando la prioridad de artículos de bajo costo unitario frente a microcontroladores críticos. | **Aplicación Principal #1:** Motor ABC global en servidor Laravel (`ReportController::rotation`) sobre todo el universo filtrado (`criterion=value\|quantity`), cálculo `cantidad × costo_unitario`, asignación de umbrales `A (0–80 %)`, `B (80–95 %)`, `C (95–100 %)`, política de control recomendada y **Curva de Pareto ABC interactiva en SVG** (`CurvaParetoAbc.vue`). |
| **Part-DB (s. f., v2.17.0)** | Catálogo técnico electrónico por especificaciones/ubicaciones e integrador/generador de código de barras. | Especificaciones electrónicas (`voltaje`, `encapsulado`, `tolerancia`), estanterías y modal individual Code 128 (`EtiquetaProductoModal.vue`). | La Entrevista #2 evidenció uso de código de barras en el 100 % de SKUs (`>1 000`), donde el etiquetado individual es insuficiente para agilizar consultas, entradas/salidas o reetiquetado de estantes. | **Aplicación Principal #2:** Completar el ciclo operativo de barras inspirado en Part-DB mediante **Modo Escáner rápido (USB/HID + `Enter`)** en búsqueda de stock y formularios de entradas/salidas, además de **impresión de planilla Code 128 en lote** (`EtiquetasLoteModal.vue`). |
| **Chávez Palomino, A. M. (2024)** | Arquitectura PHP + MySQL bajo Scrum e indicadores cuantitativos de control, exactitud y rotación con analítica visual. | Backend PHP 8.4/Laravel 13 + MySQL 8.4 y 6 KPIs numéricos básicos en Dashboard gerencial. | Ausencia de métricas resumidas de disponibilidad/salud de existencias y desglose visual de valorización por sede o categoría. | **Aplicación Complementaria:** Enriquecer `dashboard-summary` y `DashboardGerencialView.vue` con el **Índice de Salud de Inventario (%)**, conteo de quiebres críticos (`stock = 0`) y gráficos comparativos de **valorización por sucursal y categoría**. |
| **Lugmaña Llumiquinga, M. J. (2025)** | Sistema web responsivo de componentes electrónicos, Sprints ágiles, API REST, tokens y pruebas con Postman. | Aplicado íntegramente en Sprints 1–2 (Vue 3.5 responsivo + Laravel API REST + Sanctum 4.0 + colección Postman). | Ninguna brecha estructural; requiere actualización de evidencias QA al cierre del Sprint 3. | Extensión de la suite de pruebas automatizadas y actualización final de la colección Postman/Newman con los endpoints de Sprint 3. |

---

## 4. Matriz de Priorización de Mejoras para el Sprint 3

| ID Mejora | Origen Empírico / Referencia | Alcance Técnico Propuesto (0 migraciones nuevas) | Criterio de Verificación |
| :---: | :--- | :--- | :--- |
| **M3.1** | Consenso 100 % en **P7** (Entrevistas #1 y #2) | **Exportación CSV (Excel UTF-8 BOM) y PDF imprimible** en endpoints `/api/reports/export/{inventory,alerts,kardex,rotation}` y vistas de Stock, Alertas, Kardex y Rotación ABC. | Descarga CSV con BOM UTF-8, protección anti-inyección de fórmulas, control RBAC (`403` a `ventas` en Kardex/Rotación) e impresión PDF limpia. |
| **M3.2** | **Lima Camizan (2024)**, **Chávez Palomino (2024)** e ítem **V5 (`4.00`)** | **Modelo ABC valorizado global + Curva de Pareto SVG** (`RotacionInventarioView.vue`) e **Índice de Salud + desglose por sede/categoría** (`DashboardGerencialView.vue`). | Pruebas PHPUnit verificando consistencia global de `abc_class` al paginar y `total_value = cantidad × costo_unitario`; renderizado limpio en `vite build`. |
| **M3.3** | **Part-DB (s. f.)** e ítems **P6 (`>1 000 SKUs`)** / **V7 (`4.50`)** | **Modo Escáner de código de barras (USB/HID)** en `BuscadorStockView` y `MovimientoFormView` + **Impresión de etiquetas Code 128 en lote** (`EtiquetasLoteModal.vue`). | Lectura por SKU/barcode + `Enter` selecciona o agrega ítems sin errores; planilla Code 128 multipágina compilada y sin warnings en `oxlint`/`eslint`. |
| **M3.4** | Ítems **P8**, **P9** (Entrevista #1) y **V6 (`5.00`)** | **Directorio referencial de proveedores** (`/api/suppliers` reutilizando la tabla `proveedores` existente + vista `/proveedores` + autocompletado en Entradas) y **atajo contextual `Coordinar`** hacia `/comunicaciones?compose=1`. | Pruebas PHPUnit de CRUD `/api/suppliers` y vinculación opcional `supplier_id` en entradas; navegación contextual pre-llenada en `ComunicacionesView.vue`. |

---

## Referencias Bibliográficas (APA 7)

Chávez Palomino, A. M. (2024). *Implementación de un sistema web y el control de inventario para una empresa de Lima, 2023* [Tesis de pregrado, Universidad Nacional del Callao]. Repositorio Institucional UNAC. https://repositorio.unac.edu.pe/item/e4f4788f-52d1-4fb7-9e17-1c0c11accd50

Lima Camizan, J. W. (2024). *Sistema web basado en el modelo ABC, para el control de inventarios en la empresa Negocios Prieto Company S.A.C.* [Tesis de licenciatura, Universidad Católica Santo Toribio de Mogrovejo]. Repositorio de Tesis USAT. https://hdl.handle.net/20.500.12423/8419

Lugmaña Llumiquinga, M. J. (2025). *Desarrollo de un sistema responsivo para gestionar pedidos e inventario de componentes electrónicos mediante tecnologías web* [Tesis de grado, Universidad Técnica Particular de Loja]. Repositorio Institucional UTPL. https://dspace.utpl.edu.ec/handle/29.500.19856/72783

Part-DB. (s. f.). *Part-DB-server: Open source inventory management system for your electronic components* [Software]. GitHub. https://github.com/Part-DB/Part-DB-server
