# Manual de Usuario por Rol — Sistema Web de Gestión Logística e Inventario de Productos Electrónicos

**Institución:** Universidad Nacional del Altiplano (UNA Puno) · Facultad de Ingeniería Mecánica Eléctrica, Electrónica y Sistemas · Escuela Profesional de Ingeniería de Sistemas  
**Curso:** Ingeniería de Software · **Semestre:** 2026-II · **Grupo:** 6  
**Docente:** Ing. Marga Isabel Ingaluque Arapa  
**Integrantes:** Quispe Cruz Anthony Junior · Tito Monteagudo William Dominic · Vilca Carpio Carlos Daniel  
**Entregable vinculado:** `docs#16` (*Manual de Usuario por rol: Administrador, Almacén, Ventas*) y Anexos del Informe Técnico Final  

---

## 1. Requisitos de Acceso e Inicio de Sesión

El sistema es una aplicación web responsiva (**Vue.js 3.5 + Laravel 13 API REST + MySQL 8.4 LTS**) accesible desde navegadores modernos (**Google Chrome**, **Mozilla Firefox** o **Microsoft Edge**) en resoluciones desde `360 px` hasta `1920 px`.

- **URL de acceso en entorno de desarrollo:** `http://localhost:5173` (API en `http://localhost:8000`).
- **URL de acceso en entorno integrado de pruebas (`compose.prod.yaml`):** `http://localhost:8080`.

### 1.1 Cuentas de Acceso Iniciales (Datos Semilla)

| Rol | Correo Electrónico | Contraseña Inicial | Perfil Operativo |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin@inventario.test` | `Admin#2026` | Control total: seguridad, sucursales, catálogo, movimientos, reportes estratégicos (Dashboard y ABC), auditoría y comunicación. |
| **Personal de Almacén** | `almacen@inventario.test` | `Almacen#2026` | Gestión de catálogo, etiquetas Code 128, ubicaciones, proveedores, entradas, salidas, transferencias por estados, Kardex y comunicación. |
| **Personal de Ventas** | `ventas@inventario.test` | `Ventas#2026` | Consulta de stock y disponibilidad multi-sucursal, modo escáner, alertas de bajo stock, exportación de stock/alertas y comunicación interna. |

### 1.2 Inicio de Sesión

1. Ingrese a `/login`.
2. Escriba su correo electrónico y contraseña en el formulario ([01_login.png](../prototipos/01_login.png)).
3. Presione **Ingresar al sistema**. El sistema validará sus credenciales mediante **Laravel Sanctum (Bearer Token)** y cargará automáticamente el menú lateral filtrado según su rol.
4. Si intenta acceder manualmente a una ruta restringida para otro perfil, el sistema mostrará la pantalla de **Acceso denegado** (`/sin-acceso`). Si la sesión expira o el token es revocado, redirigirá automáticamente a `/login`.

---

## 2. Matriz de Acceso a Módulos por Rol

| Sección / Módulo | Ruta SPA | Administrador | Almacén | Ventas |
| :--- | :--- | :---: | :---: | :---: |
| **Catálogo → Productos (y Etiquetas Code 128)** | `/catalogo` | Lectura y Edición | Lectura y Edición | Solo Lectura + Etiquetas |
| **Catálogo → Categorías** | `/categorias` | Lectura y Edición | Lectura y Edición | Solo Lectura |
| **Catálogo → Sucursales** | `/sucursales` | Lectura y Edición | Solo Lectura | Solo Lectura |
| **Catálogo → Ubicaciones** | `/ubicaciones` | Lectura y Edición | Lectura y Edición | Solo Lectura |
| **Catálogo → Proveedores** | `/proveedores` | Lectura y Edición | Lectura y Edición | Solo Lectura |
| **Almacén → Movimientos / Entradas / Salidas / Traslados** | `/almacen/*` | Acceso Total | Acceso Total | Sin acceso (`403`) |
| **Almacén → Transferencias (Estados H8)** | `/almacen/transferencias-estado` | Acceso Total | Acceso Total | Sin acceso (`403`) |
| **Almacén → Historial** | `/almacen/historial` | Acceso Total | Acceso Total | Sin acceso (`403`) |
| **Consultas → Consulta de Stock (Modo Escáner)** | `/consultas/stock` | Acceso Total + Exportar | Acceso Total + Exportar | Acceso Total + Exportar |
| **Consultas → Disponibilidad por Sucursal** | `/consultas/disponibilidad` | Acceso Total | Acceso Total | Acceso Total |
| **Reportes → Dashboard Gerencial** | `/reportes/dashboard` | Acceso Total | Sin acceso (`403`) | Sin acceso (`403`) |
| **Reportes → Alertas de Stock** | `/reportes/alertas` | Acceso Total + Exportar | Acceso Total + Exportar | Acceso Total + Exportar |
| **Reportes → Rotación ABC (Curva de Pareto)** | `/reportes/rotacion` | Acceso Total + Exportar | Sin acceso (`403`) | Sin acceso (`403`) |
| **Reportes → Kardex de Producto** | `/reportes/kardex` | Acceso Total + Exportar | Acceso Total + Exportar | Sin acceso (`403`) |
| **Administración → Usuarios y Auditoría** | `/usuarios`, `/usuarios/auditoria` | Acceso Total | Sin acceso (`403`) | Sin acceso (`403`) |
| **Comunicación Interna (Badge en barra lateral)** | `/comunicaciones` | Acceso Total | Acceso Total | Acceso Total |

