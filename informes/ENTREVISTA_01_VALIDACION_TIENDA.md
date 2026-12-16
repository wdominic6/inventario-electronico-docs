# Entrevista y Validación Operativa #1 – Comercio de Rubro Eléctrico / Ferretería (Puno, Jr. Ilo)

**Institución:** Universidad Nacional del Altiplano (UNA Puno) – Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas – Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · Semestre 2026-II · Grupo 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes del Equipo:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  

> **Nota metodológica:** El presente documento consolida las respuestas obtenidas en la primera entrevista de campo realizada el **08/12/2026** en un establecimiento del sector eléctrico y ferretería en Puno (Jr. Ilo), empleado como evidencia empírica para la Sección 4.3 (*Validación del producto*) y los Anexos del Informe Técnico Final.

---

## Sección I — Datos Generales del Establecimiento y Participante

| Campo | Registro |
| :--- | :--- |
| **Nombre comercial de la tienda / empresa** | Anónimo (Comercio de rubro Eléctrico / Ferretería) |
| **Ciudad / Dirección referencial** | Puno, Jr. Ilo |
| **Rubro principal** | ☐ Componentes electrónicos · ☐ Robótica/Arduino · **☑ Eléctrico/Ferretería** · ☐ Otro |
| **Número de locales o depósitos** | **☑ 1 local** · ☐ 2 locales · ☐ 3 o más locales |
| **Cantidad aproximada de ítems (SKUs)** | **☑ Menos de 200** · ☐ 200 a 1 000 · ☐ Más de 1 000 |
| **Personal involucrado** | **1 persona asume todos los roles** (Ventas: 1 · Almacén: 1 · Administración: 1 — propietario/operador único) |
| **Nombre del entrevistado(a)** | Anónimo |
| **Cargo / Rol en la tienda** | **☑ Administrador / Propietario · ☑ Personal de Almacén · ☑ Personal de Ventas** *(todos los anteriores)* |
| **Fecha de aplicación** | 08 / 12 / 2026 |

---

## Sección II — Diagnóstico Actual y Validación de Módulos Base (`RF02`, `RF03`, `RF04`, `RF07`)

**P1. Identificación técnica y ubicación física (`RF02`):**  
- **Método actual:** **☑ Cuaderno / registro manual** · ☐ Hojas de cálculo (Excel) · ☐ Sistema local · ☐ Otro  
- **Atributos críticos que generan error:** ☐ Voltaje · ☐ Encapsulado (SMD / DIP) · ☐ Tolerancia / Valor nominal · **☑ Modelo / Código SKU**  
- **Forma de ubicación física actual:** Estantes.  
- **Diagnóstico adicional registrado:** El establecimiento no cuenta con conocimiento ni uso de sistemas digitales para el control de inventario; la gestión operativa se realiza completamente de forma manual.

**P2. Rapidez de consulta y exactitud de stock (`RF03`, `RF04`):**  
- **Tiempo promedio de verificación:** **☑ Inmediato (< 30 s)** · ☐ 1 a 3 min · ☐ Más de 3 min  
- **Frecuencia de desfases de stock:** **☑ Nunca / casi nunca** · ☐ Semanalmente · ☐ Diariamente / muy frecuente  
- **Comentario registrado:** El entrevistado indicó que únicamente dispone de acceso digital al catálogo de una marca específica, debiendo contactar a un contratista o intermediario para consultar o abastecerse del resto de marcas.

**P3. Control de desabastecimiento y rotación (`RF07`):**  
- **Método actual:** ☐ Revisión visual en estantería · ☐ Al momento de atender un pedido · **☑ Reporte manual periódico (revisión periódica manual)**  
- **Utilidad de alertas automáticas y rotación ABC:** **☑ Muy útil** · ☐ Útil · ☐ Poco útil · ☐ No necesario  
- **Observación registrada:** Aunque realizan consultas mediante el código del producto, muchas veces no existe certeza sobre la fecha o seguridad de ingreso de la mercadería.

---

## Sección III — Validación de Incrementos y Alcance del Sistema

**P4. Sistema de Comunicación Interna entre Roles *(Incremento Principal)*:**  
- **Medio actual:** ☐ Verbal / grito / llamada · ☐ WhatsApp personal · ☐ Notas en papel · **☑ Otro: Vía digital o verbal mediante un contratista/intermediario**  
- **Dificultades observadas:** Se presentan dificultades para contactar oportunamente al contratista y demoras en la atención de pedidos.  
- **Utilidad de módulo interno de mensajes con prioridad, historial y estado (`Abierto` / `En proceso` / `Resuelto`):**  
  ☐ Indispensable · **☑ Muy útil** · ☐ Opcional · ☐ No necesario

**P5. Flujo de Estados en Transferencias entre Sucursales (`H8`):**  
- **☑ Flujo por estados:** registrar solicitud (`Pendiente`), descontar al despachar (`En tránsito`) y sumar cuando el destino confirme (`Recibida`)  
- ☐ Traslado inmediato  
- ☐ No aplica  
- **Observación registrada:** Asimismo, señaló que las empresas transportistas incrementan en ocasiones el costo del envío sin justificación aparente, reforzando la necesidad de trazabilidad del despacho y recepción.

