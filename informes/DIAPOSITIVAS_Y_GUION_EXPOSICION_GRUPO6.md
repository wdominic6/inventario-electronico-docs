# Guion de Diapositivas y Exposición Final — Grupo 6

**Institución:** Universidad Nacional del Altiplano (UNA Puno) · Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas · Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · **Semestre:** 2026-II · **Grupo:** 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes activos:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Entregable vinculado:** `docs#17` (*Diapositivas de exposición y 2 ensayos con demo en vivo*)  

> **Duración total recomendada:** 18 minutos (**11 minutos** de presentación con 15 diapositivas + **7 minutos** de demostración en vivo sobre entorno integrado).

---

## 1. Estructura de Diapositivas (15 Láminas)

| N.º | Título de la Diapositiva | Contenido Clave (Síntesis Visual) | Recurso / Imagen Sugerida | Expositor | Tiempo |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **01** | **Portada Institucional** | Título del sistema, UNA Puno, EPIS, Curso Ingeniería de Software 2026-II, Docente Ing. Marga Isabel Ingaluque Arapa, Grupo 6. | Logo institucional + [01_login.png](../prototipos/01_login.png) | **William** | 0:30 |
| **02** | **Problemática y Necesidad Operativa** | Inventarios manuales en pyme electrónica; desfase stock físico vs. lógico; alta especificidad técnica (`voltaje`, `encapsulado`, `tolerancia`); operación aislada entre sedes. | Esquema problema → efectos → solución | **Carlos** | 0:45 |
| **03** | **Objetivos y Alcance Real Logrado** | Objetivo general y 4 objetivos específicos (`OE1`–`OE4`); 8 RF + 5 RNF; qué quedó incluido y qué quedó fuera de alcance (e-commerce, pasarelas, SUNAT, planillas, apps nativas, OC formales, reservas bloqueantes). | Tabla resumen de alcance | **Carlos** | 0:45 |
| **04** | **Antecedentes y su Aplicación Directa en el Software** | Cómo se materializaron los 4 antecedentes APA 7: **Lima Camizan (2024)** → Modelo ABC valorizado + Pareto + `FOR UPDATE`; **Part-DB (s. f.)** → fichas técnicas + Code 128B + escáner; **Chávez Palomino (2024)** → PHP/MySQL + KPIs salud; **Lugmaña Llumiquinga (2025)** → SPA + API REST + Postman. | Matriz de 4 tarjetas (Antecedente → Implementación verificable) | **William** | 1:00 |
| **05** | **Proceso Scrum Adaptado (3 Sprints)** | **Sprint 1 (Sem. 4–10):** Requisitos, UML, DER, Sanctum y Catálogo. **Sprint 2 (Sem. 11–14):** Motor ACID, Transferencias `H8`, Consultas, Alertas, Comunicación Interna, Code 128B y Docker Prod. **Sprint 3 (Sem. 15–17):** Validación de campo, ABC valorizado/Pareto, CSV/PDF, Escáner/Lote y Proveedores. | Línea de tiempo horizontal (`19/19 HU`) | **William** | 0:45 |
| **06** | **Arquitectura de Software y Stack Real** | SPA **Vue 3.5 (Pinia 4, Vue Router 5, Vite 8)** + API REST **Laravel 13 (PHP 8.4, Sanctum 4.0)** + **MySQL 8.4 LTS (InnoDB)** + **Docker Compose & Nginx**. | [04_componentes.png](../uml/render/04_componentes.png) | **Anthony** | 0:50 |
| **07** | **Modelo de Datos (`DER v2`) y Diseño de Clases** | **31 tablas** normalizadas en MySQL 8.4 (`mensajes_internos`, `transferencias`, `detalles_transferencia`, `movimientos_kardex`, `proveedores`, EAV técnico); capa de servicios (`StockTransactionService`, `ReportAnalyticsService`, `AuditService`). | [02_clases_dominio.png](../uml/render/02_clases_dominio.png) | **Anthony** | 0:50 |
| **08** | **Concurrencia ACID y Flujo de Transferencias (`H8`)** | Bloqueo pesimista `SELECT ... FOR UPDATE` con orden determinista contra *deadlocks* y respuesta `409 Conflict` ante sobregiro; máquina de estados `Pendiente → En tránsito → Recibida Completa/Parcial`. | [03a_secuencia_concurrencia.png](../uml/render/03a_secuencia_concurrencia.png) + [03b_secuencia_transferencias.png](../uml/render/03b_secuencia_transferencias.png) | **William** | 1:00 |
| **09** | **Incremento Funcional: Comunicación Interna y Etiquetas Code 128B** | Hilos operativos por rol con prioridad y estados (`Abierto → En proceso → Resuelto`), atajo `Coordinar` y generación SVG ISO/IEC 15417 individual y en lote + Modo Escáner `F2`. | [12_comunicacion_interna.png](../prototipos/12_comunicacion_interna.png) + [04_etiquetas_code128_lote.png](../prototipos/04_etiquetas_code128_lote.png) | **Carlos** | 0:45 |
| **10** | **Analítica Estratégica: Dashboard y Modelo ABC con Curva de Pareto** | Índice de Salud del Inventario (%), valorización por sede/categoría, clasificación ABC global en servidor (`A 0–80 %`, `B 80–95 %`, `C 95–100 %`) y exportación real CSV UTF-8 BOM / PDF. | [02_dashboard_gerencial.png](../prototipos/02_dashboard_gerencial.png) + [08_rotacion_abc_pareto.png](../prototipos/08_rotacion_abc_pareto.png) | **William** | 0:50 |
| **11** | **Calidad Técnica y Pruebas Automatizadas** | **PHPUnit 12:** 48 pruebas (2 133 aserciones) en MySQL 8.4; **Concurrencia `FOR UPDATE`** verificada con procesos paralelos; **Laravel Pint:** 168 archivos PASS; **Newman/Postman:** 79 requests; **Oxlint/ESLint + Vite:** 126 módulos; **CI/CD** verde en los 3 repositorios técnicos. | Evidencia de CI/CD verde y tabla `P01`–`P19` | **Anthony** | 0:50 |
| **12** | **Validación Operativa en Campo (`n = 2`, Puno)** | Demostraciones guiadas en tienda eléctrico-ferretera (Jr. Ilo) y tienda especializada *Universal* (Jr. Lampa, `>1 000 SKUs`). Promedio **4.38 / 5.00 (87.5 %)**; consenso **100 %** en exportación CSV/PDF e impacto directo en las mejoras del Sprint 3. | Tabla Likert (`V1`–`V8`) + hallazgos `P7`–`P9` | **Carlos** | 0:50 |
| **13** | **Despliegue Reproducible (Docker Compose + Nginx)** | Comparación dev (`compose.yaml`) vs. staging/producción (`compose.prod.yaml` en `:8080`, `APP_DEBUG=false`, MySQL aislado en red privada, cabeceras endurecidas). | [05_despliegue_docker.png](../uml/render/05_despliegue_docker.png) | **Anthony** | 0:40 |
| **14** | **Demostración en Vivo del Sistema (Transición a Demo)** | Escenario guiado continuo entre roles (`Ventas` → `Almacén` → `Administrador`) sobre la aplicación desplegada. | Checklist de los 3 actos de la demo | **Todos** | — |
| **15** | **Conclusiones y Trabajo Futuro** | Cumplimiento 100 % (`19/19 HU`, `8/8 RF`, `5/5 RNF`), trazabilidad completa y mejoras futuras sugeridas (impresión térmica ESC/POS, notificaciones WebSocket, ciclo formal de compras). | Resumen de métricas finales | **William** | 0:40 |