---

## 3. Guía para el Perfil Administrador

El Administrador supervisa toda la infraestructura logística, los usuarios del sistema y la analítica estratégica de inventario.

### 3.1 Dashboard Gerencial e Indicadores de Salud
- Ingrese a **Reportes → Dashboard Gerencial** (`/reportes/dashboard`, [02_dashboard_gerencial.png](../prototipos/02_dashboard_gerencial.png)).
- Visualizará las tarjetas KPI principales: **SKUs Activos**, **Valor del Inventario (`S/`)**, **Alertas de Stock**, **Movimientos Hoy / Semana**, **Sucursales Operativas** y el **Índice de Salud de Inventario (%)** junto con el conteo de quiebres críticos (`stock = 0`).
- En la parte inferior podrá comparar la **Valorización por Sucursal** y la **Valorización por Categoría** para identificar dónde se concentra el capital inmovilizado.

### 3.2 Modelo ABC Valorizado, Curva de Pareto y Exportación
- Ingrese a **Reportes → Rotación ABC** (`/reportes/rotacion`, [08_rotacion_abc_pareto.png](../prototipos/08_rotacion_abc_pareto.png)).
- Filtre por rango de fechas, sucursal y criterio de clasificación:
  - **Valorizado (`Cantidad × Costo S/`)**: prioriza los componentes por impacto económico (`Clase A`: 0–80 % del valor acumulado, `Clase B`: 80–95 %, `Clase C`: 95–100 %).
  - **Volumen físico (`Unidades`)**: prioriza por cantidad de unidades movilizadas.
- Analice el gráfico de **Curva de Pareto ABC** (barras por clase y línea acumulada con umbrales al 80 % y 95 %) y revise en la tabla la columna de **Política de Control** recomendada.
- Utilice los botones **Exportar CSV (Excel)** o **Imprimir / PDF** para descargar o imprimir el reporte oficial.

### 3.3 Gestión de Sucursales, Usuarios y Bitácora de Auditoría
- **Sucursales (`/sucursales`):** permite crear, editar o desactivar sedes. Por integridad referencial, el sistema impide eliminar una sucursal si tiene ubicaciones o existencias asociadas (`409 Conflict`).
- **Usuarios (`/usuarios`):** en **Administración → Usuarios**, cree cuentas asignando rol (`Administrador`, `Almacén`, `Ventas`), sucursal predeterminada y estado (`Activo` / `Inactivo`). El sistema protege al administrador con sesión iniciada para evitar su propia desactivación.
- **Bitácora de Auditoría (`/usuarios/auditoria`, [13_usuarios_auditoria.png](../prototipos/13_usuarios_auditoria.png)):** consulte el historial inalterable filtrando por usuario, tipo de acción (`auth.login`, `inventory.entry`, `inventory.exit`, `transfer.*`, `supplier.*`, `user.*`) y rango de fechas, inspeccionando valores anteriores y posteriores.

---

## 4. Guía para el Perfil Personal de Almacén

El personal de Almacén gestiona el catálogo técnico, proveedores, estanterías físicas, movimientos transaccionales y transferencias entre sedes.

