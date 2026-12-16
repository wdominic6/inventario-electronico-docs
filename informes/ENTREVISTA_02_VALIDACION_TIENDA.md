# Entrevista y Validación Operativa #2 – Tienda «Universal» (Puno, Jr. Lampa)

**Institución:** Universidad Nacional del Altiplano (UNA Puno) – Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas – Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · Semestre 2026-II · Grupo 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes del Equipo:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  

> **Nota metodológica:** El presente documento consolida las respuestas registradas en la segunda entrevista de campo realizada el **08/12/2026 (11:30 h)** en el establecimiento comercial **Universal** (Puno, Jr. Lampa), empleado como evidencia empírica para la Sección 4.3 (*Validación del producto*) y los Anexos del Informe Técnico Final.

---

## Sección I — Datos Generales del Establecimiento y Participante

| Campo | Registro |
| :--- | :--- |
| **Nombre comercial de la tienda / empresa** | Universal |
| **Ciudad / Dirección referencial** | Puno, Jr. Lampa |
| **Rubro principal** | **☑ Componentes electrónicos** · ☐ Robótica/Arduino · ☐ Eléctrico/Ferretería · ☐ Otro |
| **Número de locales o depósitos** | **☑ 1 local** · ☐ 2 locales · ☐ 3 o más locales |
| **Cantidad aproximada de productos (SKUs)** | ☐ Menos de 200 · ☐ 200 a 1 000 · **☑ Más de 1 000** |
| **Personal en la tienda** | Ventas: — · Almacén: — · **Administración / Gerencia: X** |
| **Nombre completo del entrevistado(a)** | Anónimo |
| **Cargo / Rol del participante** | **☑ Administrador / Propietario** · ☐ Personal de Almacén · ☐ Personal de Ventas |
| **Fecha y hora de aplicación** | 08 / 12 / 2026 · 11 : 30 |

---

## Sección II — Diagnóstico Actual y Validación de Módulos Base (`RF02`, `RF03`, `RF04`, `RF07`)

**P1. Identificación técnica y ubicación física (`RF02`):**  
- **Método actual:** ☐ Cuaderno / manual · ☐ Excel / hojas de cálculo · **☑ Sistema local** · ☐ Otro  
- **Datos críticos con error:** Sin errores específicos consignados en la ficha (operan con sistema local propio).  
- **Organización en estanterías / gavetas:** No consignado en detalle.

**P2. Rapidez de consulta y exactitud de stock (`RF03`, `RF04`):**  
- **Tiempo para confirmar stock:** **☑ Inmediato (< 30 s)** · ☐ 1 a 3 min · ☐ Más de 3 min  
- **Frecuencia de desfases entre registro y stock real:** No consignado.  
- **Observación:** Al operar con un sistema informático local, la verificación de existencias en mostrador se realiza en menos de 30 segundos.

**P3. Control de desabastecimiento y rotación (`RF07`):**  
- **Detección actual:** No marcado en casillas fijas.  
- **Utilidad de alertas automáticas y reporte de rotación ABC:** No marcado en casillas fijas.  
- **Observación registrada:** *«Sistema de inventario»* (cuentan actualmente con un sistema local de ventas e inventario para dicho control).

---

## Sección III — Validación de Incrementos y Definición de Alcance

**P4. Sistema de Comunicación Interna entre Roles *(Incremento Principal)*:**  
- **Medio actual / Observación registrada:** *«No posee almacén, una sola sucursal o tienda.»*  
- *(Nota: aunque el negocio opera en un único local sin almacén separado, en la evaluación de la demostración asignó el puntaje máximo `5/5` al criterio V6 de comunicación interna entre roles).*

**P5. Estados en Transferencias entre Sucursales (`H8`):**  
- **Respuesta registrada:** `—` *(No aplica en su operación actual por contar con un único local comercial).*

**P6. Etiquetado con Código de Barras (`H10`):**  
- **Uso actual de código de barras:** **☑ En todos los productos** · ☐ En algunos · ☐ No se utiliza actualmente  
- **Utilidad de imprimir etiquetas (Code 128 + SKU + voltaje/encapsulado):** No marcado en casilla fija *(valorado con `5/5` en V7 de la demostración).*

