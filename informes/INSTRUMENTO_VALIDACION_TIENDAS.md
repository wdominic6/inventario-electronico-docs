# Instrumento de Entrevista y Validación Operativa con Tiendas Electrónicas

**Institución:** Universidad Nacional del Altiplano (UNA Puno) – Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas – Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · Semestre 2026-II · Grupo 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes del Equipo:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Proyecto:** Sistema Web de Gestión Logística e Inventario de Productos Electrónicos  

> **Objetivo y confidencialidad:** El presente instrumento tiene por finalidad recopilar información operativa real de pequeñas y medianas empresas comercializadoras de componentes y equipos electrónicos, así como validar la utilidad, usabilidad y pertinencia de los módulos e incrementos del sistema web desarrollado. Los datos registrados se utilizarán exclusivamente con fines académicos en el marco de la Sección 4.3 (*Validación del producto*) y Anexos del Informe Técnico Final.

---

## Sección I — Datos Generales del Establecimiento y Participante

| Campo | Registro |
| :--- | :--- |
| **Nombre comercial de la tienda / empresa** | ____________________________________________________________ |
| **Ciudad / Dirección referencial** | ____________________________________________________________ |
| **Rubro principal** | ☐ Componentes electrónicos · ☐ Robótica/Arduino · ☐ Eléctrico/Ferretería · ☐ Otro: __________ |
| **Número de locales o depósitos** | ☐ 1 local · ☐ 2 locales · ☐ 3 o más locales (Especificar: ______) |
| **Cantidad aproximada de ítems (SKUs)** | ☐ Menos de 200 · ☐ 200 a 1 000 · ☐ Más de 1 000 |
| **Personal involucrado** | Ventas: ______ persona(s) · Almacén: ______ persona(s) · Administración: ______ persona(s) |
| **Nombre del entrevistado(a)** | ____________________________________________________________ |
| **Cargo / Rol en la tienda** | ☐ Administrador / Propietario · ☐ Personal de Almacén · ☐ Personal de Ventas |
| **Fecha de aplicación** | ____ / ____ / 2026 |

---

## Sección II — Diagnóstico Actual y Validación de Módulos Base (`RF02`, `RF03`, `RF04`, `RF07`)

**P1. Identificación técnica y ubicación física (`RF02`):**  
¿Cómo registran actualmente su inventario y qué atributos técnicos generan mayor confusión al buscar o despachar un componente? ¿Cómo organizan su ubicación física?
- Método actual: ☐ Cuaderno / registro manual · ☐ Hojas de cálculo (Excel) · ☐ Sistema local · ☐ Otro: _______________
- Atributos críticos que generan error: ☐ Voltaje · ☐ Encapsulado (SMD / DIP) · ☐ Tolerancia / Valor nominal · ☐ Modelo / Código SKU
- Forma de ubicación física actual (estante / nivel / casillero / gaveta):  
  ________________________________________________________________________________________

**P2. Rapidez de consulta y exactitud de stock (`RF03`, `RF04`):**  
Cuando un cliente solicita un componente en mostrador, ¿cuánto tiempo toma confirmar si existe stock real (en la misma sede o en otro depósito) y con qué frecuencia se presentan diferencias entre el registro y el inventario físico?
- Tiempo promedio de verificación: ☐ Inmediato (< 30 s) · ☐ 1 a 3 min · ☐ Más de 3 min (requiere ir a revisar físicamente)
- Frecuencia de desfases de stock: ☐ Nunca / casi nunca · ☐ Semanalmente · ☐ Diariamente / muy frecuente
- Comentario breve: ________________________________________________________________________

**P3. Control de desabastecimiento y rotación (`RF07`):**  
¿Cómo detectan actualmente cuando un componente clave está por agotarse y qué tan útil sería recibir alertas automáticas de stock mínimo junto con un reporte de rotación?
- Método actual: ☐ Revisión visual en estantería · ☐ Al momento de atender un pedido · ☐ Reporte manual periódico
- Utilidad de alertas automáticas y rotación ABC: ☐ Muy útil · ☐ Útil · ☐ Poco útil · ☐ No necesario

---

## Sección III — Validación de Incrementos y Alcance del Sistema

**P4. Sistema de Comunicación Interna entre Roles *(Incremento Principal)*:**  
Cuando el personal de ventas en mostrador necesita confirmar existencia física, pedir reposición al almacén o coordinar un envío entre sucursales, ¿qué medio utilizan hoy y qué dificultades ocasiona? ¿Considera útil contar con un módulo interno de comunicación ligado al producto y sucursal dentro del sistema?
- Medio actual: ☐ Verbal / grito / llamada · ☐ WhatsApp personal · ☐ Notas en papel · ☐ Otro: _______________
- Dificultades observadas (olvidos, demoras, falta de historial):  
  ________________________________________________________________________________________
- Utilidad de módulo interno de mensajes con prioridad, historial y estado (`Abierto` / `En proceso` / `Resuelto`):  
  ☐ Indispensable · ☐ Muy útil · ☐ Opcional · ☐ No necesario

**P5. Flujo de Estados en Transferencias entre Sucursales (`H8`):**  
Cuando trasladan mercadería entre sedes o depósitos, ¿cómo prefieren registrar la operación en el sistema?
- ☐ **Flujo por estados:** registrar solicitud (`Pendiente`), descontar al despachar (`En tránsito`) y sumar cuando el destino confirme (`Recibida`)
- ☐ **Traslado inmediato:** descontar en origen y sumar en destino en una sola acción
- ☐ **No aplica:** la tienda opera con un único local / depósito