### 4.1 Catálogo Técnico, Proveedores y Etiquetado Code 128B
- **Productos (`/catalogo`, [03_catalogo_tecnico.png](../prototipos/03_catalogo_tecnico.png)):** registre y edite componentes con `SKU`, `Código de barras`, `Categoría`, `Marca`, `Modelo`, precios y costos decimales (`step="0.01"`), `stock_minimo` y especificaciones técnicas (`voltage`, `package_type`, `tolerance`, etc.).
- **Etiqueta individual:** presione el botón **Etiqueta** en la fila de cualquier producto para previsualizar e imprimir su etiqueta **Code 128B** con especificaciones electrónicas.
- **Etiquetas en lote ([04_etiquetas_code128_lote.png](../prototipos/04_etiquetas_code128_lote.png)):** pulse **Imprimir etiquetas (Lote)** en la barra superior de `/catalogo`, seleccione los productos deseados, el número de copias (`1–10`) y el diseño de columnas de la planilla multipágina para imprimir.
- **Ubicaciones (`/ubicaciones`) y Proveedores (`/proveedores`, [11_proveedores.png](../prototipos/11_proveedores.png)):** administre estantes, niveles y casilleros por sucursal, así como el directorio referencial de proveedores (`razón social`, `RUC`, contacto, teléfono y correo). Si un proveedor tiene entradas históricas, al eliminar se realiza una baja lógica (`inactivo`) para preservar el historial.

### 4.2 Registro de Entradas, Salidas y Modo Escáner (`F2`)
- Ingrese a **Almacén → Entradas** (`/almacen/entradas`, [06_movimientos_entradas.png](../prototipos/06_movimientos_entradas.png)) o **Salidas** (`/almacen/salidas`).
- **Autocompletado de proveedor (en Entradas):** seleccione o escriba un proveedor del directorio referencial (`supplier_id`).
- **Modo Escáner USB/HID:** presione la tecla **`F2`** o haga clic en el campo de escáner, lea el código de barras (o escriba el `SKU`) y pulse **`Enter`**. El sistema agregará automáticamente el componente o incrementará su cantidad en `+1`.
- Para **Salidas**, el sistema valida las existencias en MySQL 8.4 mediante bloqueo pesimista (`SELECT ... FOR UPDATE`); si la cantidad supera el stock físico de la ubicación seleccionada, mostrará una alerta de conflicto (`409`) sin descontar nada.
- También puede registrar bajas operativas seleccionando el motivo **Deterioro / Dañado** o **Uso interno**.

### 4.3 Transferencias por Flujo de Estados (`H8`) y Traslados Inmediatos
- **Transferencias por Estados (`/almacen/transferencias-estado`, [07_transferencias_estados.png](../prototipos/07_transferencias_estados.png)):**
  1. **Nueva Solicitud (`Pendiente`):** seleccione sucursal origen, sucursal destino, componente, ubicación origen, ubicación destino y cantidad. La solicitud queda en estado `Pendiente` sin descontar stock aún. Si ya no procede, puede **Cancelar** desde ese estado.
  2. **Despachar (`En tránsito`):** al enviar físicamente la mercadería, pulse **Despachar**. El sistema verifica stock con `lockForUpdate()`, descuenta de la sede origen y registra `Traslado Saliente` en el Kardex.
  3. **Confirmar Recepción (`Recibida Completa` / `Recibida Parcial`):** en la sede destino, pulse **Recibir**, confirme la ubicación física de llegada y las cantidades recibidas. Si la cantidad recibida es menor a la enviada, registre el motivo de diferencia (`cantidad_diferencia`); el sistema acreditará únicamente lo recibido y generará `Traslado Entrante` en el Kardex.
- **Traslados Inmediatos (`/almacen/traslados`):** realiza despacho y recepción en un solo paso atómico cuando no se requiere seguimiento en tránsito.

### 4.4 Historial de Movimientos y Kardex Cronológico
- En **Almacén → Historial** (`/almacen/historial`) filtre movimientos por tipo, sucursal y fechas y abra el detalle completo de cada asiento.
- En **Reportes → Kardex** (`/reportes/kardex`, [10_kardex_producto.png](../prototipos/10_kardex_producto.png)) seleccione un componente electrónico para auditar su trazabilidad cronológica (saldo anterior, variación, saldo resultante y usuario) y exportarla en **CSV (Excel)** o **PDF**.