**P7. Exportación de Reportes e Inventario *(Planificación)*:**  
- **Reportes requeridos:** **☑ Inventario por sucursal** · ☐ Alertas de reposición · ☐ Kardex · ☐ Rotación ABC  
- **Formato preferido:** No especificado en casilla adicional.

**P8. Reservas de Mercadería (`H7` — Alcance):**  
- **Observación registrada:** *«A letra, o al contado.»* (la atención comercial se realiza de manera directa al contado o bajo modalidad a letra, sin requerir un módulo formal de reservas previas de stock).

---

## Sección IV — Evaluación de la Demostración en Vivo (Escala de Likert 1 a 5)

**Escala:** `1 = Muy en desacuerdo` · `2 = En desacuerdo` · `3 = Neutral` · `4 = De acuerdo` · `5 = Muy de acuerdo`

| Cód. | Criterio Evaluado | 1 | 2 | 3 | 4 | 5 | Puntaje |
| :---: | :--- | :-: | :-: | :-: | :-: | :-: | :---: |
| **V1** | La interfaz web es clara, intuitiva y adecuada para el trabajo diario en mostrador o almacén (`RNF04`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V2** | Registrar parámetros técnicos (voltaje, encapsulado, tolerancia) y ubicación física reduce errores al despachar (`RF02`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V3** | La búsqueda multicriterio y la matriz de stock por sucursal agilizarían la atención al cliente (`RF03`, `RNF01`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V4** | El registro de entradas, salidas y transferencias mejora el control y trazabilidad del inventario (`RF04`, `RF05`). | ☐ | ☐ | ☐ | ☐ | **☑** | **5** |
| **V5** | Las alertas automáticas de stock mínimo y el reporte de rotación apoyan la planificación de compras (`RF07`). | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| **V6** | Contar con comunicación interna entre ventas, almacén y administración evita descoordinaciones *(Incremento)*. | ☐ | ☐ | ☐ | ☐ | **☑** | **5** |
| **V7** | La generación de etiquetas imprimibles con código de barras aporta orden en el almacén *(Mejora)*. | ☐ | ☐ | ☐ | ☐ | **☑** | **5** |
| **V8** | En general, la solución cubre las necesidades logísticas prioritarias de una tienda electrónica. | ☐ | ☐ | ☐ | **☑** | ☐ | **4** |
| | **Promedio general de la Entrevista #2** | — | — | — | — | — | **4.38 / 5.00** |

---

## Sección V — Retroalimentación Abierta y Mejoras Sugeridas

**P9. Funcionalidad, campo o ajuste específico considerado indispensable para el uso diario:**  
*«El entrevistado nos dio a conocer que ya poseía un sistema de ventas e inventario.»*

**P10. Síntesis analítica de la entrevista:**  
La entrevista aplicada en la tienda especializada *Universal* (catálogo superior a 1 000 SKUs) permitió contrastar el sistema propuesto frente a un comercio que ya opera con software local y **utiliza código de barras en el 100 % de sus productos**. El participante otorgó un promedio global de **4.38 / 5.00**, destacando con puntaje máximo (**5/5**) la trazabilidad de entradas, salidas y transferencias (`V4`), la comunicación interna entre áreas (`V6`) y el etiquetado con código de barras (`V7`), y señalando la necesidad prioritaria de exportar el **inventario por sucursal** (`P7`). Este hallazgo fundamenta la incorporación en el Sprint 3 de soporte directo para lectura por escáner de código de barras, impresión de etiquetas en lote y exportación real de reportes en formatos CSV/Excel y PDF.

---

## Sección VI — Constancia de Participación

| Participante de la tienda entrevistada | Entrevistador (Grupo 6 – UNA Puno) |
| :--- | :--- |
| **Nombre:** Anónimo | **Nombre:** Equipo Grupo 6 — Ingeniería de Software (UNA Puno) |
| **Cargo / Tienda:** Administrador / Propietario — Universal (Jr. Lampa) | **Rol en proyecto:** Equipo de validación de campo |
| **Firma / Sello (opcional):** No consignado | **Fecha y hora:** 08 / 12 / 2026 · 11 : 30 |