---

## 2. Guion de Demostración en Vivo (7 Minutos)

**Preparación previa (antes de exponer):**
1. Verificar contenedores activos (`docker compose -f infra/compose.yaml up -d` o `infra/compose.prod.yaml` en `:8080`).
2. Tener tres pestañas o sesión lista con credenciales: `ventas@inventario.test` (`Ventas#2026`), `almacen@inventario.test` (`Almacen#2026`) y `admin@inventario.test` (`Admin#2026`).

### Acto 1 — Rol Personal de Ventas (Mostrador, ~2:00 min) — *Carlos / William*
1. Iniciar sesión como `ventas@inventario.test` y mostrar que el menú lateral **oculta automáticamente** Almacén, Usuarios, Auditoría, Dashboard y Rotación ABC (`RBAC`).
2. Abrir **Consultas → Consulta de Stock** (`/consultas/stock`), pulsar `F2` para demostrar el **Modo Escáner**, buscar un componente (ej. `ESP32` o `RES-CF-10K`) y mostrar la **matriz multi-sucursal** con estante/nivel/casillero.
3. Demostrar el filtro **Solo con stock disponible** y descargar una consulta usando **Exportar CSV (Excel)**.
4. Abrir **Reportes → Alertas de Stock**, ubicar un componente con déficit y pulsar el botón **`Coordinar`**: mostrar cómo se abre `/comunicaciones` pre-llenado, enviar un mensaje de prioridad `Alta` hacia `Almacén` y cerrar sesión.