---

## 5. Guía para el Perfil Personal de Ventas

El personal de Ventas consulta el inventario en tiempo real para confirmar pedidos en mostrador, monitorea alertas de reposición y coordina requerimientos con Almacén.

### 5.1 Consulta Multicriterio, Modo Escáner y Disponibilidad por Sucursal
- Ingrese a **Consultas → Consulta de Stock** (`/consultas/stock`, [05_buscador_stock_escaner.png](../prototipos/05_buscador_stock_escaner.png)).
- **Modo Escáner (`F2`):** enfoque la caja de lectura rápida con `F2` y escanee el código de barras del producto para filtrar y seleccionar instantáneamente el componente exacto.
- **Filtros técnicos:** combine búsqueda por texto (SKU, nombre, código de barras, mínimo 2 caracteres), categoría, encapsulado (`SMD`, `TO-220`, `DIP`, etc.), voltaje nominal, sucursal y la casilla **Solo con stock disponible**.
- Al seleccionar un componente verá el **semáforo de disponibilidad** (`Disponible`, `Stock Bajo`, `Agotado`) y la **Matriz de Disponibilidad por Sucursal** con estante, nivel y casillero exactos.
- Puede descargar la consulta filtrada usando **Exportar CSV (Excel)** o **Imprimir / PDF**.

### 5.2 Alertas de Bajo Stock y Atajo `Coordinar`
- En **Reportes → Alertas de Stock** (`/reportes/alertas`, [09_alertas_stock_minimo.png](../prototipos/09_alertas_stock_minimo.png)) revise los ítems ordenados por severidad (`Agotado` primero y mayor déficit), fíltrelos por sucursal y expórtelos en **CSV** o **PDF**.
- Tanto en **Consulta de Stock** como en **Alertas de Stock**, pulse el botón **`Coordinar`** en la fila del componente para abrir directamente un nuevo mensaje interno pre-llenado con el producto y la sucursal correspondientes.

---

## 6. Módulo Compartido: Comunicación Interna entre Roles

Disponible para **Administrador**, **Personal de Almacén** y **Personal de Ventas** en **Comunicación Interna** (`/comunicaciones`, [12_comunicacion_interna.png](../prototipos/12_comunicacion_interna.png)). En el menú lateral se muestra un indicador numérico en vivo con la cantidad de hilos pendientes dirigidos o visibles para su rol.

1. **Crear un hilo:** presione **Nuevo mensaje**, elija rol destino (`Almacén`, `Ventas`, `Administrador` o `Todos`), categoría (`Solicitud de Stock`, `Consulta de Venta`, `Coordinación de Traslado` o `Aviso General`), prioridad (`Normal`, `Alta`, `Urgente`), sucursal/componente opcionales, asunto y detalle (útil también para coordinar entregas puntuales o reservas ocasionales en mostrador).
2. **Responder y dar seguimiento:** seleccione un hilo de la lista para leer el historial completo, enviar una respuesta en hilo y actualizar su estado de **`Abierto`** a **`En proceso`** o **`Resuelto`**.

---

## 7. Solución de Mensajes Frecuentes

| Código / Mensaje | Causa | Acción Recomendada |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | Token ausente, expirado o sesión cerrada. | Vuelva a iniciar sesión en `/login`. |
| **`403 Forbidden` (`/sin-acceso`)** | Intento de acceder a una vista o acción exclusiva de otro rol (por ejemplo, `Ventas` intentando abrir Kardex o Rotación ABC). | Utilice únicamente los módulos visibles para su rol o solicite soporte al Administrador. |
| **`409 Conflict`** | Stock insuficiente en la ubicación origen (incluso por operación simultánea de otro usuario) o intento de eliminar sucursal/ubicación/categoría con registros activos. | Verifique la matriz de disponibilidad por sucursal/ubicación o ajuste la cantidad solicitada. |
| **`422 Unprocessable Content`** | Campo obligatorio omitido, formato incorrecto (p. ej. búsqueda menor a 2 caracteres, RUC duplicado o fechas invertidas). | Corrija los campos resaltados en los mensajes de validación en español. |