**P6. Etiquetado e Impresión de Código de Barras (`H10`):**  
- **Uso actual de etiquetas de barras:** ☐ Sí, en todos los productos · ☐ Solo en algunos · **☑ No usan actualmente**  
- **Utilidad de generación e impresión desde el sistema:** **☑ Muy útil** · ☐ Útil · ☐ Poco útil

**P7. Exportación de Reportes e Inventario *(Planificación)*:**  
- **Reportes requeridos:** **☑ Stock actual por sede · ☑ Alertas de bajo stock · ☑ Kardex de movimientos** · ☐ Rotación ABC *(completado con los requerimientos expresados de control de existencias, ingresos inciertos y reposición)*  
- **Formato preferido:** ☐ Excel / CSV · ☐ PDF · **☑ Ambos formatos**

**P8. Reservas de Mercadería (`H7` — Definición de Alcance):**  
- **Frecuencia de reservas previas:** ☐ Nunca / venta directa · **☑ Ocasional** *(nota: es ocasional y actualmente no se coordina)* · ☐ Frecuente / diario  
- **Cómo debería manejarse:** ☐ No requiere reservas (fuera de alcance) · **☑ Coordinarlo mediante Comunicación Interna** · ☐ Módulo formal de reservas

---

## Sección IV — Evaluación de la Demostración en Vivo (Escala de Likert 1 a 5)

**Escala:** `1 = Muy en desacuerdo` · `2 = En desacuerdo` · `3 = Neutral` · `4 = De acuerdo` · `5 = Muy de acuerdo`

| Cód. | Criterio Evaluado | 1 | 2 | 3 | 4 | 5 | Puntaje |
| :---: | :--- | :-: | :-: | :-: | :-: | :-: | :---: |
| **V1** | La interfaz web es clara, intuitiva y fácil de operar desde mostrador o almacén (`RNF04`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V2** | Registrar especificaciones técnicas (voltaje, encapsulado, tolerancia) y ubicación física evita errores al despachar (`RF02`). | ☐ | ☐ | ☐ | ☐ | **☑** | **5** |
| **V3** | La búsqueda multicriterio y la matriz por sucursal agilizarían la respuesta al cliente (`RF03`, `RNF01`). | ☐ | ☐ | ☐ | ☐ | **☑** | **5** |
| **V4** | El control de entradas, salidas y transferencias mejora la confiabilidad del stock (`RF04`, `RF05`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V5** | Las alertas automáticas de stock mínimo y el reporte de rotación ayudan a planificar compras (`RF07`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V6** | El módulo de comunicación interna entre ventas, almacén y administración reduce descoordinaciones *(Incremento)*. | ☐ | ☐ | ☐ | ☐ | **☑** | **5** * |
| **V7** | La generación de etiquetas con código de barras aporta valor operativo en el orden del almacén *(Mejora)*. | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V8** | En términos generales, el sistema responde a las necesidades reales de una pyme electrónica. | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| | **Promedio general de la Entrevista #1** | — | — | — | — | — | **4.38 / 5.00** |

*\*Nota técnica de tabulación: En el registro original el entrevistado asignó un puntaje de `6` al ítem `V6` para enfatizar su alta valoración del módulo de comunicación interna; al encontrarse la escala Likert definida entre `1` y `5`, dicho valor se normalizó al máximo permitido (`5`).*

---

## Sección V — Retroalimentación Abierta y Mejoras Sugeridas

**P9. Funcionalidad o ajuste considerado indispensable para el uso diario:**  
El entrevistado manifestó que resultaría conveniente disponer de un sistema que le ayude a gestionar su stock y coordinar directamente con los proveedores, evitando contratiempos operativos y sobrecostos imprevistos en envíos u otros gastos.

**P10. Observaciones y síntesis analítica de la entrevista:**  
La entrevista evidenció que el negocio opera de manera íntegramente manual por desconocimiento de herramientas digitales de inventario, dependiendo de un único catálogo digital y de contratistas o intermediarios para el resto de marcas, lo que genera demoras en pedidos, incertidumbre en el ingreso de productos y sobrecostos variables en transporte. El participante valoró muy favorablemente (**promedio 4.38 / 5.00**) la ficha técnica por modelo y código, la rapidez de búsqueda, las alertas de stock mínimo, el seguimiento por estados de envío, la impresión de etiquetas con código de barras y el módulo de comunicación interna para coordinar pedidos y reservas ocasionales.

---

## Sección VI — Constancia de Participación

| Entrevistado(a) | Entrevistador (Grupo 6 – UNA Puno) |
| :--- | :--- |
| **Nombre:** Anónimo | **Nombre:** Equipo Grupo 6 — Ingeniería de Software (UNA Puno) |
| **Cargo / Tienda:** Propietario – Operador integral (Puno, Jr. Ilo) | **Código / Rol:** Equipo de validación de campo |
| **Firma / Sello (opcional):** No consignado (participación anónima) | **Fecha:** 08 / 12 / 2026 |