### Acto 2 — Rol Personal de Almacén (Operación Logística, ~2:30 min) — *Anthony / William*
1. Iniciar sesión como `almacen@inventario.test` y señalar el **contador numérico rojo** en **Comunicación** del menú lateral.
2. Abrir `/comunicaciones`, responder el hilo enviado por Ventas y cambiar su estado a **`En proceso`** / **`Resuelto`**.
3. Ir a **Almacén → Entradas** (`/almacen/entradas`), seleccionar un proveedor desde el **Directorio Referencial de Proveedores** (`/proveedores`), usar **`F2` + SKU + `Enter`** para agregar el producto por escáner y registrar la entrada.
4. Ir a **Almacén → Transferencias (Estados)** (`/almacen/transferencias-estado`), crear una solicitud (`Pendiente`), hacer clic en **Despachar** (`En tránsito`) y mostrar cómo recién al despachar descuenta origen, luego **Confirmar recepción** (`Recibida`).
5. Abrir **Catálogo → Productos** (`/catalogo`), abrir **Imprimir etiquetas (Lote)** (`Code 128B`) y mostrar la vista previa o modal de etiqueta; cerrar sesión.

### Acto 3 — Rol Administrador (Gerencia, Analítica y Auditoría, ~2:30 min) — *William / Anthony*
1. Iniciar sesión como `admin@inventario.test` y abrir **Reportes → Dashboard Gerencial** (`/reportes/dashboard`): explicar los KPIs, el **Índice de Salud de Inventario (%)** y la valorización comparativa por sede y categoría.
2. Abrir **Reportes → Rotación ABC** (`/reportes/rotacion`): cambiar entre criterio **Valorizado (`S/`)** y **Volumen**, explicar la **Curva de Pareto SVG** (`80 % / 95 %`), las políticas de control recomendadas y pulsar **Exportar CSV (Excel)** / **Imprimir PDF**.
3. Ir a **Reportes → Kardex** (`/reportes/kardex`) y mostrar los asientos automáticos recién generados por la entrada y transferencia de la demo.
4. Cerrar en **Administración → Auditoría** (`/usuarios/auditoria`) demostrando que toda la secuencia ejecutada durante la exposición quedó registrada en `logs_auditoria` con actor, acción y fecha/hora.

---

## 3. Plan de Ensayos Previos (`docs#17`)

1. **Ensayo #1 (Técnico — Verificación de datos y tiempos):** cronometrar la transición entre los 3 roles (meta ≤ 7 min), comprobar que no queden búsquedas vacías y verificar descargas CSV/PDF en navegador.
2. **Ensayo #2 (Sincronización de expositores y preguntas):** practicar el paso de palabra entre William, Anthony y Carlos ante fallos simulados (ej. intento de salida superior al stock disponible para demostrar el `409 Conflict` en vivo) y repasar las respuestas del banco siguiente.

---

## 4. Banco de 10 Preguntas Probables del Jurado / Docente

1. **¿Cómo garantizan que dos sucursales o usuarios concurrentes no dejen el stock en negativo?**  
   *Respuesta:* Todas las salidas y despachos se envuelven en transacciones ACID (`DB::transaction`) sobre MySQL 8.4 InnoDB usando bloqueo pesimista a nivel de fila (`SELECT ... FOR UPDATE` / `lockForUpdate()`) con ordenamiento determinista de ítems y sedes para prevenir *deadlocks*. Si el saldo bloqueado es menor a la cantidad solicitada, el backend ejecuta *rollback* y retorna HTTP `409 Conflict`. Esto está probado con procesos paralelos reales en `StockConcurrencyFeatureTest`.
2. **¿Por qué cambiaron de PostgreSQL / JWT (previstos al inicio) a MySQL 8.4 LTS y Laravel Sanctum 4.0?**  
   *Respuesta:* MySQL 8.4 LTS con InnoDB cubre el bloqueo pesimista `FOR UPDATE`, restricciones `CHECK` nativas y mayor ligereza operativa en contenedores Docker para el equipo; Laravel Sanctum 4.0 es el mecanismo oficial y nativo de Laravel 13 para emitir y revocar *Bearer Tokens* (`personal_access_tokens`) con expiración y cierre de sesión real en base de datos, evitando complejidad innecesaria de rotación externa de llaves JWT.