**P6. Etiquetado e Impresión de Código de Barras (`H10`):**  
¿Utilizan códigos de barras en bolsas, cajas o gavetas? Si el sistema generara e imprimiera una etiqueta con código de barras (Code 128), SKU, nombre y especificaciones técnicas (voltaje/encapsulado), ¿la utilizarían?
- Uso actual de etiquetas de barras: ☐ Sí, en todos los productos · ☐ Solo en algunos · ☐ No usan actualmente
- Utilidad de generación e impresión desde el sistema: ☐ Muy útil · ☐ Útil · ☐ Poco útil

**P7. Exportación de Reportes e Inventario *(Planificación)*:**  
¿Qué información requieren exportar fuera del sistema (para compras a proveedores o auditoría) y en qué formato?
- Reportes requeridos: ☐ Stock actual por sede · ☐ Alertas de bajo stock · ☐ Kardex de movimientos · ☐ Rotación ABC
- Formato preferido: ☐ Excel / CSV · ☐ PDF · ☐ Ambos formatos

**P8. Reservas de Mercadería (`H7` — Definición de Alcance):**  
¿Acostumbran separar o reservar componentes por horas o días para clientes antes de concretar el pago, o la atención es directa en mostrador?
- Frecuencia de reservas previas: ☐ Nunca / venta directa · ☐ Ocasional (se coordina con almacén) · ☐ Frecuente / diario
- Cómo debería manejarse: ☐ No requiere reservas (fuera de alcance) · ☐ Coordinarlo mediante Comunicación Interna · ☐ Módulo formal de reservas

---

## Sección IV — Evaluación de la Demostración en Vivo (Escala de Likert 1 a 5)

Luego de observar la demostración guiada del sistema web (Catálogo Técnico, Buscador Multi-sucursal, Movimientos, Alertas/Dashboard y Comunicación Interna), marque con una **X** su nivel de acuerdo con cada afirmación:  
**Escala:** `1 = Muy en desacuerdo` · `2 = En desacuerdo` · `3 = Neutral` · `4 = De acuerdo` · `5 = Muy de acuerdo`

| Cód. | Criterio Evaluado | 1 | 2 | 3 | 4 | 5 |
| :---: | :--- | :-: | :-: | :-: | :-: | :-: |
| **V1** | La interfaz web es clara, intuitiva y fácil de operar desde mostrador o almacén (`RNF04`). | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V2** | Registrar especificaciones técnicas (voltaje, encapsulado, tolerancia) y ubicación física evita errores al despachar (`RF02`). | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V3** | La búsqueda multicriterio y la matriz por sucursal agilizarían la respuesta al cliente (`RF03`, `RNF01`). | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V4** | El control de entradas, salidas y transferencias mejora la confiabilidad del stock (`RF04`, `RF05`). | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V5** | Las alertas automáticas de stock mínimo y el reporte de rotación ayudan a planificar compras (`RF07`). | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V6** | El módulo de comunicación interna entre ventas, almacén y administración reduce descoordinaciones *(Incremento)*. | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V7** | La generación de etiquetas con código de barras aporta valor operativo en el orden del almacén *(Mejora)*. | ☐ | ☐ | ☐ | ☐ | ☐ |
| **V8** | En términos generales, el sistema responde a las necesidades reales de una pyme electrónica. | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Sección V — Retroalimentación Abierta y Mejoras Sugeridas

**P9. ¿Qué funcionalidad, campo o ajuste específico consideraría indispensable incorporar para utilizar el sistema diariamente en su negocio?**  
____________________________________________________________________________________________  
____________________________________________________________________________________________  

**P10. Observaciones o comentarios adicionales sobre la demostración:**  
____________________________________________________________________________________________  
____________________________________________________________________________________________  

---

## Sección VI — Constancia de Participación

| Entrevistado(a) | Entrevistador (Grupo 6 – UNA Puno) |
| :--- | :--- |
| **Nombre:** ______________________________________ | **Nombre:** ______________________________________ |
| **Cargo / Tienda:** ________________________________ | **Código / Rol:** _________________________________ |
| **Firma / Sello (opcional):** ______________________ | **Fecha y hora:** ____ / ____ / 2026 · ____ : ____ |

---

## Sección VII — Plantilla Interna de Consolidación para el Informe Técnico Final *(Solo uso del Grupo 6 — Sección 4.3)*

> **Nota para el equipo:** Completar esta tabla después de aplicar la ficha en 2 o 3 tiendas electrónicas para redactar la Sección 4.3 (*Validación del producto*) del Informe Técnico Final.

### 7.1 Participantes Consolidados

| Tienda / Pyme | Ciudad | Cargo del Entrevistado | N.º de Sedes | Hallazgo Principal |
| :--- | :--- | :--- | :---: | :--- |
| *Tienda 1:* | | | | |
| *Tienda 2:* | | | | |
| *Tienda 3:* | | | | |

### 7.2 Tabulación de Puntuaciones Likert (1 a 5)

| Criterio | Tienda 1 | Tienda 2 | Tienda 3 | Promedio | Interpretación para Sección 4.3 |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **V1** (Usabilidad `RNF04`) | | | | | |
| **V2** (Ficha técnica `RF02`) | | | | | |
| **V3** (Rapidez búsqueda `RF03`) | | | | | |
| **V4** (Movimientos `RF04`/`RF05`) | | | | | |
| **V5** (Alertas y rotación `RF07`) | | | | | |
| **V6** (Comunicación interna) | | | | | |
| **V7** (Etiquetado barras) | | | | | |
| **V8** (Adecuación general) | | | | | |
| **Promedio Global** | — | — | — | | |