3. **¿Cómo aplicaron concretamente los antecedentes citados en el software y no solo en el marco teórico?**  
   *Respuesta:* De **Lima Camizan (2024)** se implementó la clasificación ABC global en servidor (`ReportAnalyticsService`) con cálculo valorizado (`cantidad × costo_unitario`), umbrales 80 %/95 %, Curva de Pareto SVG y el rigor de pruebas `FOR UPDATE`. De **Part-DB (s. f.)** se adoptó la ficha técnica electrónica, el generador nativo Code 128B individual/en lote y el modo escáner `F2`. De **Chávez Palomino (2024)** el stack PHP/MySQL con Scrum y el Índice de Salud/valorización en Dashboard; y de **Lugmaña Llumiquinga (2025)** la SPA responsiva sobre API REST verificada con Postman/Newman.
4. **¿Por qué el módulo de Comunicación Interna sustituyó o evitó implementar un módulo formal de reservas de mercadería (`H7`)?**  
   *Respuesta:* Las entrevistas de campo confirmaron que una tienda opera sin reservas (`al contado o a letra`) y la otra las necesita solo de forma ocasional coordinándolas con almacén. Mantener las reservas bloqueantes fuera de alcance evitó acoplar bloqueos temporales de stock y se resolvió operativamente con el módulo de **Comunicación Interna** y su atajo contextual `Coordinar`.
5. **¿Qué tablas existen en el DER v2 y cuáles están parcialmente cubiertas?**  
   *Respuesta:* El esquema tiene **31 tablas** reales en MySQL 8.4 (`28` de dominio + `personal_access_tokens`, `sessions` y `migrations`). Las bajas por deterioro o uso interno se registran en `salidas_inventario` + `Ajuste Negativo` en `movimientos_kardex` sin interfaz separada sobre `ajustes_inventario`/`detalles_ajuste`; y `proveedores` se expuso en Sprint 3 como directorio referencial sin módulo formal de Órdenes de Compra (fuera de alcance).
6. **¿Dónde se valida la seguridad de roles: solo en el menú de Vue o también en el servidor?**  
   *Respuesta:* En ambos niveles. Vue Router (`protect`/`protegerRutaEquipo`) oculta menús y redirige a `/sin-acceso`, mientras la seguridad real se impone en Laravel mediante el middleware `auth:sanctum` y `RoleMiddleware` en `api_transaccional.php` y `api_consultas.php`, devolviendo HTTP `401` o `403` ante cualquier petición directa vía API.
7. **¿Por qué reorganizaron el proyecto de 4 sprints a 3 sprints y cómo afectó el retiro de un integrante?**  
   *Respuesta:* Tras el retiro de Quispe Huaman Franklin Victor en noviembre, el equipo activo de tres integrantes consolidó el trabajo en **3 Sprints** sincronizados con las semanas del sílabo (Sprint 1: Sem. 4–10; Sprint 2: Sem. 11–14; Sprint 3: Sem. 15–17), reasignando al Líder Técnico los módulos de Consultas, Reportes y estabilización Frontend sin recortar ninguna funcionalidad comprometida.
8. **¿Qué aportaron las entrevistas de validación en campo del Sprint 3?**  
   *Respuesta:* Participaron dos comercios de Puno (Jr. Ilo y tienda *Universal* en Jr. Lampa), obteniendo **4.38 / 5.00 (87.5 %)** de aceptación. La entrevista evidenció un consenso del **100 %** en exportar reportes en Excel/CSV y PDF, la necesidad de escáner e impresión en lote para catálogos de `>1 000 SKUs` y la conveniencia de un directorio referencial de proveedores, todo lo cual se implementó en el Sprint 3.
9. **¿Cómo garantizan la seguridad al exportar archivos CSV hacia Excel?**  
   *Respuesta:* `ReportExportController` emite respuestas *streamed* con cabecera UTF-8 BOM (`\xEF\xBB\xBF`) para correcta lectura de tildes/eñes en Microsoft Excel, aplica los mismos filtros y permisos `RoleMiddleware` que la vista (`403` para `ventas` en Kardex y Rotación ABC) y sanea celdas que inician con `=`, `+`, `-` o `@` anteponiendo `'` para neutralizar ataques de inyección de fórmulas CSV (*CSV Injection*).
10. **¿Qué métricas reales respaldan la estabilidad del sistema?**  
    *Respuesta:* Suite **PHPUnit 12** con **48 pruebas y 2 133 aserciones** aprobadas sobre MySQL 8.4, **Laravel Pint** en **168 archivos** sin fallos, colección **Postman/Newman** con **79 solicitudes** cubriendo Sprints 1–3, **Oxlint / ESLint** con 0 errores, compilación **Vite 8** de **126 módulos** y pipelines CI en verde en los repositorios de backend, frontend e infraestructura.
